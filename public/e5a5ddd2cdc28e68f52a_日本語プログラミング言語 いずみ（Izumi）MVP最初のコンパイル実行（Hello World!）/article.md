# はじめに
日本語プログラミング言語あおい（Aoi）のMVP実装完了を受けて、日本語プログラミング言語 いずみ（Izumi）の開発を急いでおります。この参照実装は[オープンな設計言語仕様 日本語プログラミング言語 いずみ（Izumi）2026 Lv1.1](https://qiita.com/mylifewithviolin/items/0fe05e162f9d46b1042f)で規定したMVPの範疇のものです。今回最初のコンパイル実行の結果をご紹介いたします。


# 日本語プログラミング言語いずみ（Izumi）とは
いずみ（Izumi）はシステムエンジニアなどソースコードを直接生産しない職種の方々が、自ら考案したロジックをコンパイル検証するためのコンソールアプリベースのコンパイラ言語となります。

制御構文の開始シンボルとして、◇、〇、・、□などの全角記号を用い、箇条書きされた日本文としての体裁を[日本語プログラミング言語あおい三姉妹](
https://qiita.com/mylifewithviolin/items/9749c4942748b3a743d6)で共有しています。

ターゲット言語実行系のライブラリは基本的にサポートせず、あくまでロジックの検証用にコンソール出力の実行コードを生成するものとなります。ただし、近い将来データベース照会言語は一般的なSQL文記述で実行可能な状態をサポートする予定です。（このバージョンでの言及はありません。）

# この記事の状態のMVPコンパイラがコンパイルできるソースコードのレベル

**Hello表示サンプル**
```izumi:helloworld.izm
▽main()
    □コンソール.一行表示する("Hello World!")
△

```
**ローカル変数サンプル**
```mind:ifthenelse.izm
▽main()
    ・文字列 挨拶１ = "Hello World one!"
    □コンソール.一行表示する(挨拶１)
△
```
このバージョンではエントリポイントのメインが英字のままですが、これは近いうちに解消いたします。

### 各ソースコードのコンパイル・実行コマンドライン
**Hello表示サンプル**
```pwsh
& 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\helloworld.izm' '.\algorithm\bin\helloworld'
if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\helloworld.exe' }
```
**ローカル変数サンプル**
```pwsh
& 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\ifthenelse.izm' '.\algorithm\bin\ifthenelse'
if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\ifthenelse.exe' }
```

### 各ソースコードのコンパイル・実行結果
**Hello表示サンプル**
```pwsh
PS C:\developments\vscode\izumi> & 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\helloworld.izm' '.\algorithm\bin\helloworld'
PS C:\developments\vscode\izumi> if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\helloworld.exe' }
Hello World!
PS C:\developments\vscode\izumi> 
```
**ローカル変数サンプル**
```pwsh
PS C:\developments\vscode\izumi> & 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\ifthenelse.izm' '.\algorithm\bin\ifthenelse'
PS C:\developments\vscode\izumi> if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\ifthenelse.exe' }
Hello World one!
PS C:\developments\vscode\izumi> 
```
### コンパイル生成されたexeファイル

```cmd
C:\developments\vscode\izumi\algorithm\bin>dir

2026/12/13  23:16             2,048 helloworld.dll
2026/12/13  23:16           160,768 helloworld.exe
2026/12/13  23:16               184 helloworld.runtimeconfig.json
2026/12/13  23:20             2,048 ifthenelse.dll
2026/12/13  23:20           160,768 ifthenelse.exe
2026/12/13  23:20               184 ifthenelse.runtimeconfig.json
               6 個のファイル             326,000 バイト
```


# おわりに
以上です。いかがでしたでしょうか？何かの参考になれば幸いです。コンパイラが具現化できたことは感慨深いものがあります。
