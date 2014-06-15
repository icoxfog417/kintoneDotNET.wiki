※サンプルはVB.NETで記載していますが、C#でも同様に使用可能です。C#版が参照したい場合はAPIドキュメントか[こちらのサイト](http://www.developerfusion.com/tools/convert/vb-to-csharp/)でコードをC#に変換してください。

### 0.kintoneへのアクセス設定を行う(app.Config/web.Config)
kintoneにアクセスするための設定を行っておきます。
```
<?xml version="1.0"?>
<configuration>
  <appSettings>
    <add key="ktDomain" value="xxx" />          <!-- xxx is domain that in https://xxx.cybozu.com -->
    <add key="ktAccessId" value="xxx" />        <!-- Basic Authentication id (if you use) -->
    <add key="ktAccessPassword" value="xxx" />  <!-- Basic Authentication password (if you use) -->
    <add key="ktLoginId" value="xxx" />         <!-- kintone id  -->
    <add key="ktLoginPassword" value="xxx" />   <!-- kintone password -->
    <add key="proxy" value="http://xxx:8080" /> <!-- proxy address (if you use) -->
    <add key="proxyUser" value="xxx" />         <!-- proxy authorization id (if you use) -->
    <add key="proxyPassword" value="xxx" />     <!-- proxy authorization password (if you use) -->

    <add key="bookAppId" value="1" /> <!-- application id (as you like) -->
  </appSettings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.0" />
  </startup>
</configuration>
```
### 1.モデルを作成する
kintone上のレコードを表現するモデルを作成します。  
このモデルは、`AbskintoneModel`を継承して作成し、更新を行いたいプロパティには`kintoneItem`属性を付与してください。

```vb
Imports kintoneDotNET.API
Imports kintoneDotNET.API.Types

Public Class BookModel
    Inherits AbskintoneModel

    '更新対象外にしたいものはisUploadをFalseにします。また、重複しないキーにisKey=Trueを設定することでSave処理を利用できます
    <kintoneItem(isUpload:=False, isKey:=True)> 
    Public Overrides Property record_id As String = ""

    <kintoneItem>
    Public Property title As String = ""

    'ラジオボタンなどのリスト項目は、初期値の設定が可能
    <kintoneItem(InitialValue:="Comics")> 
    Public Property bookKind As String = ""

    'kintone上で日付/時刻/日付時刻何れでもDateTime。ただ、時刻の場合FieldTypeにTIME、日付時刻はDATETIMEを設定
    <kintoneItem> 
    Public Property dateField As DateTime = Nothing

    <kintoneItem> '添付ファイルはkintoneFileのリストで宣言
    Public Property imageFile As New List(Of kintoneFile)

    Private _app As String = ""
    Public Overrides ReadOnly Property app As String
      Get
          If String.IsNullOrEmpty(_app) Then _app = ConfigurationManager.AppSettings("bookAppId")
          Return _app
      End Get
    End Property

End Class
```

### 2.レコードを検索する
LINQライクな構文で条件を設定できます  
```
Dim books As List(Of BookModel) = BookModel.Find(Of BookModel)(Function(x) x.title Like "harry potter")
Dim popular As List(Of BookModel) = BookModel.Find(Of BookModel)(Function(x) x.updated_time > DateTime.Now)
```

### 3.レコードを登録/更新する
登録、更新はそれぞれ`Create`、`Update`で可能です。Listで渡すことで一括更新も可能です。  
```
Dim book As New BookModel()
book.title = "harry potter 1"
book.Create()

book.bookKind = "Fantasy"
book.Update()
```

キーが一致するか判定し、`Create`もしくは`Update`を行いたい場合は`Save`を使用することができます。  
```
Dim bookList As List(Of BookModel) = ...
Dim created As List(Of BookModel) = BookModel.Save(bookList)
```
