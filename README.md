[繁體中文](README.md)｜[简体中文](README.zh-CN.md)｜[English](README.en.md)｜[Deutsch (CH)](README.de.md)｜[Français (CH)](README.fr.md)｜[Italiano (CH)](README.it.md)｜[Rumantsch](README.rm.md)

# Dan Koe HUMAN 3.0 提示詞：中英文社群修訂版

把提示詞貼進 AI 對話，透過提問整理心智、身體、靈性與職業四個生活領域的經驗，再檢視 AI 提出的暫定觀察與下一步。

本專案以 Dan Koe 的 [HUMAN 3.0 Self-Discovery & Metatype Test](https://letters.thedankoe.com/p/prompt-human-30-self-discovery-and) 為來源，由社群整理與修訂，並非官方版本。

想直接進行自我反思，從下方社群修訂版開始；想閱讀或比對 Dan Koe 原作，請看[研究原作](#research)。

## 使用社群修訂版

選擇語言並開啟提示詞。不需要安裝程式、Python 或執行測試。

| 語言與提示詞 | 正文開始 | 最後一段的開頭（整段複製） |
|---|---|---|
| [繁體中文](PROMPT_TW.md) | `你是一位直接且尊重使用者的自我反思訪談引導者` | `"成為多維度強化的自己` |
| [简体中文](PROMPT_CN.md) | `你是一位直接且尊重使用者的自我反思访谈引导者` | `"成为多维度强化的自己` |
| [English](PROMPT.md) | `You are a direct, respectful self-reflection interview guide` | `"Become multidimensionally jacked` |
| [Deutsch (Schweizer Hochdeutsch)](PROMPT_DE.md) | `Du bist eine direkte, respektvolle Gesprächsleitung für ein Selbstreflexions-Interview` | `"Werde multidimensional stark` |
| [Français (Suisse)](PROMPT_FR.md) | `Vous êtes un guide d'entretien d'autoréflexion direct et respectueux` | `"Devenez multidimensionnellement accompli` |
| [Italiano (Svizzera)](PROMPT_IT.md) | `Sei una guida diretta e rispettosa per un'intervista di autoriflessione` | `"Diventa multidimensionalmente forte` |
| [Rumantsch](PROMPT_RM.md) | `Ti es ina guida directa e respectusa per in'intervista d'autoreflexiun` | `"Daventa ferm en tut las dimensiuns` |

1. 略過檔首的來源說明，從表列角色指令的首段開始，連續複製到最後引文的結尾，包含中間所有內容。
2. 選擇你信任、且已了解其隱私設定的 AI 服務，將正文貼入新對話並送出。
3. 等 AI 開始提問後，逐題回答，只分享自己願意提供的資訊。你可以跳過任何問題、暫停或停止訪談。
4. 訪談後先檢查短摘要，修正不準確處，再選擇完整報告、特定章節或停在摘要。確認並選定範圍後，AI 應直接產出。
5. 修訂版的行動建議預設為一個可逆的小實驗與回顧條件；額外任務或長期規劃只在你要求且有回答依據時展開。

檔案中的 `<!-- prompt-parity:… -->` 是維護註解，可隨正文一起複製，不必逐一刪除，也不用當成步驟執行。這不保證每個 AI 服務都會忽略這些標記。

想先看修訂版的輸出形式，可閱讀[合成報告](docs/RESULTS.md)或[簡易摘要](docs/RESULTS_EASY.md)。人物與回答皆為虛構，不能當成實際使用成效。

<a id="research"></a>
## 研究原作

| 想閱讀或比對的材料 | 入口 |
|---|---|
| Dan Koe 發布的原文 | [作者文章](https://letters.thedankoe.com/p/prompt-human-30-self-discovery-and) |
| 已核對來源的英文原文參考 | [ORIGINAL.md](reference/ORIGINAL.md) |
| 對應該英文參考的非官方忠實繁中譯本 | [TRANSLATION_TW.md](reference/TRANSLATION_TW.md) |

根目錄的三份提示詞為非官方社群修訂版；原文參考與忠實繁中譯本獨立放在 `reference/`，保留原作規則供比對。來源、核對日期、內容指紋與譯註見[來源說明](reference/README.md)；英文參考不是發布當日的 HTML 快照。

框架名稱沿用 Dan Koe 的 HUMAN 3.0，本專案以 Git 提交識別修訂，不另設官方框架版本號。簡體中文修訂版由繁中修訂版轉換並校對，並非原文譯本。

若要將參考檔貼入對話，只複製 `<!-- reference-body:start -->` 與 `<!-- reference-body:end -->` 之間的正文，不包含標記及正文外的說明。原作規則與修訂版不同，上方摘要確認等操作預期只適用於社群修訂版。

## 使用前請留意

這適合想整理自身經驗的成年人。它不是經驗驗證的心理測驗、研究量表或心理診斷；AI 給出的層級、類型、原因推測與建議可能錯誤或不完整。若作為教練、教育或助人對話的輔助，也不能把輸出當成對他人的診斷或專業判斷。

- 避免輸入姓名、地址、帳號等識別資訊，以及病歷、財務資料、法律文件或第三人的私密內容。資料如何儲存、使用或分享取決於 AI 服務及帳戶設定；本專案不會替該服務保證保密或刪除資料。
- 框架分級不能判定高風險行為是否適合個人，也不能證明其安全。不要據此決定使用迷幻藥、PEDs／合成代謝類固醇或刻意製造財務困境。健康與物質問題請諮詢合格醫療人員；重大財務、工作或法律決策請尋求具相關資格且獨立的專業意見。
- 對話讓你不舒服時可以停止；若有急迫的身心安全問題，請聯絡當地緊急服務或合格專業人員。

## 來源、修訂與維護

[變更日誌](CHANGELOG.md)記錄本專案已做的修改。[雙語規則對照](docs/PROMPT_RULES.md)可協助校閱修訂版；英文參考與繁中譯本的對應關係見[來源說明](reference/README.md)，[原文／修訂差異對照](docs/REVISION_COMPARISON.md)逐項記錄修改動機、取捨、對應段落及未證實的效果。維護者的文字與流程調整不代表心理評估更準確、科學驗證或原作者認可。

維護者可閱讀[維護指南](docs/MAINTENANCE.md)，查找人工校閱清單、可選的區段工具及獨立的個人 Git 同步工具；一般讀者不需執行。工具測試只保護工具行為，不代表模型一定遵守提示詞，也不證明評估有效；外部模型的對話行為驗收尚未執行。
