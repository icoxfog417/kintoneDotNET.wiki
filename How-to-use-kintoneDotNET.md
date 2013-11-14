※サンプルはVB.NETで記載していますが、C#でも同様に使用可能です。C#版が参照したい場合はAPIドキュメントか[こちらのサイト](http://www.developerfusion.com/tools/convert/vb-to-csharp/)でコードをC#に変換してください。

### 0.kintoneへのアクセス設定を行う(app.Config/web.Config)
kintoneにアクセスするための設定を行っておきます。
```
<?xml version="1.0"?>
<configuration>
  <appSettings>
    <add key="ktDomain" value="xxx" />          <!-- https://xxx.cybozu.com -->
    <add key="ktAccessId" value="xxx" />        <!-- Basic Authentication id (if you use) -->
    <add key="ktAccessPassword" value="xxx" />  <!-- Basic Authentication password (if you use) -->
    <add key="ktLoginId" value="xxx" />         <!-- kintone login  -->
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
このモデルは、`AbskintoneModel`を継承して作成し、更新を行いたいプロパティには`UploadTarget`属性を付与してください。

```vb
Imports kintoneDotNET.API
Imports kintoneDotNET.API.Types

Public Class BookModel
    Inherits AbskintoneModel

    <UploadTarget>
    Public Property title As String = ""

    <UploadTarget(InitialValue:="Comics")> 'ラジオボタンなどのリスト項目は、初期値の設定が可能
    Public Property bookKind As String = ""

    <UploadTarget> 'kintone上で日付/時刻/日付時刻何れでもDateTime。ただ、時刻の場合FieldTypeにTIME、日付時刻はDATETIMEを設定
    Public Property dateField As DateTime = Nothing

    <UploadTarget> '添付ファイルはkintoneFileのリストで宣言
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

### 3.レコードを登録する

### 4.レコードを更新する



