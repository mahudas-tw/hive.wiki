# Git Flow
常態分支為 main 與 dev。  
視情況開設「版本分支」或「功能分支」，這兩種分支基本上都是從 dev 開出。

## 版本分支
為事先已經規劃好且確定的版本內容，此時可以直接開設版本分支，命名規則為`v/`加上版本號，例如：`v/1.0.0`。  
> 在版本分支上可以發布beta版本到開發機。

## 功能分支
非版本分支的功能開發(或修改)，可以用功能分支處理，命名規則為`feat/`加上trello或GitHub issue編號，例如：`feat/issue134`。  
因此，不管是要開發新功能、重構甚至是測試，可以的話先發issue(或trello)，並指定給自己(或某個開發者)。  
> 在功能分支上基本上只能發佈alpha版本到開發機

## 分支的commit與合併
每個開發者可以在共同分支上自行建立自己的分支，開發完成後需要發送PR，至少一人approve後進行合併。  
合併基本上都是 **squash merge** ，以減少節點數量。已經合併的分支在任務結束後進行刪除。  

當dev開發到一定程度需要推進版本時，再merge到main，在main的節點上加上版本標籤，然後進行release。  
![](https://gitbook.tw/images/tw/gitflow/why-need-git-flow/flow.png)


## commit message
為了避免編寫commit message過度花費時間，自行開發的分支裡的commit可以簡單描述就好，直到要PR進主分支時，就需要遵守編寫規範。  

### message範本
message的編寫範例請參考[這裡](https://wadehuanglearning.blogspot.com/2019/05/commit-commit-commit-why-what-commit.html)。
```
Header: <type>(<scope>): <subject>
Body: 說明(過長請換行)
Footer: issue編號，以及Break changes(非必要)
```
scope 代表 commit 影響的範圍，例如資料庫、控制層、模板層等等，視專案不同而不同，為可選欄位。

type的列表及說明如下：
type | 說明
--- | ---
feat | 新增/修改功能 (feature)。
fix | 修補 bug (bug fix)。
docs | 文件 (documentation)。
style | 格式 (不影響程式碼運行的變動 white-space, formatting, missing semi colons, etc)。
refactor | 重構 (既不是新增功能，也不是修補 bug 的程式碼變動)。
perf | 改善效能 (A code change that improves performance)。
test | 增加測試 (when adding missing tests)。
chore | 建構程序或輔助工具的變動 (maintain)。
revert | 撤銷回覆先前的 commit 例如：revert: type(scope): subject (回覆版本：xxxx)。 

例如：
```
fix: 意見反應，信件看不到圖片問題

客戶反應：意見反應的信件都看不到圖片。
原因：目前程式碼都會要求先登入後才可查看使用者上傳的檔案，造成在信件上會看不見圖片的問題。
調整項目：
File.php，經討論後，開放讓意見反應頁面上傳的檔案，不用登入就可以查看/下載。

issue #1229
```


