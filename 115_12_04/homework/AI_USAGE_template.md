# 第 9 週 AI 使用紀錄

填一列課堂模擬審查。另有使用真實 AI 時另填一列，分開標示來源。先寫人工草案及判斷，再寫程式證據。

| 來源與目的 | 人工草案與 Prompt 摘要 | 回覆摘要與採納理由 | 人工驗證與最小修正 |
|---|---|---|---|
| 課堂模擬，核對共用報表的參數 | 我先提議 `SampleSource` 介面宣告無參數的 `int getSamples()` 方法，並讓 `Rover` 與 `SampleTray` 實作它。要求 `SampleReport.print` 能同時接收探測車與樣本盒，輸出格式為 `重型探測車 樣本數=6`、`樣本盒 樣本數=4`、`空樣本盒 樣本數=0` | 模擬檔案（`ai/SampleReport.java`）將參數型態寫死為 `Rover`，僅讀取方法名稱正確但型態限制過窄，未採納其參數型態，改以共同介面 `SampleSource` 作為參數 | 預測傳入 `heavy` 可過、傳入 `SampleTray` 會編譯失敗。實際編譯確實報出型態不相容錯誤；將正式檔案 `starter/SampleReport.java` 參數改為 `SampleSource` 並重測，成功印出 6、4、0 三行結果 |
| Gemini（真實 AI），協助排查多型與介面實作的編譯錯誤 | 我先完成 `StandardRover` 覆寫與 `SampleSource` 介面草案，但在同時調整 `Rover` 抽象類別與 `SampleReportDemo` 時出現 `cannot find symbol` 與 `print` 參數不相容錯誤。提供原始碼與編譯錯誤截圖，請 AI 協助定位尚未同步修改或未存檔的類別 | AI 指出 `Rover` 尚未加上 `implements SampleSource` 與 `abstract` 宣告，以及部分檔案修改後未存檔導致編譯器讀到舊版。理由符合 Java 介面與抽象類別規則，故採納修改建議 | 預測補上 `Rover` 的介面實作並全部存檔後即可通過編譯。實際修改 `Rover.java`、`SampleTray.java` 並執行 `Save All` 後，重新編譯零錯誤；執行 `SampleReportDemo`、`CompareMissions` 與 `HeavyRoverTry` 皆通過所有驗收案例 |