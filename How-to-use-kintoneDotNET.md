※サンプルはVB.NETで記載していますが、C#でも同様に使用可能です。C#版が参照したい場合はAPIドキュメントか[こちらのサイト](http://www.developerfusion.com/tools/convert/vb-to-csharp/)でコードをC#に変換してください。

### 1.モデルを作成する
kintone上のレコードを表現するモデルを作成します。  
このモデルは、`AbskintoneModel`を継承して作成し、更新を行いたいプロパティには`UploadTarget`属性を付与してください。

```vb
Public Class BookModel
    Inherits AbskintoneModel

    <UploadTarget>
    Public Property title As String = ""

    <UploadTarget(InitialValue:="Comics")> 'ラジオボタンなどのリスト項目は、初期値の設定が可能
    Public Property bookKind As String = ""

    <UploadTarget> 'Date型はデフォルト日付だが、FieldTypeにTIMEで時刻、DATETIMEで日付時刻を使用可能
    Public Property dateField As DateTime = Nothing

    <UploadTarget> '添付ファイルは配列型で宣言
    Public Property imageFile As New List(Of kintoneFile)

    Private _app As String = "1" 'アプリケーションのID
    Public Overrides ReadOnly Property app As String
        Get
            Return _app
        End Get
    End Property

End Class
```

### 2.レコードを検索する

### 3.レコードを登録する

### 4.レコードを更新する



