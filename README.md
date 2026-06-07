# Sudoku C++ 專案 — 知識庫資料夾

這個資料夾是為了在 **Claude Project** 中保存與延續一段「概念辅导式」的學習協作而建立的。
它的目的不是存逐字對話,而是把**已敲定的設計決策**與**Claude 該扮演的角色**沉澱下來,
讓未來在同一個 Project 裡開的每一段新對話,都能自動對齊既有進度、延續同樣的教練模式。

## 資料夾結構

```
sudoku-cpp-project/
├── README.md                   ← 本檔(說明用途與使用方式)
├── claude-role.md              ← Claude 的角色說明(教練契約)
├── project-instructions.md     ← 要貼進 Project / Cowork 的指令
└── progress/
    └── 01-design-decisions.md  ← 當前討論進度(設計決策摘要)
```

## 怎麼使用

1. **建立 Project**:到 claude.ai/projects → 「+ New Project」,命名(例如 `Sudoku C++`)。
2. **設定指令**:打開 `project-instructions.md`,把內容貼進 Project 的「Set project instructions」。
   這會讓這個 Project 裡的每一段對話都自動延續教練角色。
3. **上傳知識**:把 `claude-role.md` 和 `progress/01-design-decisions.md` 上傳到
   Project 右側的「project knowledge(專案知識庫)」。
   > 重要:把對話搬進 Project 不會讓新對話自動讀到內容;
   > 只有放進 **project knowledge** 的檔案才會被每段新對話自動參考。
4. **持續更新**:每次 session 結束時,請 Claude 把當次新敲定的決策補進
   `progress/` 底下(可新增 `02-...md`、`03-...md`),再重新上傳。
   讓它隨專案進展逐步累積成一個輕量知識庫。

## 維護原則

- `progress/` 只記**結論與理由**,不記辯論過程——未來接手的 Claude 需要的是決策,不是雜訊。
- 等你開始寫 C++,可把引擎程式碼、設計文件也升級成 project knowledge,讓後續對話讀得到實作現況。
- 知識庫有容量上限(約 200K tokens),保持精簡。
