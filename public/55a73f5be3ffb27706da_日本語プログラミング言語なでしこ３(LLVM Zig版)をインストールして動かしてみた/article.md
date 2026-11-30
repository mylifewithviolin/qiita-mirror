# はじめに
日本語プログラミング言語なでしこ３のLLVM Zig版がリリースされたようですので、さっそくインストールしてVSCodeのターミナルから動かしてみました。日本語プログラミング言語なでしこアドベントカレンダー2026のご案内で初めて知りました。

https://github.com/soramikan/lnako

# なでしこ３(LLVM Zig版)のインストール
よくわかっていないのでgitレポジトリのローカルクローン作成から始めます。
```cmd
C:\nadesiko3>git --version
git version 2.47.1.windows.1
```

とりあえず、gitは2.47.1が入っていることは確認。下記のコマンドでレポジトリのローカルクローンを作成します。仕事では大量にあるリポジトリの状態をぱっと見るため基本sourcetreeですが、今回もなでしこ(Go版)のときと同様gitのcliで作ります。

```cmd
C:\nadesiko3>git clone https://github.com/soramikan/lnako.git
Cloning into 'lnako'...
remote: Enumerating objects: 19072, done.
remote: Counting objects: 100% (754/754), done.
remote: Compressing objects: 100% (296/296), done.
remote: Total 19072 (delta 553), reused 458 (delta 458), pack-reused 18318 (from 2)
Receiving objects: 100% (19072/19072), 17.66 MiB | 4.32 MiB/s, done.
Resolving deltas: 100% (15707/15707), done.
Updating files: 100% (1294/1294), done.
```

できました:tada:
```cmd
C:\nadesiko3>dir
2026/11/29  14:58    <DIR>          lnako
2026/09/26  08:08    <DIR>          nadesiko3go
```

レポジトリの構造は下記のようです。かなり、複雑です。一時的な出力が反復しているようなフォルダは割愛しました。

<details><summary>lnako>tree</summary>

```cmd
C:\nadesiko3\lnako>tree
C:.
├─.githooks
├─.github
│  ├─ISSUE_TEMPLATE
│  ├─PULL_REQUEST_TEMPLATE
│  └─workflows
├─benchmarks
│  ├─cases
│  │  ├─algorithms
│  │  │  └─sieve
│  │  ├─allocation
│  │  │  └─binary-trees
│  │  ├─applications
│  │  │  └─word-count
│  │  ├─collections
│  │  │  ├─array-build
│  │  │  ├─array-scan
│  │  │  └─hash-lookup
│  │  ├─core
│  │  │  ├─branch-mix
│  │  │  ├─closure-call
│  │  │  ├─function-call
│  │  │  ├─integer-arithmetic
│  │  │  └─recursion
│  │  ├─diagnostics
│  │  │  ├─array-read-only
│  │  │  ├─array-write-only
│  │  │  ├─captured-call-empty
│  │  │  ├─dict-large-read
│  │  │  ├─dict-small
│  │  │  ├─direct-call-empty
│  │  │  ├─gc-long-lived
│  │  │  ├─gc-short-lived
│  │  │  ├─global-load-store
│  │  │  ├─local-load-store
│  │  │  ├─numeric-function-call
│  │  │  └─string-copy-fixed
│  │  ├─io
│  │  │  └─file-read
│  │  ├─numeric
│  │  │  └─nbody
│  │  ├─serialization
│  │  │  └─json-transform
│  │  ├─startup
│  │  │  ├─empty
│  │  │  └─hello
│  │  ├─strings
│  │  │  ├─string-builder
│  │  │  ├─string-concat
│  │  │  └─unicode-scan
│  │  └─toolchain
│  │      └─compile-stress-medium
│  ├─comparison
│  │  ├─arithmetic-loop
│  │  ├─array-mutation
│  │  ├─closure-loop
│  │  ├─recursion
│  │  ├─results
│  │  └─string-bench
│  ├─fixtures
│  ├─programs
│  ├─results
│  └─suites
├─compat
│  └─v3.7.24
│      └─attestations
│          └─35236586118
│              └─dispatch
├─docs
│  ├─benchmarks
│  ├─compatibility
│  ├─history
│  ├─low-level-api
│  ├─package-system
│  └─releases
├─include
├─packaging
│  └─macos
├─src
│  ├─archive
│  ├─backend
│  │  └─llvm
│  │      └─module
│  │          └─emitter
│  │              └─operations
│  ├─benchmark
│  ├─cli
│  │  └─commands
│  ├─compat
│  ├─compiler_pipeline
│  ├─frontend
│  │  └─parser
│  ├─generated
│  ├─host
│  ├─ir
│  ├─package
│  ├─plugins
│  │  ├─lowlevel
│  │  ├─node
│  │  └─system
│  │      ├─arrays
│  │      └─strings
│  ├─regexp
│  ├─runtime
│  │  ├─aot
│  │  │  └─low_level
│  │  ├─interpreter
│  │  └─low_level
│  ├─semantic
│  └─toolchain
├─tests
│  ├─fixtures
│  │  ├─module
│  │  ├─package-aot
│  │  │  ├─app
│  │  │  ├─packages
│  │  │  │  ├─demo
│  │  │  │  │  └─src
│  │  │  │  └─greeting
│  │  │  │      └─src
│  │  │  ├─reject-export-escape
│  │  │  │  └─bad
│  │  │  ├─reject-missing-export
│  │  │  ├─reject-path-traversal
│  │  │  └─reject-version-specifier
│  │  ├─package-common
│  │  │  ├─app
│  │  │  ├─packages
│  │  │  │  ├─demo
│  │  │  │  │  └─src
│  │  │  │  └─util
│  │  │  │      └─src
│  │  │  ├─reject-private-subpath
│  │  │  ├─reject-scope-alias
│  │  │  │  └─demo
│  │  │  │      └─src
│  │  │  ├─reject-symlink-escape
│  │  │  │  └─bad
│  │  │  ├─reject-undeclared
│  │  │  └─reject-version-specifier
│  │  ├─package-plugin-npm
│  │  │  ├─app
│  │  │  │  └─packages
│  │  │  │      └─leftpad
│  │  │  └─registry
│  │  │      └─left-pad
│  │  └─package-publish
│  │      ├─bundled
│  │      │  ├─packages
│  │      │  │  └─helper
│  │      │  │      └─src
│  │      │  └─src
│  │      ├─greeting
│  │      │  └─src
│  │      └─leftpad
│  ├─native_plugin
│  └─oracle
└─tools
    ├─data
    ├─lib
    │  ├─evidence
    │  └─package
    ├─oracle
    └─package-system
        ├─conformance
        │  ├─invalid
        │  │  ├─environment
        │  │  │  ├─dangling-dependency-package
        │  │  │  ├─duplicate-normalized-alias
        │  │  │  ├─empty-profile
        │  │  │  ├─invalid-runtime
        │  │  │  ├─leading-slash-normalized-alias
        │  │  │  ├─lock-sha512
        │  │  │  ├─missing-field
        │  │  │  ├─reference-mismatch
        │  │  │  └─unknown-schema
        │  │  ├─lock
        │  │  ├─manifest
        │  │  ├─npkg
        │  │  │  ├─bad-files-hash
        │  │  │  ├─commands-unknown-field
        │  │  │  ├─missing-license
        │  │  │  └─unknown-schema-version
        │  │  └─registry
        │  │      └─duplicate-id
        │  └─valid
        │      ├─environment
        │      │  ├─reference-match
        │      │  └─simple
        │      ├─lock
        │      ├─manifest
        │      ├─npkg
        │      │  ├─commands
        │      │  ├─esm
        │      │  ├─files
        │      │  ├─metadata
        │      │  ├─native
        │      │  └─source-only
        │      └─registry
        │          └─index
        └─schema

```

</details>

## 作業フォルダとファイル配置
C:\developments\vscode\lnakoというフォルダをVSCodeの作業フォルダとします。

```cmd
C:\developments\vscode\lnako code .
```

## なでしこ３のソースをコンパイル実行してみる
なでしこ３（いわゆるNode.js版）のソースです。こちらの記事で動いていたやつです。

https://qiita.com/mylifewithviolin/items/e8528eaced83894422a2


### count3
こちらがなでしこ３でコンパイル・実行できていたソースです。なでしこ３(Go版)で検証した際に、このソースコードの引数配列の扱いが変更されているのでそのままではコンパイルエラーとなったものです。

```nako:count3.nako
※【なでしこ実行モード】cnako3


count=0
countMax=0
sizeArgs=コマンドラインの配列要素数
もし (sizeArgs < 4) ならば
　　countMax=0
違えば
   エラー監視
　    countMax=コマンドライン[3] //を整数変換
　　エラーならば
 　　 countMax=0
    ここまで
ここまで

開始日時は、システム時間ミリ秒

（count < countMax）の間
	count = count + 1
ここまで

終了日時は、システム時間ミリ秒
経過時間は、終了日時-開始日時

「処理回数：{count}回」を表示する
「処理時間：{経過時間}ミリ秒」を表示する

```

# 使用AI
lnakoの使い方はまったくわかっていないので、とりあえずAIエージェントにレポジトリを調べてもらいました。
## GitHub Copilot
GitHub CopilotのPro+版。
### プロンプト１
C:\nadesiko3\lnako
は、なでしこ３(LLVM Zig版)のGithub開発リポジトリのローカルクローンです。
src\count3.nako
は、なでしこ３(Node.js版)でコンパイル・実行していたソースコードです。
このソースコードが
なでしこ３(LLVM Zig版)のCLIで正常コンパイル・実行するための要件を
docs\なでしこ３(Node.js版)ソースのコンパイル検証案.md
に出力してください。
#### 生成レスポンス１
検証案を なでしこ３(Node.js版)ソースのコンパイル検証案.md に作成しました。構文検査、Interpreter実行、AOTコンパイル・実行の手順と合格条件を記載しています。
元ソースの コマンドライン[3] は実行経路ごとに引数の渡し方が異なるため、その注意点も含めました。


**docs\なでしこ３(Node.js版)ソースのコンパイル検証案.md** 一部抜粋
```md
# なでしこ3（Node.js版）ソースのコンパイル検証案
## 目的
`src/count3.nako` をlnako（Zig＋LLVM版）で構文検査し、ネイティブ実行ファイルへ
コンパイルして実行できることを確認する。
Node.js版の実行環境やNode.js固有命令に依存しないことも確認する。

lnakoの基準環境はZig 0.17.0、LLVM/LLD 22.1.8。CLIはWindows x86_64 MSVCを例に
記載する。


## 対象ソースの処理
このプログラムはコマンドライン引数から最大処理回数を得て、`count` がその値に達するまで
加算する。引数が無い場合、または引数数が所定の条件に満たない場合は `countMax=0` と
なる。最後に処理回数と経過ミリ秒を表示する。

ソース中の `コマンドライン[3]` はNode.js版の起動引数配置を前提とする。Node.js版では
実行環境・CLI・ソースファイル名等が配列の先頭側に含まれるが、lnakoの各実行方法では
配列の内容が同じではない。したがって、同じ `[3]` を参照する場合でも、実行経路ごとに
引数の渡し方を変えて検証する。
```
上記の報告文を読むと、Node.js版をコンソールアプリとして起動するとき、バッチの中で引数の構成を整えていたような記憶が少しよみがえりました。


## 事前準備
以下は、docs\なでしこ３(Node.js版)ソースのコンパイル検証案.mdの内容です。
この環境でAOT検証を進める場合の準備は次のとおりです。

```powershell
# lnakoリポジトリでCLIをビルド
Set-Location "C:\nadesiko3\lnako"
zig build

# VS Codeワークスペースに戻り、ビルドしたCLIを使う
Set-Location "C:\developments\vscode\lnako"
$lnako = "C:\nadesiko3\lnako\zig-out\bin\lnako.exe"
& $lnako toolchain install
& $lnako build .\src\count3.nako -o .\count3.exe -O2
.\count3.exe dummy dummy 100
```

`toolchain install` はLLVM/LLDをダウンロードしてユーザーのキャッシュに配置する追加操作です。これを行わずに済ませるには、既に利用可能なLLVM/LLDを指定するか、LLVM/LLDを含むfull版を使います。ただし、full版の取得・展開自体はクローンとは別の準備です。


## 実行
このままAIエージェントに実行してもらってもよいのですが、とりあえずここからは手作業です。
Zigは別件でインストール済です。

### lnakoリポジトリでCLIをビルド
```powershell
Set-Location "C:\nadesiko3\lnako"
zig build
[2/7] steps
├─ [4] compile lib lnako_runtime safe native
│  ├─ [29780/29784] Linking
│  ├─ [10789/10789] Code Generation
│  └─ [36719] Semantic Analysis
│     └─ comptime
└─ [8] compile exe lnako debug native
   ├─ [46920/46925] Linking
   ├─ [20543/20544] Code Generation
   │  └─ frontend.parser.Parser.parseImportDirective
```
上図まではエコーがくるくる動いたのですが、下図の状態でぐぐっと重くなってしばらく待ちます。
```powershell
zig build
[4/7] steps
└─ [14] compile lib lnako_runtime safe native
   └─ [29845/29849] Linking
      └─ LLVM Emit Object
```
無事完了でエコーはすべて消えました。

```powershell
PS C:\nadesiko3\lnako> zig build
PS C:\nadesiko3\lnako> 
```
```powershell
PS C:\nadesiko3\lnako> .\zig-out\bin\lnako.exe --version      
lnako 0.2.6
```

### 作業フォルダに戻り、ビルドしたCLIでツールチェーンを導入
構文検査（`check`）とInterpreter実行（`run`）にはLLVM/LLDは不要のようですが、とりあえず導入しておきます。
```powershell
PS C:\developments\vscode\lnako> Set-Location "C:\developments\vscode\lnako"
$lnako = "C:\nadesiko3\lnako\zig-out\bin\lnako.exe"
& $lnako toolchain install
toolchain: LLVM 22.1.8  https://github.com/llvm/llvm-project/releases/download/llvmorg-22.1.8/clang%2Bllvm-22.1.8-x86_64-pc-windows-msvc.tar.xz
C:\Users\mylifewithviolin\AppData\Local\lnako\Cache\toolchains\llvm-22.1.8-windows-x86_64
```

### ビルドしたCLIでコンパイルしてみる
```powershell
PS C:\developments\vscode\lnako> & $lnako check .\src\count3.nako
.\src\count3.nako: 読み込みまたは字句解析に失敗しました: UnsupportedImport
```
これはファイルの拡張子が以前のnakoのままでは不可のようで、同一内容の拡張子nako3で通過しました。

```powershell
PS C:\developments\vscode\lnako> [Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)                                    
PS C:\developments\vscode\lnako> $OutputEncoding = [Console]::OutputEncoding
PS C:\developments\vscode\lnako> & $lnako check .\src\count3.nako3
.\src\count3.nako3: 構文・意味・中間表現に問題はありません
```

無事にコンパイル通過しました:tada:
インタプリタ実行も念のため。下記のとおり成功しました。
```powershell
PS C:\developments\vscode\lnako> & $lnako run .\src\count3.nako3  
処理回数：0回
処理時間：0ミリ秒
```
### 実行してみる
無事に実行できました:tada:
```powershell
PS C:\developments\vscode\lnako> PS C:\developments\vscode\lnako> & $lnako build .\src\count3.nako3 -o .\count3.exe -O2
.\count3.exe を生成しました
PS C:\developments\vscode\lnako> .\count3.exe dummy dummy 100
処理回数：100回
処理時間：0ミリ秒
```
ただし、この０ミリ秒という結果は正常動作か現時点で保留です。Go版は常に０ミリ秒だったため。

下記はNode.js版の実行結果です。
```cmd
C:\nadesiko\sample1>count3.nako.bat 40
処理回数：40回
処理時間：0ミリ秒
C:\nadesiko\sample1>count3.nako.bat 400
処理回数：400回
処理時間：1ミリ秒
C:\nadesiko\sample1>count3.nako.bat 4000
処理回数：4000回
処理時間：1ミリ秒
C:\nadesiko\sample1>count3.nako.bat 40000
処理回数：40000回
処理時間：7ミリ秒
C:\nadesiko\sample1>count3.nako.bat 400000
処理回数：400000回
処理時間：13ミリ秒
C:\nadesiko\sample1>count3.nako.bat 4000000
処理回数：4000000回
処理時間：93ミリ秒
C:\nadesiko\sample1>count3.nako.bat 40000000
処理回数：40000000回
処理時間：4067ミリ秒
C:\nadesiko\sample1>count3.nako.bat 400000000
処理回数：400000000回
処理時間：42226ミリ秒
```
下記はLLVM Zig版の実行結果です。結果のない回数は戻ってこない感じでしたのでCtl+Cでブレークしました。100回0ミリ秒は正常動作のようです:tada:
```powershell
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 40
処理回数：40回
処理時間：0ミリ秒
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 400
処理回数：400回
処理時間：1ミリ秒
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 4000
処理回数：4000回
処理時間：5ミリ秒
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 40000
処理回数：40000回
処理時間：36ミリ秒
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 400000
処理回数：400000回
処理時間：292ミリ秒
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 4000000
処理回数：4000000回
処理時間：2778ミリ秒
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 40000000
PS C:\developments\vscode\lnako>  .\count3.exe dummy dummy 400000000
```
Node.js版の実行環境は同じPCですが、実行したのはだいぶ前なのであくまで参考値という扱いでお願いします。
# おわりに
以上です。いかがでしたでしょうか？なにかの参考になれば幸いです。



# 参考情報
これまでの　**なでしこ３(Go版)「してみた」**　シリーズ

[日本語プログラミング言語なでしこ３(Go版GUI)でAI仕様駆動開発を行ってみた(よ！)](https://qiita.com/mylifewithviolin/items/81a31943869304575e4f)  - Qiita

[日本語プログラミング言語なでしこv1のソースをなでしこ３(Go版)で動くように修正してみた](https://qiita.com/mylifewithviolin/items/2865dfc407bdf4feb0fa)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)に「実経過時間ミリ秒」という単語をGitHubCopilotで追加してみた](https://qiita.com/mylifewithviolin/items/257a774a14d9e99499b0)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)がトランスコンパイルしたGoソースをGoでビルドしてみた](https://qiita.com/mylifewithviolin/items/d3ec3f892b6fae4bf8f9)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)でGoソースにトランスコンパイルしてみた](https://qiita.com/mylifewithviolin/items/e13c206648f232796c6c)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)をVSCodeのターミナルからインストールしてみた](https://qiita.com/mylifewithviolin/items/2a67a4fd44b997a2bc89)  - Qiita
