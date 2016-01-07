ここでは、テストコードを実際に稼働させるための詳しい設定について記載します。

1.テスト用のkintoneアプリを作成  
`kintoneDotNET/documents/kintoneUnitTest.zip`がアプリテンプレートとなっており、これを kintoneシステム管理＞アプリテンプレートから読み込むとテンプレートが作成されます。
このテンプレートを元に、アプリを作成してください。

2.テストデータを投入  
同じくdocumentsのフォルダにある`testdata.csv`をアプリに読み込んでください。

3.設定ファイルを記述  
cloneした状態では当然kintoneへの接続情報が何もないため、これを設定する必要があります。
[こちら](https://gist.github.com/icoxfog417/10954505#file-app-debug-config)を元に`kintoneDotNET/kintoneDotNETTest`配下にapp.Debug.Configを作成してください(app.Configはそのままで、Debugの方に設定を記載)。

4.テストの実行  
ビルドをし、[テストを実行します](https://msdn.microsoft.com/ja-jp/library/ms182470.aspx)。
`APITest.vb`の中にある`Read`が最も単純な読込のテストなので、まずはこちらを実行し稼働するかどうかテストしてみてください。

