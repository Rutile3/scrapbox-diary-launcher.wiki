# CreateMonthSchedule
[CreateMonthSchedule](https://github.com/Rutile3/RedirectPage/tree/master/Scrapbox/RutileDiary/CreateMonthSchedule)は[Scrapbox](https://scrapbox.io/product)に月予定表を作成するようリダイレクトするページです。

## URLパラメータ
`https://rutile3.github.io/ ~中略~ /CreateMonthSchedule.html?project_url=RutileDiary&yymm=1901`
### project_url
月予定表を作成するプロジェクト。  
上記の例では「RutileDiary」というプロジェクトに月予定表を作成しています。  
未指定の場合は「RutileTest」というプロジェクトに月予定表を作成します。  
### yymm
作成する月予定表の年月。「yymm」形式で指定します。  
上記の例では2019年1月の月予定表を作成しています。

## 例
### Scrapboxのドキュメントアイコンに「月予定表を作成」を追加
次のコードはScrapboxのPageMenu(ドキュメントアイコン)に「月予定表を作成」を追加し、入力ダイアログ（プロンプト）に入力された年月の月予定表を作成します。
```
// PageMenu(ドキュメントアイコン)に「月予定表を作成」を追加
scrapbox.PageMenu.addItem({
  title: () => "月予定を作成",
  onClick: () => (function () {
    const today = new Date();
    const today_yy = ("" + today.getFullYear()).slice(-2);
    const today_mm = ("0" + (today.getMonth() + 1)).slice(-2);
    const yymm = window.prompt("", today_yy + today_mm);
    if (yymm === null) return; // キャンセルボタン押下時

    const url = "https://rutile3.github.io/RedirectPage/Scrapbox/RutileDiary/CreateMonthSchedule/CreateMonthSchedule.html";
    const parameter = "?yymm=" + yymm + "&project_url=RutileDiary";
    location.href = url + parameter;
  })()
})
```