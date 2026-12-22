# はじめに
日本語プログラミング言語なでしこ２(C#. NETmono版)のレポジトリをクローンしてVSCodeのターミナルから動かしてみました。以前2014/04/22リリース版を動かしたことはありますのでたぶん動く。

https://github.com/kujirahand/nadesiko2

# なでしこ２(C#. NETmono版)レポジトリをクローン
```cmd
C:\nadesiko3>git --version
git version 2.47.1.windows.1
```

とりあえず、gitは2.47.1が入っていることは確認済。下記のコマンドでレポジトリのローカルクローンを作成します。仕事では大量にあるリポジトリの状態をぱっと見るため基本sourcetreeですが、今回もなでしこ(Go版)のときと同様gitのcliで作ります。

```cmd
C:\nadesiko2>git clone https://github.com/kujirahand/nadesiko2.git
Cloning into 'nadesiko2'...
remote: Enumerating objects: 4148, done.
remote: Total 4148 (delta 0), reused 0 (delta 0), pack-reused 4148 (from 1)
Receiving objects: 100% (4148/4148), 1.19 MiB | 31.00 KiB/s, done.
Resolving deltas: 100% (3295/3295), done.
```

できました:tada:

```cmd
C:\nadesiko2>dir

2026/12/22  00:13    <DIR>          nadesiko2
```

レポジトリの構造は下記のようです。

```cmd
C:\nadesiko2\nadesiko2>tree
フォルダー パスの一覧
ボリューム シリアル番号は 98B1-A2C7 です
C:.
├─cnako2
│  └─Properties
├─CNako2Test
│  └─Properties
├─DemoCNako2
│  └─Properties
├─Libnako
│  ├─Interpreter
│  │  └─ILCode
│  ├─JPNCompiler
│  │  ├─Function
│  │  ├─ILWriter
│  │  ├─Node
│  │  ├─Parser
│  │  └─Tokenizer
│  ├─NakoAPI
│  └─Properties
├─Nako2_CNakoDemo
│  └─CNako2Demo
│      └─Properties
├─NakoPlugin
│  ├─Properties
│  └─SimpleHelpers
├─NakoPluginADO
│  └─Properties
├─NakoPluginCtrl
│  └─Properties
├─NakoPluginDateTime
│  └─Properties
├─NakoPluginDialog
│  └─Properties
├─NakoPluginEval
├─NakoPluginFile
│  └─Properties
├─NakoPluginHttp
│  └─Properties
├─NakoPluginInstanceDemo
│  └─Properties
├─NakoPluginOfficeExcel
│  └─My Project
├─NakoPluginOfficePowerPoint
│  └─My Project
├─NakoPluginOfficeTest
│  └─Properties
├─NakoPluginOfficeTestApp
│  └─Properties
├─NakoPluginRegex
│  └─Properties
├─NakoPluginSample
│  └─Properties
├─NakoPluginSystem
├─NakoPluginTag
│  └─Properties
├─NakoPluginTest
│  └─Properties
├─packages
│  ├─SimpleHelpers.FileEncoding.1.3.2
│  │  └─content
│  │      └─SimpleHelpers
│  └─UDE.CSharp.1.1.0
│      ├─content
│      └─lib
└─ReleaseFiles
```

## 作業フォルダとファイル配置
C:\developments\vscode\nadesiko2というフォルダをVSCodeの作業フォルダとします。

```cmd
C:\developments\vscode\nadesiko2 code .
```

## なでしこ２のソースをコンパイル実行してみる
こちらの記事でなでしこ２（2014/04/22リリース版）で動かそうとしたソースです。

https://qiita.com/mylifewithviolin/items/e621f4ee39f594dcfceb

## 使用AI
なでしこ２の構文はよくわかっていないので、とりあえずAIエージェントにレポジトリを調べてもらいました。
## GitHub Copilot
GitHub CopilotのPro+版。
### プロンプト１
C:\nadesiko2\nadesiko2
は
なでしこ２(C#. NETmono版)のGithub開発リポジトリのローカルクローンです。
C:\developments\vscode\nadesiko2\src\count3.nako
C:\developments\vscode\nadesiko2\src\helloworld3.nako
はなでしこ３(Node.js版)でコンパイル・実行していたソースコードです。(UTF-8)
このソースコードが
なでしこ２(C#. NETmono版)のCLIで正常コンパイル・実行するための
docs\なでしこ３(Node.js版)ソースのコンパイル検証案.md
に出力してください。
なでしこ２(C#. NETmono版)用に修正したら
src\count2.nako
src\helloworld2.nako
に出力するとしてください。
#### 生成レスポンス１
>以下を出力しました。
count2.nako
helloworld2.nako
なでしこ３(Node.js版)ソースのコンパイル検証案.md
各ファイルはUTF-8で、実行回数は固定で10回です。

### count2.nako

```nako:count2.nako
※【なでしこ実行モード】cnako

count=0
countMax=10

開始日時は、システム時間

Iを1からcountMaxまで繰り返す
	count = count + 1

終了日時は、システム時間
経過時間は、終了日時-開始日時

「処理回数：{count}回」を表示
「処理時間：{経過時間}ミリ秒」を表示
```

### helloworld2.nako

```nako:helloworld2.nako
※【なでしこ実行モード】cnako

count=0
countMax=10

開始日時は、システム時間

Iを1からcountMaxまで繰り返す
	「Hello World!」を表示
	count = count + 1

終了日時は、システム時間
経過時間は、終了日時-開始日時

「処理回数：{count}回」を表示
「処理時間：{経過時間}ミリ秒」を表示
```

**docs\なでしこ3 (Node.js版)ソースのなでしこ2 (C# / Mono版)コンパイル検証案.md** 一部抜粋
```md
# なでしこ3 (Node.js版)ソースのなでしこ2 (C# / Mono版)コンパイル検証案
## 対象

- なでしこ3ソース
  - `src\count3.nako`
  - `src\helloworld3.nako`
- なでしこ2用に変換したソース
  - `src\count2.nako`
  - `src\helloworld2.nako`
- 対象リポジトリ
  - `C:\nadesiko2\nadesiko2`
- 対象CLI
  - `cnako2\bin\Debug\cnako2.exe`

## 変換方針

元ソースを、なでしこ2のCLIで直接コンパイル・実行できる構文に置き換えました。

1. 実行モード宣言は `※【なでしこ実行モード】cnako` に変更しました。
2. なでしこ3固有のコマンドライン引数処理を削除し、実行回数を `countMax=10` に固定しま
 した。
3. なでしこ2のテスト済み構文である `システム時間`、`Iを1からcountMaxまで繰り返す`、`を
 表示` を使用しました。
4. 出力ソースはUTF-8で保存しました。

なでしこ2 CLIの現実装は、ソースファイル名と通常のコマンドライン引数を区別できることが
前提です。引数を使用したい場合は、まずCLI側のオプション解析を修正する必要があります。
固定回数版ではこの制約を回避しています。
```


# なでしこ２(C#. NETmono版)レポジトリのCLIリビルドは今回は断念
monoをインストールするか.NET Framework 4.5 Developer Packをインストールするか悩ましかったので、今回はリポジトリのCLIのリビルドは断念しました。

# 2014/04/22リリース配布版の環境が残っていた
2024年に検証した2014/04/22リリース配布版の環境が残っていたのでとりあえずそちらを利用することにしました。

**以下はAIエージェントが実行した結果です。**

## 使用したCLI:

- `C:\nadesiko2\vscode\bin\cnako2.exe`

プラグインディレクトリ:

- `C:\nadesiko2\vscode\bin\plug-ins`

※人間系補足　本来、リポジトリのソースコードをビルドする環境としては下記のパスを用意していました。ソースはこちらに格納されています。
- `C:\developments\vscode\nadesiko2\src`

## 実行コマンド

VS CodeのPowerShellターミナルで、次のコマンドを実行しました。

```powershell
& 'C:\nadesiko2\vscode\bin\cnako2.exe' 'C:\developments\vscode\nadesiko2\src\count2.nako'
& 'C:\nadesiko2\vscode\bin\cnako2.exe' 'C:\developments\vscode\nadesiko2\src\helloworld2.nako'
```
## count2.nakoの検証結果

### 実行出力

```text
C:\nadesiko2\vscode\bin
C:\nadesiko2\vscode\bin\plug-ins
処理回数：10回
処理時間：5ミリ秒
EXIT=0
```

### 判定

- コンパイル・実行は正常終了
- 終了コードは`0`
- 処理回数は`10回`
- 処理時間は実行ごとに変動するため、上記の5ミリ秒は今回の実行結果
- `システム時間`、ループ、変数更新、文字列表示の構文が配布版CLIで正常に動作

## helloworld2.nakoの検証結果

### 実行出力

```text
C:\nadesiko2\vscode\bin
C:\nadesiko2\vscode\bin\plug-ins
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
処理回数：10回
処理時間：16ミリ秒
EXIT=0
```

### 判定

- コンパイル・実行は正常終了
- 終了コードは`0`
- `Hello World!`は10回表示
- 処理回数は`10回`
- 処理時間は実行ごとに変動するため、上記の16ミリ秒は今回の実行結果

## 補足

`cnako2.exe`はソースファイルを直接読み込んでコンパイル・実行するCLIのようです。この検証では、別途`.exe`を生成したのではなく、配布版CLIがソースを処理して実行しています。


# おわりに
以上です。いかがでしたでしょうか？なにかの参考になれば幸いです。
