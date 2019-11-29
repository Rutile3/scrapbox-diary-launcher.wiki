# ShowToday
[ShowToday](https://github.com/Rutile3/RedirectPage/tree/master/Scrapbox/RutileDiary/ShowToday)は[Scrapbox](https://scrapbox.io/product)の日記を表示するようリダイレクトするページです。  


## URLパラメータ
```
 ~前略~ ?project_url=RutileDiary&yymmdd=190125
```
### project_url
日記を表示するプロジェクト。  
上記の例では「RutileDiary」というプロジェクトの日記を表示しています。  
未指定の場合は「RutileTest」というプロジェクトの日記を表示します。 
### yymmdd
表示する日記の年月日。「yymmdd」形式で指定します。  
上記の例では2019年1月25日の日記を表示しています。  
未指定の場合は今日の日記を表示します。

## 使用例
### ブックマークレットから今日の日記を表示
次のリンクは今日の日記を表示します。  
リンクをブラウザのブックマークツールバーにドラッグアンドドロップすることにより、ブックマークレットとして使用できます。  
[今日の日記](https://rutile3.github.io/RedirectPage/Scrapbox/RutileDiary/ShowToday/ShowToday.html?project_url=RutileDiary)
#### 実行結果
![ブックマークレットから今日の日記を表示](#)
### Scrapboxのドキュメントアイコンに「今日の日記を表示」を追加
次のコードはScrapboxのPageMenu(ドキュメントアイコン)に「今日の日記を表示」を追加し、今日の日記を表示します。
```
// PageMenu(ドキュメントアイコン)に「今日の日記を表示」を追加
scrapbox.PageMenu.addItem({
  title: () => "今日の日記を表示",
  onClick: () => (function () {
    const today = new Date();
    const yy = (""  + (today.getFullYear() )).slice(-2);
    const mm = ("0" + (today.getMonth() + 1)).slice(-2);
    const url = "https://rutile3.github.io/RedirectPage/Scrapbox/RutileDiary/ShowMonthSchedule/ShowMonthSchedule.html";
    const parameter = "?yymm=" + yy + mm + "&project_url=RutileDiary";
    location.href = url + parameter;
  })()
})
```
#### 実行結果
![Scrapboxのドキュメントアイコンに「今日の日記を表示」を追加](#)
