# Claude Code 記錄策略統整

> 整理自 2026-11-29 討論。參考：《從 Claude Code 到無人值守》第一幕（Day 1–7）、Day 9、Day 11、Day 16、Day 18。

---

## ★ 修正版：依實際設定調整（game-workflow ＋ superpowers 6.4.2）

> 2026-11-29 檢查實際設定後的修正。**本節與後面各節衝突時，以本節為準。**
> 後面第 1、3、4、5 節的 NOW.md、hook 路徑、交接方式，均依本節調整。

### 檢查後的發現

- 全域 CLAUDE.md 會把 Cocos / Egret 專案導向自寫的 **game-workflow**，再由它分派給 superpowers。
- 「一個 task 就到檢查點」來自 game-workflow 的 **phase checkpoint 硬閘門**；superpowers 6.4.2 的兩種執行方式本身都規定 task 之間不停下來。
- 每個 phase 用 subagent-driven-development 或 executing-plans，由 phase 交接文件決定（task 獨立 → SDD；緊密相關 → inline），需看專案實際紀錄才能確認。
- 系統已經有的狀態紀錄：

| 紀錄 | 位置 | 誰寫 | 涵蓋 |
|---|---|---|---|
| 輪次／phase 狀態、下一步、卡住 | `run-workflow/workflow-state.json` | game-workflow，checkpoint 時同步 | plan / phase 層級 |
| 已完成 task、驗證證據、剩餘風險 | `run-workflow/<round>/<round>-phase-N-checkpoint.md` | game-workflow | phase 層級 |
| 每個 task 完成＋commit＋測試結果、`Ruling:` 裁決 | `.superpowers/sdd/<plan>/progress.md`（ledger） | superpowers 的 task-done 腳本，**測試通過才寫** | task 層級 |
| 完成輪次的歸檔摘要 | `run-workflow/finish/<round>.md` | game-workflow | 一輪 |

- 缺口：執行階段以外的**決策**、**踩坑**與升級路徑、**workflow 以外的工作**（LAZY、純 superpowers、非 game 專案）都沒有固定紀錄。

### NOW 的新定位：單一入口，狀態在取回時組裝

NOW 保留兩個用途：**記錄 task 與 plan 的狀態**、**開新 session 只讀它就能接上**。做法是分成兩區：

| 區塊 | 內容 | 誰寫 | 時機 |
|---|---|---|---|
| **快照區** | 輪次、phase、狀態、下一步、卡住、task 完成數、最後完成的 task、最新 checkpoint、最近 commit | 腳本從 workflow-state.json 與 ledger 組裝 | **取回時**（交接、壓縮、`/clear`） |
| **手寫區** | 決策、踩坑、下一個單一動作、不在 workflow 內的工作進度 | Claude 依觸發點隨做隨寫 | 事件發生當下 |

- task 與 plan 狀態**有記錄、但只有一份**：由 ledger 與 workflow-state 記，NOW 快照區只是顯示。對不上時以 ledger 與 git log 為準（superpowers 自己的原則）。
- **為什麼取回時才組裝，不在寫入時抄**：(1) 寫入時抄要改 superpowers 的 task-done 腳本，外掛更新會被覆蓋；(2) 一次漏抄 NOW 就過期。取回時組裝則永遠最新，也不用記得更新。
- 位置：`.claude/state/NOW.md`。**不放進 `run-workflow/`**，因為 runtime-state.md 禁止在裡面另建狀態檔；放外面也能涵蓋 LAZY 與非 workflow 工作。

NOW.md 長相：

```markdown
# NOW

<!-- SNAPSHOT:BEGIN -->
## 快照（2026-11-29 14:34 由腳本產生，不手改）
- 輪次：member-level（STANDARD）／狀態：IMPLEMENTATION
- Phase：phase-2
- 下一步：等待核准 phase-2 checkpoint
- 卡住：無
- 輪次資料夾：run-workflow/member-level
- Task 完成數：2
- 最後完成：Task 2: complete (commits bbb..ccc, tests: npm test → 12/12)
- Ledger：.superpowers/sdd/member-level-plan/progress.md
- 最新 checkpoint：run-workflow/member-level/member-level-phase-1-checkpoint.md
- 最近 commit：055ea1d init: test
<!-- SNAPSHOT:END -->

## 手寫區（隨做隨寫）
### 決策
- 門檻值放設定檔，不放 DB — 業務數值未定案 — 錯了要搬一次資料（升級：否）
### 踩坑
- 改完要重啟 preview server，不然載入舊腳本（升級：是）
### 下一個單一動作
- Task 4：ItemPanel.onLoad 補上事件解除綁定，然後跑 npm test -- ItemPanel
### 不在 workflow 內的工作
- （LAZY 模式或零散修改的進度寫這裡）
```

決策格式刻意與 ledger 的 `Ruling:` 一致：**決定了什麼 — 為什麼 — 錯了的代價**。

### 快照腳本 `.claude/hooks/now-snapshot.sh`

交接技能與壓縮 hook 共用。重建快照區後輸出整份 NOW；第一次執行會自動建立 NOW.md。已在測試環境驗證：可重複執行、不會重複插入；沒有 workflow-state 時會改顯示「請看手寫區」。

```bash
#!/usr/bin/env bash
# 重建 .claude/state/NOW.md 的快照區，並輸出整份 NOW
# 交接技能與 SessionStart hook 共用
root="${CLAUDE_PROJECT_DIR:-$(git rev-parse --show-toplevel 2>/dev/null)}"
cd "$root" 2>/dev/null || exit 0
now=".claude/state/NOW.md"
state="run-workflow/workflow-state.json"
mkdir -p .claude/state

# 第一次執行時建立 NOW.md
if [ ! -f "$now" ]; then
  printf '%s\n' '# NOW' '' '<!-- SNAPSHOT:BEGIN -->' '<!-- SNAPSHOT:END -->' '' \
    '## 手寫區（隨做隨寫）' '### 決策' '### 踩坑' '### 下一個單一動作' '### 不在 workflow 內的工作' > "$now"
fi

snap="## 快照（$(date '+%Y-%m-%d %H:%M') 由腳本產生，不手改）"
if [ -f "$state" ]; then
  round=$(jq -r '.activeRound // ""' "$state")
  snap+=$'\n'$(jq -r '
    "- 輪次：\(.activeRound)（\(.workflowMode)）／狀態：\(.workflowState)\(if .isPaused then "（暫停中）" else "" end)",
    "- Phase：\(.activePhase)",
    "- 下一步：\(.nextRecommendedAction)",
    "- 卡住：\(if (.blockingIssue // "") == "" then "無" else .blockingIssue end)",
    "- 輪次資料夾：\(.roundFolder)"' "$state")
  ledger=$(grep -l "plan: .*${round}" .superpowers/sdd/*/progress.md 2>/dev/null | head -1)
  if [ -n "$ledger" ]; then
    done_n=$(grep -c '^Task [0-9]*: complete' "$ledger")
    last=$(grep '^Task [0-9]*: complete' "$ledger" | tail -1)
    snap+=$'\n'"- Task 完成數：${done_n}"
    snap+=$'\n'"- 最後完成：${last:-無}"
    snap+=$'\n'"- Ledger：${ledger}"
  else
    snap+=$'\n'"- Ledger：未找到（尚未進入執行階段，或本 phase 未使用 superpowers 執行）"
  fi
  cp=$(ls -t "run-workflow/${round}/"*checkpoint*.md 2>/dev/null | head -1)
  snap+=$'\n'"- 最新 checkpoint：${cp:-無}"
else
  snap+=$'\n'"- 目前沒有 game-workflow 狀態（LAZY 或非 workflow 工作，請看手寫區）"
fi
snap+=$'\n'"- 最近 commit：$(git log -1 --format='%h %s' 2>/dev/null)"

SNAP="$snap" awk '
  /<!-- SNAPSHOT:BEGIN -->/ { print; print ENVIRON["SNAP"]; skip=1; next }
  /<!-- SNAPSHOT:END -->/   { skip=0 }
  !skip { print }' "$now" > "$now.tmp" && mv "$now.tmp" "$now"
cat "$now"
```

### 新開、壓縮與 `/clear` 時自動補回 `.claude/hooks/restore-now.sh`

```bash
#!/usr/bin/env bash
# SessionStart（startup|compact|clear）：把 NOW 注入回新的 context
out=$("$CLAUDE_PROJECT_DIR/.claude/hooks/now-snapshot.sh" 2>/dev/null | head -c 9000)
[ -n "$out" ] || exit 0
printf '%s\n%s' "以下是目前的工作狀態（.claude/state/NOW.md），快照區由腳本從 workflow-state 與 ledger 產生：" "$out" \
  | jq -Rs '{hookSpecificOutput:{hookEventName:"SessionStart",additionalContext:.}}'
```

`.claude/settings.json`：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|compact|clear",
        "hooks": [
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/restore-now.sh" }
        ]
      }
    ]
  }
}
```

- matcher 包含 `clear`：checkpoint 核准後 `/clear`，NOW 會**自動注入**，不必手動呼叫交接技能。
- matcher 包含 `startup`：關掉終端機後重開新 session 也會注入（見「★ 參考 Codex 規則的補強」補強 1）。
- superpowers 自己的 SessionStart hook（`startup|clear|compact`）只注入 using-superpowers 介紹、**不補回 workflow 狀態**，兩者並存不衝突。
- `.claude/state/` 建議加進 `.gitignore`（NOW 是短期狀態，不進版控）。

### 一天的流程（修正版）

```
上班（一次）
 └ 讀三天摘要 → git log 對照 → 清空昨天的 NOW 手寫區 → 執行 now-snapshot.sh

每個 phase
 └ game-workflow 執行 → 寫 checkpoint → 你核准
 └ 核准時：看 NOW 手寫區哪些「升級：是」→ 搬進 CLAUDE.md 或 project-rules.md
 └ /clear → hook 自動注入 NOW → 說「resume」→ game-workflow 依恢復順序接上

下班（一次）
 └ 執行 now-snapshot.sh → 彙整 NOW 手寫區 ＋ finish/ 歸檔 ＋ git log → 寫每日摘要
```

**checkpoint 就是天然的換 session 點**：game-workflow 已有完整恢復順序（workflow-state → 輪次資料夾 → 推斷進度），而且每個 checkpoint 本來就停下來等核准，不需要新寫技能。

### 其他建議調整

1. **checkpoint 在對話中只呈現摘要與路徑**：完整的核可依據、確認清單、操作步驟留在檔案，避免整份 checkpoint 陪跑（Day 12）。
2. **checkpoint 模板加一段「本 phase 的決策與踩坑」**：從 NOW 手寫區彙整，核准時順便決定升級。
3. **HTML 改成需要時才產生**：目前每份 md 都同時產生 HTML，每次都多跑工具呼叫。
4. **`~/.claude/skills` 自建 git repo**：Cocos / Egret 的 project-rules.md 在全域技能裡，用到才讀對成本有利，但沒有版本歷史（Day 1）。

### 待確認

- 專案的 `run-workflow/` 與 `.superpowers/sdd/` 實際紀錄：判斷各 phase 是否派了 subagent。
- 使用 git worktree 時，ledger 位於 **worktree 的根目錄**，快照腳本的路徑需依實際位置調整。
- 上班、下班技能的位置（不在 `~/.claude/skills`）。

---

## ★ Subagent 與執行方式（superpowers 6.4.2 ＋ game-workflow）

> 2026-11-29 依實際安裝的 superpowers 6.4.2 與 game-workflow 整理。

### 兩種執行方式的差別

| | subagent-driven-development（SDD） | executing-plans（inline / Native） |
|---|---|---|
| 誰實作 | 每個 task 派全新的實作 subagent | 主 session 自己做 |
| 審查 | 每個 task 審（規格符合度＋程式品質），最後再審整個分支 | 只在最後派**一個**審查 subagent（最強模型）看整個分支 |
| 主 context | 保持乾淨，只收報告 | 所有過程累積在主 session |
| 主控被喚醒 | 每個 task 至少兩次（實作、審查），有修正更多 | 幾乎沒有，只有最後審查一次 |
| 代價 | 每個 task、每次審查都付一份全新 context | 一份 context＋一個最終審查者；plan 越長，後段 task 越可能跑在壓縮過的 context 上 |

→ 就算用 inline，**最後也會派一個審查 subagent**。

### superpowers 6.4.2 已內建的作者觀念

| 內建規則 | 對應文章 |
|---|---|
| 每次派 subagent **必須明確指定模型**；沒指定會沿用主 session 的（通常最貴），省錢規則悄悄失效 | Day 18–19 |
| **輪數比單價重要**：最便宜的模型多步驟工作常多跑 2–3 倍輪次；審查者與依文字描述實作者最低用中階，plan 已附完整程式碼才用最便宜的 | Day 19 |
| **同類小改動合併派工**：多個同型小修改整批交給一個 subagent，當成一份 diff 審查 | Day 5（減少喚醒） |
| **交接用檔案**：派工說明與回報會陪跑；審查 diff 由腳本寫成檔案，只交路徑 | Day 12 |
| **退回有上限**：修正最多 5 輪，第 4 輪起換高一級的模型 | Day 10 |

### 誰決定用哪一種

- **superpowers 的設計：由它推薦，由你決定。** writing-plans 寫完計畫後，若你未指定執行方式，會列出兩種方式的代價、推薦一種並附一句理由（依 task 依賴程度、task 數量、出錯代價），再問你要哪個；若你已明確指定，只請你確認計畫並沿用。
- **game-workflow 換掉了決定的人。** 每個 phase 執行前的交接文件「Required Superpower」寫死了規則，Claude 很可能把它當成「已指定」而不再問你——這解釋了為什麼不確定有沒有派 subagent。

### 不一致之處

| | 交接模板目前的規則 | superpowers 6.4.2 |
|---|---|---|
| task 獨立 | SDD | SDD 或 inline，依你的選擇 |
| task 緊密相關 | executing-plans | **兩者都不適用**：改手動執行，或回到 brainstorming / writing-plans 重新拆分 |
| 判斷依據 | 只看獨立與否 | 依賴程度、task 數量、出錯代價 |

### 建議：修改交接模板的「Required Superpower」

```markdown
## Required Superpower

- 推薦：subagent-driven / inline（擇一）
- 理由：（task 依賴程度、task 數、出錯代價，一句話）
- 使用者選擇：（等待使用者確認後填入）

若 task 之間緊密耦合，不進入執行，回到 writing-plans 重新拆分。
```

好處：

1. 每個 phase 都清楚知道用哪一種。
2. 推薦依據與 superpowers 一致。
3. 選擇留在交接文件裡，日後回頭就知道該 phase 有沒有派 subagent。

不想每個 phase 都被問，可依模式訂預設值，只有 STANDARD 才問：

| 模式 | 預設 |
|---|---|
| FAST | inline |
| STANDARD | 依推薦詢問使用者 |
| COMPLEX | SDD |

### 在你的流程裡怎麼選

checkpoint 核准後 `/clear` 會讓 inline 的最大弱點（後段 task 跑在壓縮 context）變小，所以：

| phase 的情況 | 建議 | 理由 |
|---|---|---|
| task 少、做法明確（FAST、一般 STANDARD） | **inline** | 成本最低；phase 結束即 `/clear` |
| 很多同類小改動 | inline，或 SDD 合併成一次派工 | 不要一個 task 派一次 |
| phase 很長、task 很多 | **SDD** | 避免後段 task 跑在壓縮後的 context |
| 高風險（COMPLEX、引擎底層、生命週期、非同步） | **SDD** | 值得付每個 task 都審查的成本 |
| task 緊密相關 | 回到 plan 重新拆分 | 兩種都不適用 |

「phase 很長」的門檻需實測：觀察 phase 通常幾個 task、第幾個 task 開始壓縮，再訂自己的數字。

### 與用量上限相關的兩個檢查

1. **派工有沒有指定模型**：看派工紀錄或審查報告標示的模型。若全部沿用主 session 模型，很可能是撞上限的主因之一。
2. **ledger 的修正輪數**：常出現修正、第 4 輪以上升級模型，代表 plan 寫得不夠細，要修的是 writing-plans 階段，不是執行階段。

兩項都需看專案的實際紀錄（`run-workflow/` 與 `.superpowers/sdd/`）確認。

---

## ★ 主線 context 控制：三個槓桿

> 回應文章 Day 2、Day 5 的問題：跑 subagent 時，最後主線還是會拿到太多 context。

### 問題：SDD 本身解決不了主線膨脹

SDD 把實作過程搬到 subagent，但主線每個 task 仍會累積：

| 進入主線的東西 | 份量 |
|---|---|
| 派工呼叫（實作者、審查者各一次） | 說明已寫成檔案，主線只有呼叫紀錄 |
| 實作者回報 | 詳細內容寫進報告檔，主線收到狀態（DONE / BLOCKED 等） |
| **審查者回報** | **兩個判定＋優點＋問題清單，直接回到主線** |
| 產生審查 diff、寫 ledger 的指令 | 每次一輪工具呼叫 |

官方文件也說明：subagent 完成後結果會回到主對話，跑很多個、每個都回傳詳細結果，會消耗大量 context。

依 Day 5 的邏輯：

**主線成本 ≈ 喚醒次數 × 每次喚醒時的主 context 大小**

降低它只有三個槓桿：

| 槓桿 | 作法 | 效果 | 成本 |
|---|---|---|---|
| 一：每次喚醒的 context 小 | checkpoint 核准後 `/clear` | **最大** | 改 checkpoint 閘門文字 |
| 二：每次回到主線的東西少 | 審查者完整回報寫檔，只回兩行 | 中 | 改交接模板文字 |
| 三：喚醒次數少 | 合併小 task（已內建）、中層經理（巢狀 subagent） | 視情況 | 中層經理屬進階、非官方用法 |

**建議順序：一 → 二 → 必要時才三。**

---

### 槓桿一：checkpoint 核准後 `/clear`

#### 修改原因

目前流程：寫 checkpoint → 同步 workflow-state（`nextRecommendedAction` = 等待核准）→ 停下 → 你核准 → **Claude 直接繼續下一個 phase**。

若核准後才 `/clear`：

- 新 session 讀到的 workflow-state 仍寫「等待核准」，會**再問一次**。
- 核准時討論過的修改**一起消失**。

所以要在 checkpoint 閘門加一步：**核准後先把核准內容寫進檔案，然後停下，不直接繼續。**

#### 修改內容：`orchestration-gates.md` 的 Checkpoint Approval Gate 後面加入

```markdown
## Approval Handoff (session boundary)

When the user approves a checkpoint:

1. Record the approved operation in the checkpoint's `User Decision Needed`
   section (decision, any revisions agreed in discussion, approval time).
2. Set `nextRecommendedAction` in `run-workflow/workflow-state.json` to
   `APPROVED: <operation>` (not "waiting for approval").
3. Write any decisions or pitfalls from the approval discussion into
   `.claude/state/NOW.md` (handwritten section).
4. Stop. Tell the user: "已記錄核准，可以 /clear 後輸入 resume 繼續。"
   Do not start the approved operation in this session.

On resume, if `nextRecommendedAction` starts with `APPROVED:`, treat the
checkpoint as approved and continue with that operation after the
Recovery Order and Next Phase Gate checks. Do not ask for approval again.
```

#### 實際操作流程

```
1. Claude 寫好 checkpoint，停下等你
2. 你核准（可附帶修改）
3. Claude 把核准內容寫進 checkpoint、workflow-state、NOW → 提示可以 /clear
4. 你輸入 /clear
   └ restore-now.sh 自動注入 NOW（快照區即時組裝）
   └ superpowers 自己的 hook 注入 using-superpowers 介紹
5. 你輸入「resume」
   └ game-workflow 依恢復順序：讀 workflow-state → 讀輪次資料夾 → 看到 APPROVED → 檢查下一 phase 閘門 → 開始
```

#### `/clear` 前的三項確認

| 檢查 | 為什麼 |
|---|---|
| checkpoint 與 workflow-state 已寫好 | 恢復的依據 |
| 核准時的討論已落檔 | `/clear` 會清空對話 |
| `git status` 乾淨，或未 commit 的改動已記在 checkpoint | 檔案不會消失，但新 session 要知道那些改動是什麼 |

第三項即使漏了，game-workflow 恢復時的工作區比對也會標成 DIVERGED 抓出來。

#### phase 中途能不能清

可以，但**只在 task 與 task 之間**。ledger 記錄了完成的 task，superpowers 會從第一個沒有完成紀錄的 task 接著做；task 做到一半就清，那個 task 會從頭重做。一般以 checkpoint 為主要清除點。

#### 驗證是否生效

第一次照流程跑時，`/clear` 後先不要輸入 resume：

1. 問 Claude「目前的狀態是什麼？」，確認它說得出輪次、phase 與 APPROVED 的操作。
2. 輸入 `/context`，確認主 context 很小。

兩項都正常才代表這條路通（Day 9：hook 寫好 ≠ hook 有生效）。

---

### 槓桿二：讓 subagent 回到主線的東西變少

#### 修改原因

6.4.2 的實作者報告已寫進報告檔，主線只收狀態；**真正長的是審查者回報**：規格判定、優點、問題清單、品質判定全部回到主線，每個 task 一份，陪跑到 phase 結束。

#### 修改內容：`phase-execution-handoff-template.md` 加入

```markdown
## Subagent Return Rules

When dispatching any implementer, task reviewer, re-reviewer, or final
reviewer, append these rules to the dispatch brief:

- Write the full report (strengths, issues with file:line, checks run) to a
  file in this plan's workspace: `.superpowers/sdd/<plan>/task-<N>-review.md`
  (final review: `final-review.md`).
- Your final message to the controller must be only:
  `SPEC: ✅|❌|⚠️  QUALITY: ✅|❌  Critical: <n>  Important: <n>  Minor: <n>`
  `Report: <file path>`
- No preamble, no summary, no copy of the findings in the final message.

The controller decides from the counts. When a fix round is needed, pass
the review file path to the implementer instead of pasting findings.
Read the review file only when a ruling requires the details.
```

#### 這樣寫的理由

- **兩個判定都保留**：superpowers 規定缺任一判定的報告不能接受，此格式沒有違反。
- **控制者看數量就能決定**：有 Critical / Important 就進修正輪，交給實作者的是檔案路徑；6.4.2 的修正迴圈本來就以報告檔交接。
- **寫在交接模板、不改外掛**：交接文件屬於 game-workflow，外掛更新不會覆蓋。
- **檔案放在 plan 工作區**：`.superpowers/sdd/<plan>/` 已被 git 忽略，審查完成會一起清掉。
- ⚠️ 不讓 AI commit 時，審查用 diff 改由 `wt-review` 產生（見「★ Commit 由人決定」）。
- **inline 也適用**：executing-plans 最後的整體審查同樣會派一個 subagent。

#### 驗證是否生效

這是寫在交接文件的軟規則，會漂移（Day 18）。第一次跑 SDD 時，看主線收到的審查回報是否只剩兩行；若仍整份貼回，代表控制者沒把規則附加到派工說明，要把「append these rules to the dispatch brief」寫得更醒目或移到更前面。

---

### 槓桿三：減少喚醒次數（進階）

1. **合併小 task（已內建）**：6.4.2 規定多個同類小改動合併成一次派工。寫 plan 時也注意不要把 task 切得太碎。
2. **中層經理（Day 5）**：Claude Code 預設允許 subagent 再派 subagent，最多到主對話以下三層，且只有最上層 subagent 的摘要會回到主線。可派一個「phase 執行者」在自己的 context 跑完整個 SDD 迴圈，只回一份摘要——一個 phase 的主線喚醒從每 task 好幾次降到一次。

中層經理的代價：

- **問題往下移一層**：phase 執行者的 context 一樣會長大，只是跑完就丟。
- **需要人決定的事會卡住**：SDD 的四種停止情況（不可逆操作、安全相關、worktree 外副作用、計畫爛到每條路都是猜）它無法問你，只能停下回報。
- **非官方用法**：SDD 設計給主 session 當控制者，放進 subagent 跑需自行測試。

只在 phase 很長、task 很多，且槓桿一、二做完仍不夠時才考慮。

---

### 改完的效果

| | 改之前 | 改之後（槓桿一＋二） |
|---|---|---|
| 主線最大長到多大 | 一整天的所有 phase | 一個 phase |
| 每個 task 回到主線的東西 | 審查者完整回報 | 兩行判定＋一個路徑 |
| 每次喚醒要重讀的量 | 越到後面越大 | 一直維持在一個 phase 的摘要範圍內 |
| 核准後開新 session | 會被再問一次、討論內容消失 | 讀到 APPROVED 直接接續，討論已落檔 |
| 撞用量上限的風險 | 後段每輪重讀量是前段好幾倍 | 每個 phase 都從低點重新累積 |

做完槓桿一、二，主線增長被限制在「一個 phase 裡的少量摘要」以內，已接近作者最後的架構：持久狀態在檔案、每輪主控短命、回報只帶結論。

---

## ★ 喚醒：主控每多一輪就重付一次

### 定義

主控每多做一次模型請求就是多一輪，**每一輪都要把整份主 context 重讀一次**。狹義的喚醒是由事件觸發的那一輪（subagent 回報、背景工作完成），但成本上主控每一輪都一樣貴，所以實務上**喚醒 ＝ 主控多付一輪**。superpowers 6.4.2 也寫明：每次工具呼叫都是一輪，記帳要跟正事放在同一次呼叫。

### 為什麼貴

- 每輪有固定底價（Day 4：約 48K–56K tokens 基底）。
- 每輪都要重讀（Day 3：output 28.8 萬 vs 重讀 2.72 億）。
- 快取讀取單價便宜但量大（Day 15：佔 token 量 95%）。
- Day 5：**壓短回報只減少每次塞進多少，減少不了喚醒次數。**

### 你的流程裡的喚醒來源

| 來源 | 發生在 | 說明 |
|---|---|---|
| 主控自己的每次工具呼叫 | inline 最多 | 讀檔、改檔、跑測試都算一輪 |
| subagent 回報 | SDD | 每個 task 至少兩次（實作、審查） |
| 修正迴圈 | SDD | 每多一輪修正，多一次實作回報＋一次再審查 |
| 記帳動作 | 兩者 | 寫 ledger、產生審查 diff |
| 產生 HTML | game-workflow | 每份 md 轉一次 |
| checkpoint 來回確認 | game-workflow | 你每回一句就是一輪 |
| **Stop hook 擋下** | 第 4 節的兜底機制 | **每擋一次強迫多一輪**，它也有成本 |
| 反覆檢查背景 subagent | SDD | 6.4.2 明文禁止短間隔反覆檢查 |

### 三個常見誤解

1. **回報短就不貴**：喚醒次數沒變，每次仍重讀整份主 context。
2. **派越多 subagent 越省**：每個回來都叫醒主控一次；subagent 擋掉的是過程，不是喚醒。
3. **便宜模型比較省**：多步驟工作常多跑 2–3 倍輪次，總成本更高。

### 怎麼減少

| 方向 | 做法 |
|---|---|
| 讓每次喚醒便宜 | checkpoint 後 `/clear`（槓桿一）；CLAUDE.md 精簡 |
| 減少 subagent 回報 | 同類小改動合併派工；plan 不切太碎；必要時中層經理（槓桿三） |
| 減少主控工具呼叫 | 多個獨立讀檔或指令放同一輪；記帳跟正事同一次呼叫 |
| 主控不跑機械迴圈（Day 4） | 大量讀檔、逐檔檢查交給 subagent 一次做完 |
| 減少修正輪數 | plan 寫細；修正多要修的是 writing-plans |
| HTML 需要時才產生 | 少掉每份 md 的轉換 |
| Stop hook 只在真的常漏寫時開 | 避免製造額外輪次 |

### 怎麼量

superpowers 6.4.2 附有 `tests/claude-code/analyze-token-usage.py`，讀 session 紀錄檔，分別統計**主 session 的訊息數**（接近主控輪數）與**主 session、各 subagent 的快取讀取量**——正是作者 Day 2 發現「主控吃掉 58.8%」的那種拆解。

```
python analyze-token-usage.py <session 紀錄檔.jsonl>
```

- session 紀錄檔一般在 `~/.claude/projects/` 下，依專案分資料夾、每個 session 一個 `.jsonl`（實際位置請先確認）。
- 同一次回應可能被拆成多行紀錄，訊息數只能當輪數的**近似值**。
- 此資料夾屬受保護區，需自行複製到桌面才能請 Claude 分析。

### 另一種喚醒：排程

Day 22–23 指無人值守時由排程叫醒 agent。作者的結論是排程不能交給 agent 自己（內建循環間隔限 60–3600 秒、鬧鐘跟 session 同生共死）。目前沒有無人值守需求，可先跳過。

---

## ★ 依賴鏈與同類合併：在 writing-plans 階段整理

「同類合併」和「先有 A 才能做 B」是兩個問題。先分清依賴，再看哪些能排在一起。

### 1. 分清真依賴與假依賴

| 類型 | 判斷方式 | 例子 | 處理 |
|---|---|---|---|
| **真依賴** | B 要用 A 的產出：介面、型別、資料結構、設定格式 | 先定道具資料格式，才能寫讀取它的管理器 | 照順序 |
| **假依賴** | 只是思考或習慣順序，B 不需要 A 的產出 | 「先改 A 場景再改 B 場景」但兩場景無關 | 直接拆開 |
| **檔案衝突** | 不是邏輯依賴，只是改同一檔 | 兩個 task 都改同一份設定檔 | 合併成同一 task |

很多 plan 寫成長鏈，是因為**照思考順序列下來**，不是真有依賴。

### 2. 把依賴鏈攤開成「層」

同一層的 task 只依賴上一層、彼此無依賴，**同類合併就在同一層裡做**。例：Cocos 新增道具系統。

```
原本的 plan（照思考順序寫成一條鏈）：
A 定義道具資料格式 → B 道具管理器 → C 道具 UI 面板
→ D 新增 6 種道具設定 → E 把道具接進 3 個場景

實際的依賴：
           A 資料格式
          ↙         ↘
   B 管理器        D 6 種道具設定（只依賴 A 的格式）
       ↓
   C UI 面板
       ↓
   E 接進 3 個場景（只依賴 C）
```

- D 的 6 種設定只依賴 A、同類小改動 → **合併成一次派工**。
- E 的 3 個場景只依賴 C、同類小改動 → **合併成一次派工**。
- A → B → C 才是真正的依賴鏈。

### 3. 介面先行把鏈變短

game-workflow 已有工具：COMPLEX 的 **skeleton-first**、STANDARD spec 裡的輕量骨架；superpowers plan 也有 Interfaces 區塊，executing-plans 執行前會檢查 task 間介面衝突。**先把介面、型別、空殼方法一次定下來**，後面的實作只依賴介面、不再依賴彼此的實作。

```
介面先行之後：
phase-1：A 資料格式 ＋ B、C 的介面骨架（一個 task）
         ↓
phase-2：B 管理器實作、C 面板實作、D 6 種設定（全部只依賴 phase-1 的介面）
         ↓
phase-3：E 接進 3 個場景、整合測試
```

### 4. 真的拆不開的依賴鏈

1. **又短又緊密的步驟合併成一個 task**：B 沒有 A 就無法審查、兩個都不大 → 一次派工一次審查，喚醒少一半。
2. **長鏈用 inline**：主控保有前一步脈絡反而有利；SDD 每個 task 要重講背景，對依賴鏈吃虧。
3. **在鏈的自然斷點切 phase**：A、B 完成且可單獨驗證處設 checkpoint，之後 `/clear`。

### 5. 依層選執行方式

| 層的性質 | 執行方式 | 理由 |
|---|---|---|
| 介面、骨架層 | inline | 一兩個 task，需整體判斷 |
| 同層、互相獨立、性質不同 | SDD | 各自審查，主 context 乾淨 |
| 同層、互相獨立、性質相同 | **合併成一次派工** | 減少喚醒 |
| 拆不開的依賴鏈 | inline，或把緊密步驟合併成一個 task | 脈絡連續，避免每 task 喚醒兩次 |
| 整合、接線層 | inline | 要同時看很多地方 |

### 6. 什麼時候做

在 **writing-plans 階段**做，執行階段就來不及。建議在 game-workflow 的 plan 階段加一個檢查：plan 寫完後標出每個 task 的依賴 → 分層 → 同層同類合併、假依賴拆掉 → 才進入執行。

修正輪數多要修 writing-plans；喚醒次數多，往往也要回到 writing-plans 才修得好。

---

## ★ 冷啟動：開新 session 前要先付的成本

> Day 16：拆成短 session 可避開長 session 越跑越貴，但每開一次新 session 都要重付一次入場費。冷啟動成本由三部分組成，第三部分最容易被忽略。

### 1. 入場費：每個新 session 自動載入的內容

| 內容 | 說明 |
|---|---|
| Claude Code 系統提示與工具定義 | 固定，改不了 |
| 全域 `~/.claude/CLAUDE.md` | 目前約 1.5 KB |
| 專案 CLAUDE.md | 依專案而定 |
| 技能清單 | 6 個 game 技能＋superpowers 十幾個技能的**描述**；完整內容用到才載入 |
| superpowers 的 SessionStart 注入 | using-superpowers 介紹，約 3 KB |
| NOW 注入 | 最多 9,000 字元 |
| 進入 game-workflow 後讀的 SKILL.md | 約 11.6 KB，參考檔用到才讀 |

這些內容不只開場付一次，**之後每一輪都會跟著被重讀**（Day 4：每輪約 48K–56K tokens 固定基底）。

### 2. 冷快取：第一輪寫快取，比之後讀快取貴很多

依官方 prompt caching 計價說明：

| 動作 | 相對一般輸入的價格 |
|---|---|
| 快取寫入（5 分鐘有效期） | 1.25 倍 |
| 快取寫入（1 小時有效期） | 2 倍 |
| 快取讀取（一般模型） | 0.1 倍 |
| 快取讀取（Opus 5.5、Sonnet 5.5） | 0.05 倍 |

新 session 的第一輪要把整份入場費**寫進**快取；同一個 token，寫入價格是後面讀取的十幾到二十幾倍。之後每輪才享受便宜的快取讀取。

### 3. 重建理解：AI 重新讀檔、搞清楚狀況

新 session 不知道剛剛發生什麼，要讀 plan、讀程式碼才能接著做。NOW 與 ledger 的作用就是把這段縮到最短：直接告訴它做到哪、下一步是什麼。

### 關鍵事實：快取過期，舊 session 也會變冷

官方說明：快取預設有效期 **5 分鐘**，每次被使用時免費刷新（可另付費改用 1 小時）。

→ **超過有效期沒有新請求，快取就過期**。這時即使沒開新 session，下一輪也要把**整份累積的大 context** 重新寫入快取。

| 在 checkpoint 審查超過 5 分鐘後繼續工作 | 成本 |
|---|---|
| 繼續用舊 session | 整份大 context 重新寫入快取——**最貴的冷啟動** |
| `/clear` 後再 resume | 只寫入入場費＋NOW——**最便宜的冷啟動** |

審查 checkpoint、看 diff、決定要不要 commit，通常都超過 5 分鐘。所以**在 checkpoint 換 session，幾乎不比繼續用舊 session 多花錢，反而常更省**——這是槓桿一的另一個理由。

> 註：Claude Code 實際使用 5 分鐘或 1 小時快取，可能依版本與設定而不同，尚未在本機環境確認。若是 1 小時，這個效果只會出現在較長的休息之後。

### 什麼時候換 session

| 換 session 划算 | 不該換 |
|---|---|
| 已閒置超過快取有效期（舊 session 反正也冷了） | task 做到一半且正在連續工作（快取是熱的，換了要重建理解） |
| 一個 phase 或 plan 做完（後面用不到前面的過程） | 剩沒幾輪就能做完 |
| 主 context 已經很大、之後還要跑很多輪 | |

### 怎麼降低冷啟動成本

1. **CLAUDE.md 精簡**：入場費裡最能控制的部分。
2. **技能描述寫短**：清單上每個技能的描述都會載入。
3. **NOW 快照精簡**：它是入口，細節留在 ledger 與 checkpoint。
4. **交接時不重讀三天摘要**：那是上班時才需要的。
5. **新 session 一開始不大量讀檔**：只讀 NOW 指到的檔案。

### 怎麼量

用 `analyze-token-usage.py` 看 session 時：

- **第一則訊息的 `cache_creation`（快取寫入量）**＝這個 session 的冷啟動成本。
- 之後某一輪**突然出現很大的快取寫入**，通常代表中間離開太久、快取過期了。

---

## ★ 實際運作示範：照建議走完一天

> 示意例子：Cocos 專案新增**道具系統**，STANDARD 模式，假設一天剛好做完一輪。實際 phase 切法依功能而定；hook、Approval Handoff、回報規則需先實跑確認生效。

### 上班

```
你：上班
Claude：讀三天摘要 → git log 對照、確認日期連續 → 清空 NOW 手寫區 → 執行 now-snapshot.sh
        回報：「昨天沒有進行中的 workflow，今日目標：道具系統。」
```

主 context：CLAUDE.md、superpowers 介紹、三天摘要。

### Session 1：規劃

```
你：規劃道具系統
Claude：偵測到 Cocos 專案 → 進入 game-workflow → 問模式
你：STANDARD
Claude：建立 run-workflow/workflow-state.json 與 run-workflow/item-system/
        → brainstorming 討論需求
```

討論中你說「門檻值先放設定檔，業務還沒定」→ Claude **當場**寫進 NOW 手寫區決策欄（升級：否）。

```
Claude：寫 spec（含輕量骨架：要改的類別、介面、生命週期）
        → writing-plans 寫 plan
        → 【新增】plan 階段依賴檢查：標依賴、分層、合併同類 task
```

| Phase | 內容 | 建議執行方式 |
|---|---|---|
| phase-1 | 資料格式＋管理器、UI 面板的介面骨架 | inline |
| phase-2 | 管理器實作、UI 面板實作、6 種道具設定（合併一次派工） | SDD |
| phase-3 | 接進 3 個場景（合併一次派工）、整合測試 | inline |

```
Claude：寫 spec / plan 的 checkpoint（對話只顯示摘要與路徑）
你：核准
Claude：【Approval Handoff】核准內容寫進 checkpoint、workflow-state 改「APPROVED: phase-1」、
        核准時的討論寫進 NOW →「已記錄核准，可以 /clear 後輸入 resume 繼續。」
你：/clear
```

brainstorming 的來回討論全部清掉，只留 spec、plan、checkpoint、NOW。

### Session 2：phase-1（inline）

```
（/clear 後 hook 自動注入 NOW）
  快照：輪次 item-system（STANDARD）／PLAN／下一步：APPROVED: phase-1
  手寫區：門檻值放設定檔…
你：resume
Claude：恢復順序讀 workflow-state → 讀輪次資料夾 → 看到 APPROVED，不再問
        → phase-1 交接文件「Required Superpower：推薦 inline，理由：只有 2 個 task、彼此相依」
        → executing-plans 逐項做，每完成一個 task 由 task-done 腳本寫 ledger
        → 最後派一個審查 subagent，回到主線只有：
          SPEC: ✅  QUALITY: ✅  Critical: 0  Important: 0  Minor: 1
          Report: .superpowers/sdd/.../final-review.md
        → 寫 phase-1 checkpoint
你：核准 → Approval Handoff → /clear
```

### Session 3：phase-2（SDD）

```
你：resume
Claude：phase-2 交接文件「推薦 SDD，理由：3 件事彼此獨立、都只依賴 phase-1 介面」
        → 管理器：派實作者 → DONE → 派審查者 → 回 2 行 ✅✅
        → UI 面板：派實作者 → DONE → 審查回 2 行，Important: 1
             → 修正：把審查檔路徑交給實作者 → 再審 → ✅✅
        → 6 種道具設定：一次派工全部做完 → 審查一次
```

做到一半發現「改完 prefab 要重新整理預覽，否則載入舊資源」→ 寫進 NOW 手寫區踩坑欄（升級：是）。

**若此時自動壓縮**：hook 注入 NOW，快照區從 ledger 組出「Task 4 已完成」，superpowers 從 Task 5 接著做。

```
Claude：寫 phase-2 checkpoint，列出「本 phase 的決策與踩坑」
你：核准，那條踩坑升級
Claude：踩坑寫進專案 CLAUDE.md「已知的坑」（附日期與原因）→ Approval Handoff
你：/clear
```

### Session 4：phase-3（inline）

```
你：resume
Claude：3 個場景合併一次做完 → 整合測試 → 最終審查（回 2 行）
        → 最終 checkpoint → workflow-state 改 COMPLETE → 問是否歸檔
你：歸檔
Claude：寫 run-workflow/finish/item-system.md（＋HTML）→ 刪除輪次資料夾
```

### 下班

```
你：下班
Claude：執行 now-snapshot.sh
        → 彙整 NOW 手寫區 ＋ finish/item-system.md ＋ git log → 寫每日摘要
        → 檢查標「升級：是」但還沒搬的項目
        → 清空 NOW 手寫區
```

### 跟現在的做法比較

| | 現在 | 照建議走 |
|---|---|---|
| session 數 | 一天 1 個 | 一天 4 個（每個 checkpoint 換一次） |
| 主 context 最大 | 上班到下班的所有內容 | 一個 phase 的內容 |
| brainstorming 的討論 | 陪跑到下班 | phase-1 前就清掉，結論在 spec 與 NOW |
| phase-2 回到主線 | 每 task 一份完整審查回報 | 每 task 兩行判定 |
| 6 種設定、3 個場景 | 可能各派一次工 | 各自合併成一次 |
| 中途壓縮 | 可能忘了做到哪 | hook 注入 NOW，從 ledger 接著做 |
| 踩坑 | 只在對話裡，下次重踩 | 核准時升級進 CLAUDE.md |
| 下班摘要 | 從可能已壓縮的對話回想 | 從檔案和 git 彙整 |

### 你實際要多做的事

1. **每個 checkpoint 核准後**：輸入 `/clear`，再輸入 `resume`。
2. **每個 phase 開始前**：看推薦的執行方式，回答要用哪一種。
3. **核准 checkpoint 時**：順便決定哪些踩坑要升級。
4. **第一週**：挑一兩個 session 用 `analyze-token-usage.py` 量一下，跟現在比較。

其餘由檔案和 hook 處理：寫 ledger、組裝快照、壓縮後補回狀態。

---

## ★ 參考 Codex 規則的補強

> 2026-11-29 對照一份 Codex 的「Context 與狀態管理鐵律」後補上的項目。本節的修改已同步套用到前面相關段落（快照腳本、hook matcher、觸發點表、Stop hook、CLAUDE.md 骨架）。

### 對照的規則（摘要）

1. **冷啟動必讀**：新會話先讀 `docs/STATE.md` 與 `docs/PLAN.md` 才能改程式。
2. **微步存檔**：每完成一個子任務，或修改超過 2 個檔案，立刻更新 STATE：已完成的檔案與變更摘要、驗證結果（指令與結果）、明確的「下一個單一動作」。
3. **單次任務邊界**：每次只做 PLAN 裡一個未勾選的 task，完成後回報「請重開 Session」，嚴禁自動做下一個。

### 優點與缺點

| 優點 | 缺點 |
|---|---|
| 純文字指令，不依賴 hook／腳本，換工具也能用 | 全是軟規則，會漂移（Day 18），沒有機制擋下 |
| 一個 session 一個 task，context 壓到最小 | 驗證結果由 AI 自己寫，只算自述（Day 6–7） |
| 「改超過 2 個檔案」是看得見的觸發點 | 每個 task 都重付入場費（Day 16），PLAN 越長越貴 |
| 「下一個單一動作」讓恢復時不用猜 | 使用者變成排程器，每個 task 都要手動重開 |
| 每個 task 都有人把關（Day 25） | 沒有決策、踩坑欄位，也沒有升級路徑 |

### 逐項對照

| 項目 | Codex 規則 | 我們的設計 | 評估 |
|---|---|---|---|
| 冷啟動讀狀態 | 指令要求 | hook 自動注入 NOW；resume 依恢復順序 | 我們靠機制較可靠；**原本缺 startup 情境，已補** |
| 存檔時機 | 每個子任務，或改超過 2 個檔案 | task 完成時腳本寫 ledger；決策、踩坑當下寫 NOW | **原本沒存 task 中途進度，已補** |
| 記錄內容 | 變更檔案、驗證、下一個動作 | 快照＋決策＋踩坑 | **原本缺「下一個單一動作」，已補** |
| 驗證可信度 | AI 自己寫 | 腳本在測試通過時才寫 | 我們較好 |
| session 邊界 | 每個 task | 每個 phase（checkpoint） | 取捨不同，見補強 4 |
| 人工把關 | 每個 task | 每個 phase | 它較密但較累 |
| 決策與踩坑 | 無 | NOW 手寫區，核准時升級 | 我們有 |

### 補強 1：新開 session 也要注入 NOW

**原因**：原本 hook matcher 只有 `compact|clear`。關掉終端機、隔天重開一個 session（不是 `/clear`）時，NOW **不會被注入**。

**修改**：

- `.claude/settings.json` 的 SessionStart matcher 改成 `startup|compact|clear`（已更新於「★ 修正版」）。
- 專案 CLAUDE.md 加一條備援（已更新於第 0 節骨架）：

```markdown
- 新 session 開始時，先執行 `.claude/hooks/now-snapshot.sh` 並讀 NOW，才能動手改程式。
```

hook 不靠 AI 自覺，為主；CLAUDE.md 那條為備援。

### 補強 2：「修改 3 個以上檔案」觸發點＋Stop hook 門檻

**原因**：補上原本接受的缺口——task 做到一半時壓縮，中途進度會丟。同時降低 Stop hook 製造的額外喚醒。

**修改**：

- 觸發點表加一列（已更新於第 2 節）：

| 觸發事件 | 寫進哪一欄 | 判斷方式 |
|---|---|---|
| NOW 最後更新後，已修改 3 個以上檔案 | 下一個單一動作＋相關欄位 | 數檔案，不靠判斷 |

- Stop hook 從「有任何檔案比 NOW 新就擋」改成「**3 個以上**才擋」，並加上防重入判斷（已更新於第 4 節）。

**已在測試環境驗證**：1 個檔案變動 → 放行；3 個以上 → 擋下並列出檔案；本輪已被擋過（stop_hook_active）→ 放行；NOW 更新後 → 放行。

### 補強 3：NOW 手寫區加「下一個單一動作」

**原因**：快照區只知道「最後完成 Task 3」，不知道 Task 4 做到哪一步。

**修改**：NOW 手寫區新增一欄（範本、快照腳本的初始模板均已更新）：

```markdown
### 下一個單一動作
- Task 4：ItemPanel.onLoad 補上事件解除綁定，然後跑 npm test -- ItemPanel
```

寫法：**一個動作、一個驗證方式**，具體到檔名或方法名。

### 補強 4：單一 task 邊界只在特定情況使用

不全面採用（入場費、手動摩擦，且與 superpowers「task 之間不停」的設計衝突）。以下情況才在該 task 結束後走 Approval Handoff ＋ `/clear`：

- 單一 task 特別大（例如改很多檔案的重構）
- COMPLEX 模式裡的高風險 task
- 一開始就預期可能被壓縮的長 task

可在 plan 階段的依賴檢查時，把這類 task 標成「獨立 session」。

### 不照搬的部分

- **每個 task 都重開 session**：ledger 已能安全地從中途接回，不需要這麼頻繁的重開。
- **AI 自己寫驗證結果當唯一證據**：以 ledger（腳本寫入）為準，AI 寫的只當補充說明。

### 一句話

這套規則最值得學的是「看得見的觸發點」和「下一個單一動作」；我們的設計機制較多但觸發點不夠細。合起來：**觸發點要具體、執行要靠機制。**

---

## ★ 外部驅動迴圈（Codex 範例）

> 2026-11-29 討論：一支 bash 腳本，只要 `docs/PLAN.md` 還有 `- [ ]`，就開一個全新的 Codex 做一個 task。它是把「完成後請重開 Session」自動化。

### 它是什麼

```
bash 迴圈（不是 AI，沒有 context）
  └ 還有未勾選的 task？
       ├ 有 → 開一個全新的 Codex → 做一個 task → 勾選 → 結束、銷毀 → 回到迴圈頂端
       └ 沒有 → 結束
```

**最厲害的地方：控制者不是 AI。** Day 5 的問題是主控每被喚醒一次就重讀越來越大的 context；這裡派工的控制者是 bash，沒有 context、不會膨脹、沒有喚醒成本。

| 文章概念 | 這支腳本 |
|---|---|
| Day 10「單輪即滅」 | 每個 task 一個 Codex，跑完即銷毀 |
| Day 22–23「排程不能交給 agent」 | 迴圈在 agent 外面 |
| Day 24「失敗就停，不自動重試」 | 結束代碼非 0 就 `break` |
| Day 7「Git 是證據」 | 原版每個 task 一筆 commit（後來依需求取消，見下方） |

### 原版的四個風險

1. **結束代碼 0 ≠ task 完成，可能無限空轉**：agent 沒勾選就結束，下一圈又找到同一個 `- [ ]`，無人看管地燒額度。
2. **完成與否全由 agent 自述**：勾選、驗證、寫 STATE 都是 agent 自己做（Day 6–7 只算自述）。
3. **需要人決定時沒有退路**：只能硬決定，或什麼都不做（又觸發空轉）。
4. **`--full-auto` ＋無人看管**：Day 25——沒有人在時，不能做需要人當下判斷的決定。

### 加固版（不 commit）

由腳本自己檢查結果，不採信 agent 自述；agent 不 commit，每個 task 只留一個不進 git log 的快照，全部跑完由你自己一次 commit。

```bash
#!/usr/bin/env bash
# 外部迴圈（不 commit 版）：每個 task 開一個全新的 agent，由腳本自己檢查結果
# 每個 task 完成後只留一個「快照」（不進 git log），全部做完再由你自己一次 commit
set -u
PLAN=docs/PLAN.md
STATE=docs/STATE.md
MAX=20                             # 最多跑幾個 task，避免失控燒額度
TEST_CMD="${TEST_CMD:-npm test}"   # 獨立驗證指令，依專案修改

count_open() { grep -c '^[[:space:]]*- \[ \]' "$PLAN"; }
tree_sig()   { git status --porcelain=v1 -uall | sort | sha1sum; git diff | sha1sum; }

head_start=$(git rev-parse HEAD)
i=0
while [ "$(count_open)" -gt 0 ]; do
  i=$((i+1))
  [ "$i" -gt "$MAX" ] && { echo "⏹ 已達上限 $MAX 個 task，停止"; break; }
  before=$(count_open)
  sig_before=$(tree_sig)

  codex exec --full-auto "請讀取 AGENTS.md、docs/STATE.md 與 docs/PLAN.md。找出第一個未完成的 '- [ ]' 任務並完成它。通過驗證後改為 '- [x]'、更新 docs/STATE.md。不要執行 git commit。若無法完成或需要人決定，在 STATE.md 第一行寫 'BLOCKED: 原因' 後結束，不要勾選。" \
    || { echo "❌ agent 異常結束"; break; }

  # 以下由腳本自己檢查，不採信 agent 的自述
  [ "$(git rev-parse HEAD)" = "$head_start" ] || { echo "⚠️ agent 自行 commit 了，違反規則，停止"; break; }
  grep -q '^BLOCKED:' "$STATE" && { echo "⛔ $(grep -m1 '^BLOCKED:' "$STATE")"; break; }
  [ "$(count_open)" -lt "$before" ] || { echo "⚠️ 沒有 task 被勾選，停止以免空轉"; break; }
  [ "$(tree_sig)" != "$sig_before" ] || { echo "⚠️ 工作區沒有任何變動，停止"; break; }
  $TEST_CMD > .loop-test.log 2>&1 || { echo "❌ 獨立驗證失敗，見 .loop-test.log"; break; }

  # 留一個不進 git log 的快照，方便退回到這個 task 完成時的狀態
  git add -A   # 只加入暫存區（不 commit），讓新檔也進快照
  snap=$(git stash create "loop task $i")
  [ -n "$snap" ] && git update-ref "refs/loop/task-$i" "$snap"
  echo "✅ 第 $i 個 task 完成，剩 $(count_open) 個（快照：refs/loop/task-$i）"
  sleep 2
done

echo "📌 全部跑完後請自行檢查 git diff，再一次 commit。"
```

| 檢查 | 解決的風險 |
|---|---|
| agent 自行 commit → 停止 | 違反「commit 由人決定」 |
| `BLOCKED:` 出口 | 需要人決定時有明確退路 |
| 勾選數沒減少 → 停止 | 空轉 |
| 工作區沒有變動 → 停止 | agent 說做完了其實沒有 |
| 腳本自己跑測試 | 驗證不再只是自述 |
| `MAX` 上限 | 前面都漏了也最多跑 20 個 |
| 每個 task 留快照 | 不 commit 也能退回單一 task |

**已用假 agent 測試**：正常跑完 3 個 task（commit 數 0、git log 不變、留 3 個快照）；退回第 1 個快照（含新建檔案）正確；agent 擅自 commit、什麼都沒做、測試失敗，都會停下。

常用操作：

```bash
# 看某個 task 改了什麼
git diff HEAD refs/loop/task-2

# 退回到第 1 個 task 完成時的狀態
git checkout refs/loop/task-1 -- .

# 確認後自己一次 commit，再清掉快照
git add -A && git commit -m "feat: 道具系統"
git for-each-ref refs/loop --format='%(refname)' | xargs -n1 git update-ref -d
```

使用前：

1. `.loop-test.log` 加進 `.gitignore`。
2. 在獨立的 branch 或 worktree 上跑。
3. 第一次把 `MAX` 設成 1 或 2，人在旁邊看著跑。

### 與 SDD 的比較

| | 外部迴圈 | SDD（superpowers） |
|---|---|---|
| 控制者 | bash，沒有 context | 主 session，會累積 |
| 每個 task 的 context | 全新 | 全新（實作 subagent） |
| 每個 task 的審查 | 沒有，只有測試 | 有（規格＋品質） |
| 需要判斷時 | 只能停下 | 主控可裁決，寫進 ledger 的 Ruling |
| 人工把關 | 沒有，跑完才看 | checkpoint ＋ Approval Handoff |

Claude Code 也有無頭模式（`claude -p`），但與 game-workflow 的 checkpoint 硬閘門**直接衝突**（無人看管等於跳過所有核准點），且無頭模式的權限要另外設定。

- **適合**：phase 內、已核准的機械性 task（6 種道具設定、依固定格式補資料、批次改名）；夜間跑完、隔天審查。
- **不適合**：需要設計判斷的 task；會動到不可逆操作的 task（刪除、推送、發布）。

---

## ★ Commit 由人決定：AI 不 commit 的完整配置

> 原則：**commit 的主動權不交給 AI。** 由你決定什麼時候 commit，就等於由你決定什麼成為正式紀錄（Day 7、Day 25）。
> 本節取代前面各節中「每個 task commit」與 review-package 的用法。

### 先更正：沒有每個 task 都 commit 時，實際會怎樣

先前說「拿掉 commit 會壞掉」講得太絕對。讀過 superpowers 6.4.2 的腳本後，實際情況是**流程不會停，但一部分功能會悄悄失效**：

| 環節 | 腳本怎麼做 | 沒有 commit 時 | 感覺得到嗎 |
|---|---|---|---|
| task-start | 記錄目前 HEAD 當起點 | 正常 | 不會 |
| task-done（寫 ledger） | 測試**通過才寫**；commit 範圍記成「起點..HEAD」 | 照樣寫，範圍變成 `abc1234..abc1234`（無意義） | 不會 |
| review-package | 範圍是空的就**報錯結束**（empty commit range） | 報錯 | 通常不會，見下 |
| 壓縮後恢復 | 看 ledger 與 git log | ledger 還在，大致能恢復；git log 沒線索 | 不太會 |
| 退回單一 task | 退回那個 task 的 commit | 沒得退 | 要退時才發現 |

review-package 報錯時，控制者（AI）多半會自己想辦法繼續：自己跑 `git diff` 把改動交給審查者（diff 進了主線，抵銷槓桿二）、審查範圍變成「所有未 commit 的改動」、甚至簡化或跳過審查。流程看似照常跑完，但審查沒照設計進行（Day 6）。

**確認過去的情況**：看專案 `.superpowers/sdd/<plan>/` 下的 `progress.md` 是否 `commits` 前後同一個 hash，以及有沒有 `review-*.diff` 檔。資料夾不存在則代表過去的 phase 沒用到 ledger 與審查腳本。

### 要解決的兩件事

1. **用機制擋住，不只靠規則**：superpowers 流程寫著「照 plan 的 commit 步驟 commit」，只在文件寫「不准 commit」會互相衝突。
2. **沒有 commit，審查要有東西可以比對**：否則 review-package 報錯，AI 會臨時湊一份 diff。

### 1. 用機制擋住 AI 執行 commit

`.claude/hooks/block-git-write.sh`（PreToolUse hook）：

```bash
#!/usr/bin/env bash
# PreToolUse（Bash）：擋下 AI 執行會改寫 git 歷史或遠端的指令
# commit / push / merge / rebase / reset / tag / cherry-pick / revert / am / stash（不含 stash create）
cmd=$(jq -r '.tool_input.command // ""')
if printf '%s' "$cmd" | grep -Eq '(^|[^[:alnum:]_-])git([[:space:]]+-[^[:space:]]+([[:space:]]+[^-[:space:]][^[:space:]]*)?)*[[:space:]]+(commit|push|merge|rebase|reset|tag|cherry-pick|revert|am)([[:space:]]|$)'; then
  echo "此專案不允許 AI 執行 commit、push 或改寫 git 歷史。請停下，並告訴使用者需要 commit 的內容與建議訊息，由使用者自己執行。" >&2
  exit 2
fi
exit 0
```

`.claude/settings.json`（兩層：權限設定＋hook；與 SessionStart、Stop 的設定並列在同一個 `hooks` 物件內）：

```json
{
  "permissions": {
    "deny": ["Bash(git commit:*)", "Bash(git push:*)"]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-git-write.sh" }
        ]
      }
    ]
  }
}
```

測試結果：

| 指令 | 結果 |
|---|---|
| `git commit -m "x"` | 擋下 |
| `git -C . commit -am x`（換寫法） | 擋下 |
| `cd src && git push origin main` | 擋下 |
| `sh -c "git commit -m x"`（包在 shell 裡） | 擋下 |
| `git -c user.name=a commit -m x` | 擋下 |
| `git reset --hard HEAD~1` | 擋下 |
| `git status`、`git diff`、`git log`、`git stash create` | 放行 |
| `npm test -- commit-panel`（字裡有 commit） | 放行 |
| `echo "git commit 範例"` | 擋下（誤擋，寧可多擋） |

為什麼兩層：Day 8——權限設定只比對字面，換寫法就能繞過，所以再加 hook。hook 也不是沙箱（git alias、預寫的腳本仍可能繞過），能擋絕大多數情況，但不是絕對保證。

### 2. 不用 commit 也能正確審查：工作區快照

每個 task 開始與結束時，把**當時工作區的樣子**拍成快照（git tree 物件），審查時比對兩個快照。**不是 commit、不出現在 git log、不動你的暫存區。**

`.claude/hooks/wt-snap`（拍快照）：

```bash
#!/usr/bin/env bash
# 把「目前工作區的樣子」存成一個 tree 物件，印出它的 id
# 不 commit、不動你的暫存區（用暫時的 index 檔），也不會出現在 git log
set -euo pipefail
tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT
real_index="$(git rev-parse --git-dir)/index"
[ -f "$real_index" ] && cp "$real_index" "$tmp"
GIT_INDEX_FILE="$tmp" git add -A
GIT_INDEX_FILE="$tmp" git write-tree
```

`.claude/hooks/wt-review`（產生審查用 diff 檔）：

```bash
#!/usr/bin/env bash
# 產生審查用 diff 檔（不需要 commit）
# 用法：wt-review BASE [HEAD] [OUTFILE]
#   BASE / HEAD 可以是 commit 或 wt-snap 印出的 tree id；HEAD 省略時用目前工作區
set -euo pipefail
base=${1:?usage: wt-review BASE [HEAD] [OUTFILE]}
head=${2:-$("$(dirname "$0")/wt-snap")}
out=${3:-"$(git rev-parse --show-toplevel)/.superpowers/review-${base:0:7}..${head:0:7}.diff"}
mkdir -p "$(dirname "$out")"
files=$(git diff --name-only "$base" "$head" | wc -l | tr -d ' ')
[ "$files" -gt 0 ] || { echo "沒有任何變動：${base:0:7}..${head:0:7}" >&2; exit 3; }
{
  echo "# Review package (working tree): ${base:0:7}..${head:0:7}"
  echo
  echo "## Files changed"
  git diff --stat "$base" "$head"
  echo
  echo "## Diff"
  git diff -U10 "$base" "$head"
} > "$out"
echo "wrote ${out}: ${files} file(s), $(wc -c < "$out" | tr -d ' ') bytes"
```

測試結果：

- 連續兩個 task 各拍快照，兩份 diff **只含各自 task 的改動**（含新建檔案）。
- 跑完後 **commit 數不變、暫存區沒被動到**。
- 兩次快照相同時回報「沒有任何變動」並結束，不產生空的審查檔。

審查檔預設寫在 `.superpowers/`，建議加進 `.gitignore`。

### 3. 寫進交接模板 `phase-execution-handoff-template.md`

```markdown
## Git Rules (no AI commits)

- Never run git commit / push / merge / rebase / reset. A hook blocks them.
- Where a skill or plan says "commit", do not commit. Record the task
  boundary instead: run `.claude/hooks/wt-snap` and use the printed tree id.
- Task start: BASE = output of `.claude/hooks/wt-snap`.
- Task review: run `.claude/hooks/wt-review BASE`, pass the printed path to
  the reviewer instead of using review-package.
- Final review: `.claude/hooks/wt-review <commit at phase start>`.
- At checkpoint: list changed files and a suggested commit message for the
  user. The user decides whether and when to commit.
```

ledger 的 `commits abc..abc` 仍會前後相同（task-done 屬外掛，不改它），只影響那一行外觀；「測試通過才寫入」的機制不受影響。

### 4. checkpoint 時的流程

```
Claude：寫好 checkpoint，附「變更檔案清單＋建議的 commit 訊息」，停下
你：用 git diff 檢查 → 自己決定要不要 commit、怎麼切 → 核准 checkpoint
Claude：Approval Handoff
你：/clear → resume
```

commit 次數與時機由你決定（每個 phase 一次，或整個功能一次）。下一個 phase 的審查起點，用你最後一次 commit，或 phase 開始時拍的快照。

### 若願意在工作分支上讓 commit 存在（參考，不採用）

另一種做法是 task commit 留在工作分支、合併時 `git merge --squash`，主分支每個功能只有一個 commit。但這仍需要 AI 在工作分支上 commit，**不符合「commit 不交給 AI」的原則**，僅列為參考。

---

## 0. 檔案分工總覽

| 檔案 | 記錄什麼 | 不記什麼 | 生命週期 | 誰讀、何時讀 |
|---|---|---|---|---|
| **專案 `./CLAUDE.md`** | 專案的**規則狀態**：架構、慣例、常用指令、禁令、已確認的決策、反覆踩過的坑 | 進度、今天做了什麼、暫時的嘗試 | 長期；進版控，跟程式碼一起演進 | 每個 session 自動載入；`/compact` 後重新讀取 |
| **`NOW.md`** | 單一入口：**快照區**（腳本從 workflow-state 與 ledger 組裝）＋**手寫區**（決策、踩坑、workflow 外的工作）；詳見修正版 | 長期規則（要升級進 CLAUDE.md） | 短期；手寫區下班彙整後清空 | 交接、壓縮、`/clear` 時由腳本組裝並注入 |
| **plan 檔** | 單一 workflow 的步驟與勾選進度、每項驗證結果 | 跨 workflow 的事 | 該 workflow 結束即完成 | 執行中、壓縮時補回 |
| **每日摘要** | 一天的結論：完成、驗證、決策、踩坑、明日第一步 | 過程細節 | 保留；上班讀三天內 | 上班時主動讀 |

**流向：** plan 檔 / NOW.md（輪次）→ 每日摘要（一天）→ CLAUDE.md（長期規則）。
越往右越精簡、越長期；只有確認長期有效的東西才往右升級。

### 專案 CLAUDE.md 骨架

```markdown
# <專案名稱>

## 專案概要
（一兩句說明專案目的與技術棧）

## 架構與目錄
## 常用指令
（build / test / lint / 部署，附完整指令）

## 開發慣例
## 禁令
（不准做的事，附原因）

## 已確認的決策
（決策 — 理由 — 日期）

## 已知的坑
（症狀 — 原因 — 處理方式）

## 工作狀態紀錄規則
- 輪次狀態寫在 `.claude/state/NOW.md`，依下列觸發點隨做隨寫：
  task 打勾、驗證結果出來、做出決策、被糾正或同錯第二次、切換 task 前、要離開或 context 快滿、NOW 更新後已改 3 個以上檔案
- 新 session 開始時，先執行 `.claude/hooks/now-snapshot.sh` 並讀 NOW，才能動手改程式
- 對話中口頭交代的長期規則，立即寫進本檔對應段落
```

控制在約 200 行內；只跟特定檔案相關的規則，改用帶 `paths:` frontmatter 的 `.claude/rules/*.md`。

### 什麼時候才寫進專案 CLAUDE.md

原則：**CLAUDE.md 的每一行，每個 session 每一輪都要付費。** 只寫「每次開工都需要知道」的東西。

**判斷標準：三個問題都要過**

1. **下次開新 session，Claude 不知道這件事會出錯嗎？** 不會出錯，就留在 NOW.md 或摘要。
2. **它下週、下個月還成立嗎？** 只對今天這個 task 有效的不寫。
3. **指得出它是因為哪件事寫進來的嗎？** 每條規則要指得出觸發它的事件；指不出來的，標明「預防性」（Day 28）。

**典型該寫進去的情況**

| 情況 | 例子 | 對應文章 |
|---|---|---|
| 同一件事講了第二次 | 「這個專案用 pnpm，不要用 npm」 | Day 1：不想講第五次，就寫成檔案 |
| 踩坑會重複發生 | 「改完後端要重啟 queue worker」 | Day 6：一次事故換一行檢查清單 |
| 決策已經定案 | 「門檻值放設定檔，不放 DB」且業務已確認 | 從 NOW.md 決策欄升級 |
| 口頭交代了長期規則 | 「以後 commit 訊息都用中文」 | 當下就寫，不等下班 |
| 新增或修改了常用指令、架構 | 測試指令改了、加了新的目錄層 | 規則跟程式碼一起演進 |

**不該寫進去的**

- 今天做了什麼、進度到哪：放 NOW.md 和每日摘要
- 還沒定案的決策：先標「升級：否」，定案後再搬
- 只跟某類檔案有關的規則：改用帶 `paths:` 的 `.claude/rules/*.md`
- 一次性的嘗試與失敗：寫在踩坑欄，同樣的坑第二次出現才升級

**寫入時機**

- **主要在下班**：檢查今天 NOW.md 與摘要中標「升級：是」的項目，一次搬進去。
- **例外是口頭規則**：對話中說出長期規則的當下就寫，因為它只存在對話裡，下班前可能已被壓縮掉。

**寫的格式：附理由與來源**

```markdown
## 已知的坑
- 改完後端要重啟 queue worker，否則仍跑舊程式碼（2026-11-29，會員等級 API 驗收失敗）
```

附上理由，日後才能判斷這條還需不需要；規則進版控才有 diff、有 blame、可以被質疑（Day 1）。

**別忘了刪**

CLAUDE.md 不是只增不減。架構改了、坑已從根本修掉、舊決策被推翻，對應的行就刪掉。過時規則不只浪費每輪成本，還可能讓 Claude 照著錯的規則做。

> 一句話：每次開工都需要知道、會長期成立、指得出原因的，才寫進 CLAUDE.md；一般在下班時升級，口頭規則當下就寫。

---

## 1. 要記錄什麼

依性質分成四類，各放在不同的地方：

| 類別 | 內容 | 放哪裡 | 為什麼 |
|---|---|---|---|
| **規則** | 長期有效的專案規範、架構、禁令、反覆踩過的坑 | 專案的 `./CLAUDE.md`（進版控） | 跟程式碼走同一條時間線，有 diff、有歷史，換環境也帶得走 |
| **個人偏好** | 跨專案的語言、風格、通用習慣 | `~/.claude/CLAUDE.md` | 只放真正跨專案的東西，避免每個專案都替別的專案的規則付費 |
| **過程狀態** | 正在做什麼、做完了哪些、每項怎麼驗證的 | superpowers 的 plan 檔（checkbox 加註記） | 壓縮會丟對話，不會丟檔案 |
| **結論摘要** | 決策與理由、踩坑、驗證結果、未完成事項、下一步 | 每日摘要 md（固定欄位） | 讓上班技能讀三天內的連續脈絡 |

### 原則

- 每一筆紀錄都要盡量附上**可核對的依據**：commit hash、檔案路徑、跑過的指令和結果。只寫「已完成」是 AI 的自述，有依據才算證據（Day 6–7）。
- 摘要裡長期有效的決策和踩坑，要**升級**進 CLAUDE.md，不然三天後就會掉出窗口。
- 防失憶只需要寫進磁碟上的檔案，**不需要 commit**。commit 是為了留歷史和保存版本。

### 每日摘要建議格式

```markdown
## YYYY-MM-DD
- 完成：（每項附 commit hash 或檔案路徑）
- 已驗證：（跑過的指令 → 結果）
- 未完成 / 卡住：
- 決策：（是否要升級進 CLAUDE.md：是／否）
- 踩坑：
- 明日第一步：
```

### 工作狀態檔模板（NOW.md）

> ⚠️ 已由「★ 修正版」的兩區式 NOW 取代；使用 game-workflow 時，「正在做／已完成／下一步」改由快照區自動產生。以下保留為 workflow 外工作的參考。

放在 `.claude/state/NOW.md`，隨做隨寫，下班彙整進每日摘要後清空。
使用 superpowers 時可不另建：plan 檔的 checkbox 與註記已涵蓋「正在做」「已完成」，其餘三欄寫在 plan 檔最下方。

> 註：此模板為討論中提出的建議，非原文作者的格式；各欄設計參考作者 Day 7、9、10、11、12 的做法。

```markdown
# 目前工作狀態（隨做隨寫，下班後清空）
## 正在做
## 已完成（附 commit / 檔案）
## 決策與理由
## 踩坑
## 下一步
```

| 欄位 | 對應作者的做法 |
|---|---|
| 正在做 | Day 9：壓縮後「花了幾輪才問出來的狀態」多半會消失 |
| 已完成（附 commit / 檔案） | Day 7、12：回報要附觸及檔案與可核對的依據 |
| 決策與理由 | Day 11：記憶系統的「決策」類，最常被回頭查 |
| 踩坑 | Day 11「錯誤／警告」類；Day 6：一次事故換一行檢查清單 |
| 下一步 | Day 10：結束等於失憶，下一輪要知道從哪接 |
| 下班後清空 | Day 9：先寫收尾摘要，清理排最後 |

填寫範例（內容為虛構示意）：

```markdown
# 目前工作狀態（隨做隨寫，下班後清空）

## 正在做
- 會員等級頁的權限檢查（plan: docs/superpowers/plans/2026-11-29-member-level.md，task 3/5）

## 已完成（附 commit / 檔案）
- task 1 新增等級資料表 → a1b2c3d，migrations/2026_11_29_levels.sql
  驗證：php artisan migrate:status → 已執行
- task 2 等級 API → e4f5g6h，app/Http/Controllers/LevelController.php
  驗證：curl /api/levels → 200，回傳 3 筆

## 決策與理由
- 門檻值先寫在設定檔，不寫進 DB：業務數值還沒定案，改設定檔比較快
  （升級進 CLAUDE.md：否，定案後再決定）

## 踩坑
- 改完後端要重啟 queue worker，不然它還跑舊程式碼
  （升級進 CLAUDE.md：是）

## 下一步
- task 3：非管理員呼叫 PUT /api/levels 要回 403
```

作者原文實際出現的格式是**回報五欄**（Day 12），可作為執行者回報的參考：

```
狀態：完成 / 部分完成 / 受阻（三選一）
已驗證：指令 → 數字（沒實際跑過的不要寫）
改了哪些檔：
卡住在哪：
需要主控知情或裁決的事：
```
上限 40 行、2,000 字元，五欄以外的內容回收時一律丟棄。

---

## 2. 記錄的時機

| 時機 | 動作 | 防的是什麼 |
|---|---|---|
| **每完成一個 task** | 在 plan 檔打勾，旁邊加一行「驗證：指令 → 結果」；有決策或踩坑就順手記一行 | 中途壓縮造成的失憶，這是最關鍵的一層 |
| **壓縮發生時** | SessionStart（`compact`）hook 自動把進行中的 plan 注入回來 | 壓縮後忘記做到哪裡 |
| **每完成一個 plan** | 把決策、踩坑、驗證結果寫進每日摘要，可以順便 commit | 把過程提煉成結論 |
| **下班** | 從當天的 plan 檔加上 `git log` 彙整摘要，不靠對話回想；判斷哪些決策要升級進 CLAUDE.md | 摘要是從失憶後的 session 寫出來的 |
| **上班** | 讀三天內的摘要，檢查日期是否連續，再用 `git log` 對照 | 漏跑下班技能、摘要寫錯卻沒人發現 |

### 「隨做隨寫」的具體觸發點

「隨做隨寫」若靠 AI 自覺判斷一定會漂移（Day 18），所以拆成看得見的事件。此表寫進專案 CLAUDE.md：

| 觸發事件 | 寫進哪一欄 | 判斷方式 |
|---|---|---|
| plan 的一個 task 打勾 | 正在做 → 已完成 | 打勾和寫狀態**同一個動作完成** |
| 跑完驗證指令、拿到結果 | 已完成的「驗證：指令 → 結果」 | 結果一出來就寫，不等整個 task 做完 |
| 在兩個做法之間選了一個 | 決策與理由 | 包括 Claude 提選項、你挑了其中一個 |
| 你糾正 Claude，或同一錯誤修第二次 | 踩坑 | Day 1 的訊號：同一件事不想講第二次 |
| 切換到下一個 task 之前 | 下一步 | 離開當前 task 前先寫接續點 |
| 你要離開，或 `/context` 顯示快滿 | 全部檢查一遍 | 壓縮最可能發生的前一刻 |
| NOW 最後更新後，已修改 3 個以上檔案 | 下一個單一動作＋相關欄位 | 數檔案，不靠判斷（Codex 規則借鏡；Stop hook 兜底） |

| 你在對話中說出「以後都要這樣」「這裡不要用 X」 | 長期規則 → CLAUDE.md；僅限本次 → NOW.md 決策欄 | 口頭規則只存在對話裡，壓縮後可能消失（Day 1） |

前兩項綁在明確動作上，最容易做到；後幾項較依賴判斷，是最常漏的地方，所以要用第 4 節的 Stop hook 兜底。

---

## 3. 壓縮後補回狀態的 hook

> ⚠️ 已由「★ 修正版」的 `restore-now.sh` 取代：game-workflow 的 plan 放在 `run-workflow/<round>/`，不是 `docs/superpowers/plans/`。以下保留為原始思路。

`.claude/settings.json`：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/restore-state.sh" }
        ]
      }
    ]
  }
}
```

`.claude/hooks/restore-state.sh`：

```bash
#!/usr/bin/env bash
dir="$CLAUDE_PROJECT_DIR/docs/superpowers/plans"
[ -d "$dir" ] || exit 0
plan=$(grep -l -- '- \[ \]' "$dir"/*.md 2>/dev/null | xargs -r ls -t | head -1)
[ -n "$plan" ] || exit 0
{ echo "壓縮前進行中的計畫檔：${plan#$CLAUDE_PROJECT_DIR/}"; head -c 9000 "$plan"; } \
  | jq -Rs '{hookSpecificOutput:{hookEventName:"SessionStart",additionalContext:.}}'
```

注意事項：

- additionalContext 上限 10,000 字元，建議寫成事實陳述而非命令句。
- 設定好後手動跑一次 `/compact`，再問 Claude「目前在做什麼」，確認真的有補回來（Day 9：hook 寫得對 ≠ hook 有生效）。
- plan 檔路徑依你安裝的 superpowers 版本調整。
- Windows 環境下 bash 腳本需透過 Git Bash 執行，並確認已安裝 `jq`。

---

## 4. 漏寫兜底的 Stop hook

> ⚠️ 優先度降低：task 完成紀錄已由 superpowers 的 task-done 腳本在測試通過時自動寫入 ledger。此 hook 僅在手寫區常漏寫時才考慮。

Stop hook 在 Claude 完成回應時觸發，可以回傳 `decision: "block"` 讓它不能結束、繼續工作。
用途：**NOW 最後更新後已改 3 個以上檔案、卻沒更新 NOW，就要求先補寫再結束。**

`.claude/hooks/check-state.sh`（已依「★ 參考 Codex 規則的補強」更新：3 個以上檔案才擋、加防重入）：

```bash
#!/usr/bin/env bash
# Stop hook：改了 3 個以上檔案、NOW 卻沒更新，就要求先補寫再結束本輪
input=$(cat)
# 防無限迴圈：本輪已經被擋過一次就放行（欄位名稱請依官方文件確認）
[ "$(printf '%s' "$input" | jq -r '.stop_hook_active // false' 2>/dev/null)" = "true" ] && exit 0

cd "$CLAUDE_PROJECT_DIR" || exit 0
state=".claude/state/NOW.md"
threshold=3
[ -f "$state" ] || exit 0

# 比 NOW 還新的變更檔（排除 NOW 本身與被 gitignore 的檔）
changed=$(git ls-files -m -o --exclude-standard 2>/dev/null \
  | grep -v "^$state$" \
  | while read -r f; do [ "$f" -nt "$state" ] && echo "$f"; done)
count=$(printf '%s\n' "$changed" | grep -c .)
[ "$count" -lt "$threshold" ] && exit 0

jq -n --arg files "$changed" --arg n "$count" --arg s "$state" '{
  decision: "block",
  reason: ("NOW 最後更新後已有 " + $n + " 個檔案變動，請先更新 " + $s + " 的「下一個單一動作」與相關欄位，再結束本輪：\n" + $files)
}'
```

`.claude/settings.json` 註冊（與 SessionStart 並列在同一個 `hooks` 物件內）：

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [ { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/check-state.sh" } ] }
    ]
  }
}
```

設計重點：

- **只看事實，不靠判斷**：比對檔案時間，不問 AI 覺得該不該寫（同 Day 5「數 calls 就知道」）。
- **會自己解除**：狀態檔更新後就比其他檔案新，下一次檢查即放行。
- 只回答問題、沒改檔案的回合不受影響。

注意事項：

1. **可能太頻繁**：連續修改時每輪都會被要求更新。覺得太密可先只用 CLAUDE.md 軟規則，確認常漏再加 hook。
2. **防無限迴圈**：永遠回傳 block 會讓 session 一直跑。正式使用前查官方文件 Stop 段落的 `stop_hook_active` 說明，加上防重入判斷。
3. **Windows 需 Git Bash 執行**，並安裝 `jq`。
4. **寫完要測**：故意改一個檔、不更新狀態檔，確認 Claude 會被擋下要求補寫（Day 9：hook 存在 ≠ hook 有生效）。

---

## 5. 單一 session 的管理：一個 workflow 一個 session

### 現況的問題

目前做法是一個 session 從上班跑到下班，中間經歷好幾輪 workflow。這正是 Day 3 的形狀：

- 早上第一個 workflow 的所有過程，到下午第三個 workflow 還在陪跑。
- 每多一輪都要把上午所有內容重讀一次；作者 Day 16 指出長 session 的累計成本接近 O(n²)。
- 一天下來幾乎必定經歷壓縮，中途失憶、下班摘要不完整，都是這個結構的自然結果。

### 為什麼 session 會越跑越差

- **變慢**：每輪都要處理整份 context，context 越長每輪越重（Day 3：前段每輪重讀兩百多萬 tokens，後段八百多萬）。
- **品質下降**的三個來源：
  1. **舊東西沒有離開**：失敗的嘗試、舊版檔案內容、走不通的方向都還在，模型可能拿錯版本。
  2. **重點被稀釋**：開頭交代的重點被幾十輪工具輸出夾在中間。
  3. **口頭規則最脆弱**：只存在對話裡，壓縮後可能消失；專案根目錄的 CLAUDE.md 則會在 `/compact` 後重新從磁碟讀取。

### session 生命週期與對策

| 階段 | 會發生什麼 | 可以做什麼 |
|---|---|---|
| **開場** | 付入場費：CLAUDE.md、規則、工具定義、讀進來的摘要 | CLAUDE.md 精簡（官方建議約 200 行內）；只讀必要的摘要 |
| **工作中** | 東西持續累積，且每輪陪跑 | 大輸出不進主對話（用 grep / head 或交給 subagent）；口頭規則立刻落檔；走不通及早止損 |
| **壓縮** | 由模型決定保留什麼 | 先把狀態寫進檔案再壓；用第 3 節 hook 補回 plan |
| **收尾** | 寫摘要、清理 | 從檔案和 git 彙整，不從對話回想 |

**走不通時換 session，比繼續修更好**：同一問題修了兩三次還沒好，對話裡已堆滿錯誤嘗試。把「試過什麼、為什麼不行」寫進 NOW.md 踩坑欄，開新 session，新 session 只看到結論。

### `/compact` 與開新 session 怎麼選

| | `/compact` | 開新 session，從 NOW.md 接回 |
|---|---|---|
| 誰決定保留什麼 | 模型 | 自己（寫在檔案裡的內容） |
| 失敗的嘗試 | 可能留下部分摘要 | 只留下寫下的結論 |
| 適合時機 | task 做到一半、重來太貴 | 段落或 plan 做完、換方向、出現品質下降徵兆 |

**預設開新 session，必要時才 compact。** 真要壓縮時，先更新狀態檔，在段落之間主動做，不等它在中途自動觸發。（同 Day 11：作者拔掉自動記憶，因為內容由機器決定、不受控。）

### 什麼時候該換 session

出現任一情況就換：

- 一個 plan 做完
- 工作方向改了（例如從開發功能變成修另一個 bug）
- 同一個錯誤修了第二次
- Claude 忘了前面講過的事，或開始自相矛盾
- `/context` 顯示已經用掉很多

### 一天的建議流程

> ⚠️ 使用 game-workflow 時，請改用「★ 修正版」的流程：以 checkpoint 作為換 session 點，`/clear` 後由 hook 自動注入 NOW。

superpowers 本身也這樣設計：executing-plans 的用途就是「在另一個 session 裡執行寫好的計畫」。

```
上班（一次）
 └ 讀三天摘要 → 用 git log 對照 → 建立今天的 NOW.md（今日目標）

workflow 1（session A）
 └ brainstorming → writing-plans → 執行 → 驗證
 └ 小下班：更新 NOW.md（結論、決策、踩坑、下一步）→ /clear 或開新 session

workflow 2（session B）
 └ 交接：讀 NOW.md ＋ 目前的 plan 檔 → 繼續做
 └ 小下班 → /clear

……

下班（一次）
 └ 彙整今天的 NOW.md、各 plan 檔、git log → 寫每日摘要 → 決策升級進 CLAUDE.md → 清空 NOW.md
```

### 技能從兩個變成四個

| 技能 | 時機 | 讀什麼 | 寫什麼 |
|---|---|---|---|
| **上班** | 每天一次 | 三天摘要、git log | 建立 NOW.md |
| **交接**（新增） | 每個新 workflow 開始 | NOW.md、目前的 plan 檔 | 不寫 |
| **小下班**（新增，可併入交接） | 每個 workflow 結束 | 這輪做了什麼 | 更新 NOW.md |
| **下班** | 每天一次 | 今天的 NOW.md、plan 檔、git log | 每日摘要、CLAUDE.md |

交接技能刻意保持輕量，**不要再讀一次三天摘要**；早上摘要的有用部分已寫進 NOW.md 的今日目標。

### 可能的疑慮

1. **換 session 會不會浪費？** 每開一次要重付入場費（Day 16），但一天 3–5 個 workflow 就是 3–5 次，換來每個 session 都從低點累積。具體差多少需實測：建議試一週，記下撞上限次數，與現在比較。
2. **會不會失去連續性？** NOW.md 和 plan 檔就是為此存在。新 session 讀到的是整理過的結論，不是上午的失敗嘗試與大量工具輸出（Day 11：持久狀態 + 主動讀取）。
3. **brainstorming 的討論內容**：沒寫進 spec 或 plan 檔的，換 session 後就會不見。brainstorming 結束時要確認重要結論都已落檔。

---

## 6. 仍需注意的缺口

1. **打勾是軟規則**：AI 忙起來會漏打勾（Day 18）。在 CLAUDE.md 寫明觸發點，再用第 4 節的 Stop hook 兜底；下班時若 git diff 有改動但 plan 沒勾，就是漏了。
2. **打勾不等於驗證**：勾選只代表 AI 認為完成；旁邊的「驗證：指令 → 結果」才讓它可核對（Day 6）。
3. **摘要錯誤會滾動傳遞**：三天窗口內，前一天寫錯的前提會被下一天當成事實。上班時用 `git log` 對照是最便宜的第二來源。

---

## 一句話總結

**規則進專案 CLAUDE.md，過程寫在 plan 檔，結論寫進每日摘要。寫入時機是每個 task 打勾、每個 plan 寫摘要，下班時從檔案和 git 彙整，不從對話回想。「隨做隨寫」靠事件觸發而非自覺：CLAUDE.md 列觸發點，Stop hook 抓漏寫。一個 workflow 一個 session，用 NOW.md 交接，不讓上午的過程陪跑到下班。使用 game-workflow 時，checkpoint 就是換 session 點；NOW 是單一入口，狀態由腳本在取回時從 workflow-state 與 ledger 組裝，手寫區只記決策、踩坑與 workflow 外的工作。執行方式由 superpowers 推薦、由你決定，並記在交接文件裡；派 subagent 一定要指定模型。主線 context 靠兩件事控制：checkpoint 核准先落檔再 `/clear`，subagent 只回兩行判定、細節寫檔。喚醒次數靠 writing-plans 階段的依賴分層與同類合併來減少。觸發點要具體（例如改 3 個以上檔案、下一個單一動作），執行要靠機制（hook 與腳本）。commit 由人決定：hook 擋下 AI 的 commit，審查改用工作區快照比對。快取 5 分鐘就過期，在 checkpoint 換 session 幾乎不多花錢，常常更省。**
