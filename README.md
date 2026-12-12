# GEO · 生成式引擎優化寫作助手

這份寫作技能整理如何讓 AI 搜尋服務辨識文章主題、擷取摘要並追溯引用來源。完整流程見 [SKILL.md](SKILL.md)。

## 依編輯任務選讀

- **檢查既有文章**　先讀 [九項優化策略](references/nine-strategies.md)，再用 [內容結構](references/content-structure.md) 檢查摘要和段落。
- **補足證據**　對照 [E-E-A-T 信號](references/eeat-signals.md)，確認作者經驗、資料來源及更新紀錄是否容易查找。
- **觀察成效**　參考 [平台特性](references/platform-personas.md) 與 [衡量框架](references/measurement-framework.md)，記錄不同問題與平台的引用結果。

平台行為可能隨時間變動。比較修改前後的結果時，請保留查詢日期與原始問題。

## 本分支試算｜被提到幾次，有幾次附上連結？

依[衡量框架](references/measurement-framework.md)把每則回答記成兩欄，「提到品牌」及「附上本站來源連結」。每欄只記是或否，同一則回答出現三個本站連結也只算一次。

假設同一平台的 20 則回答中，8 則提到品牌，其中 5 則附上本站連結，其餘 12 則兩者皆無。

| 想知道的事 | 分子與分母 | 結果 |
| --- | --- | --- |
| 全部回答中有多少提及品牌？ | 8 ÷ 20 | 40% |
| 全部回答中有多少附上本站連結？ | 5 ÷ 20 | 25% |
| 已提及品牌的回答有多少附上連結？ | 5 ÷ 8 | 62.5% |

這些數字是算例。下次比較時沿用相同題組與計數方式，並保留原始回答以供複查。[Google 搜尋官方說明](https://developers.google.com/search/docs/appearance/ai-features)指出，出現在 Google 的 AI 搜尋功能不需要額外建立特殊標記或 AI 文字檔。

本倉庫是 [soking1010/geo-optimization](https://github.com/soking1010/geo-optimization) 的 fork。
