# ShowMonthSchedule
[ShowMonthSchedule](https://github.com/Rutile3/RedirectPage/tree/master/Scrapbox/RutileDiary/ShowMonthSchedule)は[Scrapbox](https://scrapbox.io/product)の月予定表を表示するようリダイレクトするページです。  


## URLパラメータ
```
 ~前略~ ?project_url=RutileDiary&yymm=1901
```
### project_url
月予定表を表示するプロジェクト。  
上記の例では「RutileDiary」というプロジェクトに月予定表を表示しています。  
未指定の場合は「RutileTest」というプロジェクトに月予定表を表示します。 
### yymm
作成する月予定表の年月。「yymm」形式で指定します。  
上記の例では2019年1月の月予定表を表示しています。  
未指定の場合は現在の年月の月予定表を表示します。

## 使用例
### ブックマークレットから今月の月予定表を表示
次のリンクは今月の月予定表を表示します。  
リンクをブラウザのブックマークツールバーにドラッグアンドドロップすることにより、ブックマークレットとして使用できます。  
[月予定表を表示](https://rutile3.github.io/RedirectPage/Scrapbox/RutileDiary/ShowMonthSchedule/ShowMonthSchedule.html?project_url=RutileDiary)
#### 実行結果
![ブックマークレットから今月の月予定表を表示](#)
### Scrapboxのドキュメントアイコンに「今月の月予定表を表示」を追加
次のコードはScrapboxのPageMenu(ドキュメントアイコン)に「今月の月予定表を表示」を追加し、今月の月予定表を表示します。
```
// PageMenu(ドキュメントアイコン)に「今月の月予定表を表示」を追加
scrapbox.PageMenu.addItem({
  title: () => "今月の月予定表を表示",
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
![Scrapboxのドキュメントアイコンにから今月の月予定表を表示](#)
