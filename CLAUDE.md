# 給 Claude Code 的協作規則

## ⚠️ 最高原則：先確認，再更改

**在 Ivy 確認所有要更改的內容之前，切勿自行變更任何內容。**

- 任何新增、修改、刪除、搬移、改名（筆記、圖片、`.obsidian/` 設定、CSS snippet、Notion 頁面皆同）之前，先列出「要改哪些檔案、改成什麼」給 Ivy 看，等她明確同意後才動手。
- 「看一下」「讀一下」「幫我想想」只代表讀取與提出建議，不代表可以修改。
- 同意只適用於當次列出的內容；範圍外的改動、順手修正、格式統一，都要另外再問。
- 不確定是否算「更改」時，當作更改，先問。

## 檔案位置

- 這個資料夾是 Obsidian vault，只放筆記（.md）與筆記用到的圖片、HTML。
- 非筆記資料（Tintinalli 課本 PDF、`drive_ids.json`、Anki 檔案）放在 vault 外：`/Users/ivychen/AI/急診醫學資料/`
  - `Tintinalli/`：整本課本 PDF、`emergency of oncology.pdf`、`drive_ids.json`
  - `Anki/`：`06_神經.apkg`、`build_anki.py`、`神經.tsv`

## 疾病類筆記整理規則

新增或整理疾病、疾病症候群筆記時，先讀取 `Templates/疾病.md`，以該模板為章節順序與命名依據。純主訴、操作、藥物、檢查、概念與臨床問題卡片沿用各自的格式。

- 新建前先用中英文名、縮寫與別名搜尋，優先整合到既有主筆記。新筆記以疾病名稱取代 `{{title}}`，設定 `type: disease`、`status: draft`，依內容填寫 `aliases`、`system`、`topics`。沿用現有分類值，例如呼吸系統使用 `respiratory`。更新舊筆記時保留原有屬性與審閱狀態。
- 只留下有實質內容的章節。移除模板提示與未使用的空標題，不產生空白「待補」段落。保留原有的具體待辦、疑義和待查證提醒。
- 保留原文、個人口訣、圖片、圖說、來源與連結。搬動段落或改標題時，檢查相對路徑、章節連結和嵌入引用。來源有歧異時分別標記，未核實的說法勿改寫為確定的臨床建議。

### 章節順序與用途

1. `## ⚡ Quick Reference` 放值班速查重點或段落捷徑，避免重複整段正文。
2. `## Key Points` 放疾病概念、定義、病理機轉、病因與危險因子。
3. `## Diagnosis` 獨立成二級標題。只要有診斷內容，就從 Key Points、Management 或其他段落分出。原本整段都是診斷資料時，可直接更名。依內容選用以下三級標題，保留有辨識度的原始小標及來源。
   - `### Clinical Presentation` 放主訴、病史與症狀。
   - `### Physical Examination` 放理學檢查與徵象。
   - `### Investigations` 放檢驗、影像、檢查選擇及判讀。
   - `### Diagnostic Criteria` 放診斷標準、診斷流程與判定依據。
   - `### Differential Diagnosis` 放鑑別診斷與區分線索。
4. `## Management` 放急性處置、治療流程、監測及再評估。
5. `## Medications` 放用藥細節，與處置流程互相連結，避免重複維護。
6. `## Disposition` 放住院、加護、觀察、出院及追蹤條件。
7. `## Clinical Pearls` 放臨床經驗、陷阱與提醒。
8. 若有 Related Notes，將關聯筆記區塊放在 References 之前。
9. `## References` 是最後一節。依需要使用 `### Textbooks`、`### Guidelines & Papers`、`### Courses & Workshops`、`### Personal Notes & Sources`。

## 來源位置（適用於各類筆記）

- 新增或整理筆記時，把整篇共用的「來源」、Source、Sources 與教材連結集中在筆記最下方的 `## References`。如已有此節，合併至同一處，避免頁首重複。沒有來源時不建立空章節。
- 保留 Tintinalli 章節、指引與論文連結、課程名稱與日期，以及 Notion、Heptabase、POMD 等原始筆記出處。若來源行混有臨床內容或導覽，僅移動來源部分。
- 圖片出處留在圖旁，特定數據或敘述的引用、來源差異與待查證警示留在相關段落。保留 YAML 中的 source 等結構化屬性。

## 操作類筆記

- 整理操作筆記前先讀取 `Templates/操作.md`。使用 `type: procedure`，本章的 `system` 以 `procedures` 為首，保留跨科分類、原有審閱狀態和別名。用 `topics` 連到相關主題。
- 速查提供段落捷徑。依原文選用適應症、禁忌症、準備、解剖定位、操作、位置確認、併發症及臨床技巧，移除空標題。不得自行補寫步驟或刪除個人技巧。保留圖片、來源與疑義，未核對的數字就近註明。
- Questions I've Had 有對應問題時預設展開，接著放 Related Notes，最後放 References。拆卡時同步檢查原入口、相對路徑與問題卡的 topics。
