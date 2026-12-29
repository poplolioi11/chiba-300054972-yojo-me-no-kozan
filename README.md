# 《養生女の子算》（館目《養生めの子ざん》，辻慶儀，天保四年，千葉大學附屬圖書館亥鼻分館，國書 300054972） / Yōjō me no kozan — Health and Everyday Arithmetic in Edo Japan (1833, Chiba 74202)

《養生女の子算》是辻慶儀署名的江戶時代養生讀物，卷末紀年天保四年（1833）。序從《孝經》談起，正文引《中庸》，又用日常飲食、年歲和銀錢的算例說明養生觀念。千葉大學藏本 74202 的題簽、序題、卷首和館目保留不同寫法，可供研究日本醫學史、日用算術和假名閱讀。

一冊 23 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Yōjō me no kozan, signed 辻慶儀 and dated 1833, links health and longevity to the arithmetic of daily life in Edo Japan. Passages from the Classic of Filial Piety and the Doctrine of the Mean appear alongside examples involving food, age and money. Chiba University Library copy 74202 preserves several spellings of the title, making it useful for studying the reading of medical texts in Japanese.

All 23 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054972-yojo-me-no-kozan/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054972) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054972/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054972-yojo-me-no-kozan)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

第 002 幅題簽的「養生女の子算」和第 004 幅左首的「養生めの子ざん」在同一冊裡並存。第 003 幅序題在「女」旁標「め」，在「算」旁標「ざん」。題簽下方另有「全」。[題名對照](titles.tsv) 區分館方攝影資料卡、題簽、序題、卷首和正文用例。表中是查圖用的題名，逐字轉錄及旁訓請看各版欄文。

本件共 23 幅，逐欄本保留 354 欄。第 019 幅兩張紙籤遮住部分文字，第 020 幅移去紙籤。第 021、022 幅是同一末葉，後一幅可見左下折角墨筆。連讀本取 020、022，合計 330 欄。紙籤、印記和折角見[分幅附記](annotations.tsv)及[版面索引](marks.tsv)。〔 〕內含旁訓及小字，〖 〗表示暫讀，□ 也可能代表一整段遮字。草字及訓讀仍有未決處。

[附錄年表](accounts.tsv) 按原次序列出第二至第五十年的利息欄及合計欄，跨幅處各有圖像連結。年序是編輯索引。數目以各版原欄為準。覆核時暫按每年添二貫、以前一年合計加本年利息檢查，將匁後的分、ト視作十分位。第 23、24、25、27、31、41、50 年未能相合。第 41 年（016L10）百下似「拾七」，由前後合計反推為「七拾一」。差異可能來自讀字、單位或原刻，不能據此判定原書有誤。請先核圖再引用。

題簽と序題は「養生女の子算」、巻頭は「養生めの子ざん」です。紙片と折り返しのある重複画像を保存し、通読用には同じ本文を一度だけ収めました。

The cover and preface use 女 and 算. The opening uses め and ざん. The title index records these forms separately. The 354 columns include two repeated openings. The reading text uses the unobstructed view at 020 and the final view at 022. The accounts index pairs interest and total columns for years 2 through 50. A provisional check using the previous balance, two additional kan and the stated interest left discrepancies in years 23, 24, 25, 27, 31, 41 and 50. It treats 分 and the ト mark as tenths of a monme. No figure was replaced to balance an account. Verify the images before quantitative use.

To locate a column, join the two region tables on frame, side and observed_index. Marginal regions do not add to the column count. The PDF links each page to the source image and the continuous text places one column on each line.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 809 段欄內成對的〔 〕，包括小標題、夾注及小字。小字與旁注保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Glosses and side notes retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 340 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 279 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054972-yojo-me-no-kozan/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐幅記錄左右面、直欄、旁訓和分段。題簽、序題、卷首與館目分列。重拍保留各幅記錄，連讀版依實際覆蓋範圍取一次。小註及紙片另核，不以計算結果取代原刻數字。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The images are indexed by opening, side and column. The cover slip, preface, opening title and catalogue form are recorded separately. Repeated views are preserved in the image sequence and counted once for reading. Small glosses and slips were examined separately. Printed numbers are not silently corrected by arithmetic.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10582，函號 74202。「全」在題簽下方。天保四年為卷末所記，未另推定刊年。草體連筆和細小旁訓有疑讀，引用時請對照原圖。僅供歷史研究，未重製館藏影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10582, shelf number 74202. The date is taken from the closing inscription. The character 全 appears below the title on the cover slip. Cursive forms and fine glosses remain uncertain in places. Check quotations against the images. Historical text only. Scans are not redistributed.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《養生女の子算》（館目《養生めの子ざん》，辻慶儀，天保四年，千葉大學附屬圖書館亥鼻分館，國書 300054972） / Yōjō me no kozan — Health and Everyday Arithmetic in Edo Japan (1833, Chiba 74202)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054972-yojo-me-no-kozan/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054972-yojo-me-no-kozan/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
