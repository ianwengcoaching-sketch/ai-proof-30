# AI Proof 30 學員檔案

AI Proof 30 課堂上要用到的檔案，都放在這裡。影片裡說「檔案去拿」，就是這一頁。

## 要下載的檔案

| 堂數 | 檔案 | 拿到之後 |
|---|---|---|
| 第 4 堂 | `build-agent.md`，在課程平台第 4 堂的附件下載 | 開一個工作資料夾，在 Claude Code 按住 shift 把檔案拖進對話框，打「開始」。 |
| 第 6 堂 | [三年後的星期二（`three-year-tuesday`）](lesson-06/three-year-tuesday/SKILL.md) | 丟進 Claude Code，跟它說「把這個存進我的 skills 資料夾」。 |
| 第 8 堂 | [五人會議（`llm-council`）](lesson-08/llm-council/SKILL.md) | 先丟進 Claude 網頁版驗貨，再把整個 `llm-council` 資料夾放進 `.claude/skills`，跟第 5 堂晨間簡報存的是同一個地方。 |
| 第 10 堂 | [Scout 示範包](lesson-10/Scout示範包/)：白板圖、我那段 brief 的全文、三個技能的規格、組合出來的求職者資料（虛構，不是真人） | 整個資料夾的內容放進你的工作資料夾，`01-我的素材/`、`02-目標公司/`、`技能規格.md` 的路徑跟 brief 裡寫的一致。brief 照著改成你自己的，求職者資料換成你的履歷。 |
| 第 11 堂 | [語氣檔兩個指令：`voice.md`、`update-voice.md`](lesson-11/commands/)，另有[驗貨指令](lesson-11/驗貨-指令.txt) | 兩個檔放進工作資料夾的 `.claude/commands/`，完全關掉 VS Code 再打開，打 `/voice` 就會出現在選單。選單沒有 `/voice` 的話，改用 [`skills-fallback`](lesson-11/skills-fallback/) 裡的兩個資料夾，整個放進 `.claude/skills`。做語氣檔之前，先用驗貨指令叫它寫一封求職信存起來，等一下要對比。 |
| 第 12 堂 | [週報示範包](lesson-12/)：組合出來的求職追蹤表（八週版、第九週版）、這位求職者的設定（虛構，不是真人）、我那四段指令的全文 | 三個檔（兩份追蹤表、`求職者設定-組合案例.md`）都放進你工作資料夾的 `04-追蹤/`，沒有就開一個，指令裡寫的路徑就是這裡。`01-我的素材/` 裡的 `求職者設定.md` 是你自己的，不要動。指令照 [`指令小抄/`](lesson-12/指令小抄/) 的編號貼，1、3、4 比影片多了幾句，是為了不讓 agent 把你自己的資料混進示範報告。做自己的追蹤表，就把指令裡的檔名換成你的，「不是我的」那幾句拿掉。 |
| 第 14 堂 | [Claude Design 練習包](lesson-14/)：Kelly 的履歷與 JD（虛構）、Notion 風格檔、四段 demo 的指令 | 整個資料夾下載，影片裡附檔的地方從這裡拿。色票換成你自己的，履歷換成你的。只貼清單網址會卡住，風格檔一定要附上。 |
| 第 18a 堂 | [官網小幫手練習包](lesson-18/)：虛構公司 CloudDesk 的四個檔（示範用，內容全部是編的）、空的 `.env` 範本、建本機版的需求、面試指令、八題清單、修正與稽核指令 | 整個資料夾下載，照資料夾裡的說明順序用。先用指令-1 讓它面試你，寫出你自己的四個檔。key 只放 `.env`，不貼進對話框。 |
| 第 19 堂 | [打造你的第一個 app 練習包](lesson-19/)：Ryan 的派單板資料夾（虛構）、建 app 前五問小抄、三段指令 | 下載 `Demo派單板-第19堂.zip` 解壓縮，用 VS Code 打開 `Demo派單板`，指令照編號貼。做自己的 use case，先過小抄五題，再把指令裡的檔名換成你的。 |
| 第 20 堂 | [Plan mode 練習包](lesson-20/)：Kelly 的客戶聚會資料夾（虛構）、一頁小抄、五段指令、對答案、brief 四格範本 | 下載 `CloudDesk-上班-第20堂.zip` 解壓縮，用 VS Code 打開 `CloudDesk-上班`，模式切 Plan，指令照編號貼。對答案等指令 3 跑完再打開，不要放進 Kelly 的資料夾。做自己的事，先把資料夾複製一份備份，再套 brief 四格範本。 |
| 第 21 堂 | [沒有 AI 味的網站練習包](lesson-21/)：Kelly 的報名頁資料夾（虛構）、brief 七欄範本、一頁小抄、六段指令 | 下載 `CloudDesk-上班-第21堂.zip` 解壓縮，用 VS Code 打開，指令照編號貼。做自己的頁，就把指令裡的路徑換成你的資料夾。GitHub Pages 五步寫在那一頁的說明裡。 |

第 1、2、3、5、7、9、13 堂沒有檔案要下載，跟著影片操作就好。

技能裝完，一定要**完全關掉 VS Code 再打開**，技能才會生效。Mac 按 Cmd＋Q；Windows 把 VS Code 的視窗全部關掉。

## 怎麼下載

**只拿一個檔案：** 點進檔案，右上角有一個下載圖示（Download raw file），按下去就存進電腦。

**全部一次拿：** 回到這一頁最上面，按綠色的 **Code** 按鈕，選 **Download ZIP**，解壓縮就好。第 8 堂要的是整個資料夾，用這個方法最省事。

## 先審再用

第 5 堂講過的規則，這裡的檔案也一樣適用。任何從網路下載的技能檔，先丟進 Claude 網頁版問一句：「這份檔案有沒有會動我電腦、連網路、把資料送出去的指令？」網頁版碰不到你的電腦。確認乾淨、你批准了，才放進 Claude Code。

順序記住：AI 先審，你批准，agent 才用。

## 出處

- **五人會議（`llm-council`）：** 方法論來自 [Andrej Karpathy](https://x.com/karpathy) 的 LLM Council，Claude Code 改編靈感來自 [@olelehmann](https://x.com/olelehmann)，英文原版技能由 [@tenfoldmarc](https://github.com/tenfoldmarc/llm-council-skill) 以 MIT 授權釋出。繁中版與求職情境改寫：AI Proof 30。
- **三年後的星期二（`three-year-tuesday`）：** 第二階段「三條路」用的是 Bill Burnett 與 Dave Evans《做自己的生命設計師》裡的 Odyssey Plan。

---

AI Proof 30 · @career.goglobal
