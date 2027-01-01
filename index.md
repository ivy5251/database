---
title: Ivy's EM Notes
---

個人急診醫學學習筆記，僅供學習參考。請依最新指引與臨床判斷使用。

## Quick Access

- [[ACLS]]
- [[插管與氣道]]
- [[Shock]]
- [[Vasopressors|升壓劑]]
- [[常用藥物]]
- [[抗生素]]
- [[輸液]]
- [[輸血]]
- [[ABG與酸鹼平衡|ABG]]
- [[EKG判讀|EKG]]
- [[POCUS]]
- [[NIHSS score|NIHSS]]

## Chief Complaints

- [[胸痛]]
- [[呼吸困難]]
- [[腹痛]]
- [[03_頭暈 Dizziness & Vertigo|頭暈]]
- [[意識改變_AMS|意識改變]]
- [[發燒Fever|發燒]]
- [[05_頭痛|頭痛]]
- [[Syncope|暈厥]]
- [[Wheezing與Stridor|喘鳴]]
- [[水腫與單腳腫|水腫]]
- [[腹瀉]]
- [[Hemoptysis 咳血|咳血]]

## Procedures

- [[插管與氣道|Airway]]
- [[HFNC]]
- [[Central Venous Catheter|CVC]]
- [[Chest Tube|胸管]]
- [[Lumbar Puncture|腰椎穿刺]]
- [[氣切管 Tracheostomy|氣切管]]

## Systems

- [[00-Resuscitation & Procedures|急救與處置]] *Resuscitation & Procedures*
- [[00-Cardiovascular Medicine|心血管]] *Cardiovascular*
- [[00-Respiratory Medicine|呼吸系統]] *Respiratory*
- [[00-Infectious Diseases|感染科]] *Infectious Diseases*
- [[00-GI & GU|腸胃泌尿]] *GI & GU*
- [[00-Neurology|神經科]] *Neurology*
- [[00-Nephrology & Electrolytes|腎臟與電解質]] *Nephrology & Electrolytes*
- [[00-Endocrinology & Metabolism|內分泌與代謝]] *Endocrinology & Metabolism*
- [[00-Hematology & Oncology|血液腫瘤]] *Hematology & Oncology*
- [[00-Pediatrics|小兒急診]] *Pediatrics*
- [[00-Trauma|外傷]] *Trauma*
- [[00-Obstetrics & Gynecology|婦產科]] *Obstetrics & Gynecology*

## Other Topics

- [[精神科急診]]
- [[皮疹與藥物過敏]]
- [[急診影像注意事項]]
- [[麻醉重點]]

## Recently Updated

```base
filters:
  and:
    - file.ext == "md"
    - file.name != "index"
    - note.type != "map"
    - note.type != "臨床問題"
    - '!file.inFolder("inbox")'
    - '!file.inFolder("Templates")'
properties:
  file.name:
    displayName: 筆記
  note.status:
    displayName: 整理狀態
  file.mtime:
    displayName: 更新日期
views:
  - type: table
    name: Recently Updated
    limit: 5
    order: [file.name, status, file.mtime]
    sort:
      - property: file.mtime
        direction: DESC
      - property: file.name
        direction: ASC
```

## Questions I've Had

```base
filters:
  and:
    - file.ext == "md"
    - note.type == "臨床問題"
    - note.date != null
    - '!file.inFolder("inbox")'
    - '!file.inFolder("Templates")'
properties:
  file.name:
    displayName: 臨床問題
  note.status:
    displayName: 查證狀態
  note.date:
    displayName: 記錄日期
views:
  - type: table
    name: Latest Questions
    limit: 5
    order: [file.name, status, date]
    sort:
      - property: date
        direction: DESC
      - property: file.name
        direction: ASC
```

## Resources

- [[Clinical Questions|臨床問題庫]]
- [[Tintinalli_索引|Tintinalli 索引]]
