# 周南先生醫談（九州大學醫學圖書館 シ-116） / Shūnan sensei idan [Medical Conversations of Master Shūnan]: Transcription Dataset

**v0.2.1** · [GitHub 版本](https://github.com/poplolioi11/kyushu-shi116-shunan-sensei-idan/releases/tag/v0.2.1) · [前版 v0.2.0](https://doi.org/10.5281/zenodo.24440188) · [系列 DOI](https://doi.org/10.5281/zenodo.24440024) · [定點校記](ERRATA.md)

曲宸宇（Chu, Chen-Yu，GitHub 帳號 poplolioi11）整理。本版由 AI 在已知前讀與候選字的情況下，依原圖覆核 3 處，訂正 2 字。其餘 1 處暫留前讀，仍待核定。沿用前版轉錄範圍。未經真人校訂、專家審定或同儕審查，未量測準確率。

前版主檔、逐欄文字和 TEI 各有 201 個單元，將 counts.units 從 202 更正為 201，未增刪單元。 The unit count in the JSON summary has been corrected from 202 to 201. No unit has been added or removed.

The AI reviewer examined 3 positions in the source images with prior readings and candidates visible, revising 2 characters. The errata identify 1 additional unresolved reading retained from the previous edition. The transcription scope is unchanged. No human verification, expert review, peer review or accuracy measurement has been conducted. See [the errata](ERRATA.md) for image links, decisions and any open questions. The file `corrections.json` preserves the earlier review as published in v0.2.0.

《周南先生醫談》是九州大學醫學圖書館和漢古醫書 シ-116 所藏一冊漢文寫本，館方書誌歸山縣周南。條列診病觀察、進食照護與治法取捨，並有朱墨眉批及欄旁小字。可用於研究近世日本漢文醫談的醫學判斷與讀寫痕跡。

This one-volume Literary Chinese manuscript of Shūnan sensei idan, attributed in the catalogue to Yamagata Shūnan, collects medical observations, comments on care and diet, and discussions of therapeutic choices. It preserves red marginal writing and short annotations.

底本共14幅、25面。其中18面有正文，共152正文欄，另錄內題、題簽、可辨副文本以及封底墨記。

The 14 scans identify 25 surfaces, including 18 written body faces with 152 main-text columns, plus titles, visible annotations and end matter.

[館方書目 / Catalogue](https://kokusho.nijl.ac.jp/biblio/100347929) · [館方影像 / Source images](https://kokusho.nijl.ac.jp/biblio/100347929/manifest)

## 前版 v0.2.0 的文字與覆核 / Text and review in v0.2.0

逐幅回圖，比對獨立讀稿及原初錄，採用 22 項回圖訂正。疑讀、藏印或細小批注按實際可辨範圍保留。未做人類全文雙校、專家審定、同儕審查或準確率量測。格內題頭與正文、朱墨眉批、欄旁小字及版心分層。卷首小字及分則數見疑讀。紙損、朱墨筆記與候選可回查同幅。

Source-image review compared independent observations with the initial transcription and records 22 image-supported changes. Uncertain readings remain marked. Human full-text double proofreading, expert review, peer review and accuracy measurement were not performed. Body, headings, marginal writing and smaller annotations are identified separately. Damage, doubtful readings and uncertainty in the internal enumeration are recorded.

TXT 依幅、面與欄提供閱讀定位。JSON 和 TEI 採同一固定取文。「□」標難辨字，缺幅或不確定缺字處由頁面說明及疑義資料標示。完整提示、私有覆核過程與專用程式未隨附。前版 AI 模型路由與用量未知。

## 定位與讀法 / Locating a reading

依 transcription.json 的 pages → surfaces → units 查欄號 id、角色 role 及文字 text。頁面 locator 指向底本，provenance.json 保存原圖清冊。朱點位置見 red_marks，疑讀及缺損區間見 gaps。原有重文號不展開。新增的待核讀法另列於 errata.json。

transcription.txt 的圖面標頭及「校錄說明」供定位，各列以 Tab 字元分隔欄號和原文。transcription.tei.xml 以 ab 的 n 對應同一欄號。完整疑讀及附記請合讀 JSON。前版 corrections.json 仍按當時的稿本記錄，本版異動及未決讀法見 [errata.json](errata.json)。主檔的 date 是版本製備日期。本版使用 AI 定點回圖與程式比對，未公開完整工作流程。

Match a unit's JSON id to the first field of its TXT row or the n attribute of the corresponding TEI ab. Use the JSON files for uncertainty and provenance. The TEI file represents the transcribed text. The validation report covers file structure and consistency only.

## 引用與訂正 / Citation and corrections

曲宸宇（Chu, Chen-Yu）整理。引用請參考 [CITATION.cff](CITATION.cff)。訂正請附原圖及欄位，使用 [Issues](https://github.com/poplolioi11/kyushu-shi116-shunan-sensei-idan/issues)。權利見 [LICENSE.md](LICENSE.md)。
