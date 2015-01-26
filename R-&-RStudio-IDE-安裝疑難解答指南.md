

一、安裝
Q：RStudio安裝後，啟動時顯示有錯誤？
請依照不同作業系統下載，先安裝R、再安裝RStudio
Win 7 若是使用中文名稱作為主要使用者帳號，RStudio可能會無法正常運作，建議另設一英文帳號安裝。

Q：如何安裝套件？
有兩種作法：
1. install.package(“套件名稱”)  
2.使用UI: Tools -> Install Packages….

Q：如何確定套件有安裝成功？
用library(“套件名稱”) 可以成功load進來使用函數
以installed.package(“套件名稱”) 查詢
RStudio右下角Packages頁面中有列出套件名稱

Q：為什麼套件安裝失敗？
請先確認網路連線狀況
請上CRAN確認目前R和RStudio安裝版本是否適用此套件

Q：如何使用套件？
library(“套件名稱”)
*部分套件在load時會顯示一些以紅字表示的提示訊息，有時是該套件中的函數覆蓋R的基本函數（如dplyr中也有filter），有時是其他訊息（如開發社群mailing list），但這些都不一定是error，請放心使用。

二、資料讀取
Q：為什麼資料讀不進來？
請確認資料檔案的路徑是否正確，可使用getwd()取得目前位置。
請確認檔案格式。Mac系統預設格式是utf-8，Win系統則是big-5（正體中文）。必要時進行轉碼後再讀檔。確認工具很多，用LibreOffice比較簡便。開啟檔案後，請在Save As..中點選下方Edit Filter Setting，之後會出現選擇編碼的對話方塊，再選擇適當編碼即可。

Q：資料裡面有中文，但讀進來是亂碼？
Win版本RStudio的另一個issue，是讀取正常但左上角View中是亂碼。如果以head(), sample()等函數取出一部分data frame，在console頁面可看見正常編碼中文，那資料便可以使用。

Q：讀進來的data frame欄位名稱是中文，無法使用？
RStudio雖採自然語言處理，但有時並不完全支援中文，請以names(data.frame名稱) <- c(“新欄位名稱1”,”新欄位名稱2”,.....) 將欄位名稱重新編寫成英文。不過資料欄位內含中文是OK的。

三、繪圖
Q：座標軸標籤出現方塊，無法正常顯示中文？
Mac的預設字型serif沒有中文，請在呼叫繪圖函數前先以par(familiy=”STHeiti”)重新設定字型。另外要注意的是，Rmarkdown使用Post Script字形，有時即使以par重新設定還是無法正常顯示。
