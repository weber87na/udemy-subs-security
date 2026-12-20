# Udemy 繁中字幕：資安／逆向工程

本repo保存課程的繁中／英文固定雙語字幕資料，外掛：[udemy-translater2](https://github.com/weber87na/udemy-translater2)。

在外掛「字幕管理」加入 `weber87na/udemy-subs-security`，選課下載；或下載下列單門課字幕包ZIP後匯入。VTT另在對應Release提供，不需要下載整個repo。

| 課程 | 影片 | 字幕句組 | 安裝 |
|---|---:|---:|---|
| [AI Reverse Engineering with OpenClaw, Codex, Claude and MCP](courses/7127083/) | 36 | 1956 | [字幕包](https://github.com/weber87na/udemy-subs-security/releases/download/course-7127083-v1.0.0/course-7127083-zh-Hant-v1.0.0.zip) |
| [Fundamentals of Building a Remote Access Tool (RAT1) in C#](courses/4373732/) | 34 | 2615 | [字幕包](https://github.com/weber87na/udemy-subs-security/releases/download/course-4373732-v1.0.0/course-4373732-zh-Hant-v1.0.0.zip) |
| [Remote Access Tool 2 (RAT2) : Desktop Capture and Keyloggers](courses/4403229/) | 47 | 3615 | [字幕包](https://github.com/weber87na/udemy-subs-security/releases/download/course-4403229-v1.0.0/course-4403229-zh-Hant-v1.0.0.zip) |
| [ZAP For Pentesting And Bug Bounties From Scratch FREE](courses/4667504/) | 20 | 1056 | [字幕包](https://github.com/weber87na/udemy-subs-security/releases/download/course-4667504-v1.0.0/course-4667504-zh-Hant-v1.0.0.zip) |
| [Red Teaming AI Apps with Promptfoo: RAG, Chatbots & Agents](courses/7361327/) | 63 | 3737 | [字幕包](https://github.com/weber87na/udemy-subs-security/releases/download/course-7361327-v1.0.0/course-7361327-zh-Hant-v1.0.0.zip) |

來源JSON位於courses/<courseId>/lectures，course.json記錄各檔SHA256與全課完整性。ZIP是Releases資產，不納入Git。

## 驗證與更新

需要Node.js 18以上，沒有額外相依套件。驗證：`node tools/verify.mjs`。翻譯保留原課程敘述與版本；若有校譯註記，位於該課review檔。

1. 修改對應courses/<courseId>/lectures中的JSON，保留課程與講座ID、sourceHash與時間軸；目錄變動時同步調整course.json的lectures。
2. 提升courses/<courseId>/course.json的version（例如1.0.0改為1.0.1）。已發佈版本不可替換內容。
3. 執行 `node tools/package-course.mjs --course <courseId> --out artifacts`。工具會重算各檔hash與全課數量、更新course.json、catalog.json與本目錄，並產生單課runtime/VTT兩個ZIP及release JSON。
4. 再執行 `node tools/verify.mjs`，提交來源JSON與更新後的目錄。將artifacts中的兩個ZIP附加到release JSON指定tag的GitHub Release；ZIP不要提交Git。
