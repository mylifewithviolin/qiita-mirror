# はじめに
日本語プログラミング言語なでしこ２(C#. NETmono版)のC#. NETCore版互換実装の許諾をなでしこ開発者の@kujirahandさんよりいただいたので、さっそく実装案とPoC実装をご紹介します。PoCまではわりとはやい:relaxed:

# なでしこ２(C#. NETmono版)公式レポジトリ
https://github.com/kujirahand/nadesiko2

こちらはなでしこ２の公式レポジトリです。参考にこちらの記事も見ておいていただくと本記事わかりやすいかと思われます。

https://qiita.com/mylifewithviolin/items/c9445cca19c3340844fe

## 使用AI
GitHub CopilotのPro+版。
筆者自身のオリジナル日本語プログラミング言語あおい・いずみ・なごみの内部設計・実装主担当です。こちらのプロンプトリソースも利用します。

# なでしこ２互換コンパイラ実装案
以下は実際の内部レビュー文書の割愛版です。

## 1. 目的と前提

なでしこ２ C#/Mono版のソースと実行結果を基準に、C#/.NET上で動作する互換コンパイラ・実行系を実装します。コマンドライン実行と将来のデバッガ付きエディタの両方から利用できるよう、次の二つを分離します。これはあおい・いずみの実装で採用している構成です。

| 成果物 | 責務 |
|---|---|
| `cnadesiko2.exe` | コマンドラインの解析、入出力、ホスト設定、終了コード。コアを呼び出す薄い実行ホスト |
| `nadesiko2Core.dll` | ソース読込み、字句・構文解析、なでしこ用中間命令の生成と実行、標準命令、デバッグ機能 |

- 言語バージョンは `C:\developments\cs14\aoi\Directory.Build.props` と同じ **C# 14.0** です。同ファイルに合わせ `net10.0`、Nullable・ImplicitUsings・Deterministicを基本とします。
- 初期の受入環境は **Windows x64、.NET 10** です。`cnadesiko2.exe` はWindows向けapphostであり、framework-dependent配布の場合は対応ランタイムと `.dll`、`.runtimeconfig.json`、`.deps.json` 等も必要です。単独のexeとして動くことは保証しません。
- 他OSは後述の環境差を検証後に対応します。
- 互換対象は、指定された参照クローン `C:\nadesiko2\nadesiko2` の **追跡済みソース**です。調査時のHEADは `d43c504b00263bc07954c3d62e01d15936bda8b1` です。未追跡の `obj` が存在するため、生成物を正本としません。参照版を変更するときは基準を記録し直します。

## 2. 構成

```text
利用者 / 将来のエディタ
    │ CLI                       │ .NETホストAPI または DAP
    ▼                           ▼
cnadesiko2.exe ────────────→ nadesiko2Core.dll
                              ├ Source / Diagnostics
                              ├ Lexer / Parser / AST
                              ├ Binder / 独自命令生成 / SourceMap
                              ├ VM / 値・変数・呼出しフレーム
                              ├ 標準命令 / プラグイン契約
                              └ DebugSession / 実行制御
```

配置案:

```text
src/
  cnadesiko2/             CLI・DAPホスト
  nadesiko2Core/          コンパイラ・VM・デバッグAPI・標準命令
tests/
  nadesiko2Core.Tests/    解析・実行・デバッグの単体／統合試験
  Compatibility.Tests/    旧版との比較ケース・実行ハーネス
docs/                     仕様・対応表・検証結果
```

`src` 以下にはサンプル実行用のPOCを実装しています。実装範囲と検証結果はPOC実装完了レポートを参照してください。

## 3. 旧VMの扱い

旧版の `NakoInterpreter` は、コンパイラが生成したなでしこ独自の命令列を、計算スタック・変数・呼出し履歴を使って実行します。新実装では、**旧VMのバイナリを呼び出すのではなく、その実行方式と挙動を参考に、.NET 10向けのVMを `nadesiko2Core.dll` 内に実装する**方針です。

```text
旧版: なでしこソース → 旧コンパイラ → 旧独自命令列 → 旧VM → 実行結果
          │                                                │
          │ 同じソース                                     │ 比較
          ▼                                                ▼
新版: なでしこソース → 新コンパイラ → 新独自命令列 → 新VM → 実行結果
                                                    │
                                    デバッグAPI ←───┘
```

- 新VMは旧版の演算、変数、関数呼出し、制御構造、標準命令などの挙動を互換性の基準とし、同じ入力に対する出力・副作用・エラーを旧版と比較します。旧VM自体は互換性を調べるための参照・比較対象です。
- 旧命令の種類や処理を調査して新VMの設計に生かしますが、旧命令列の形式や命令番号とのバイナリ互換、旧命令列を新VMで直接実行できることは初期対象に含めません。ソースの流用が必要な場合は、前述の許諾条件を確認します。
- 新VMの実行状態はセッションごとに管理し、同じVMを通常実行とデバッグ実行に使用します。デバッガは新VMの実際の停止位置・変数・呼出し履歴を参照します。旧VMを別途実行してデバッグ値を推測する方式にはしません。

## 4. CLIの契約案

```text
cnadesiko2 <sourcefile>
cnadesiko2 -e <code>
cnadesiko2 -desc <sourcefile>
cnadesiko2 -debug <sourcefile>
cnadesiko2 -wait <sourcefile>
```

上記は旧オプションの継承を意図した案で、`-eval`、`-descript` も旧版との比較対象とします。複数引数、順序、不明オプション、`-e` の値、空入力、引用符、`コマンドライン` 変数の内容を旧版で実測し、互換モードの期待値を確定します。旧版の `-debug` は実行経過の表示であり、後述のDAPデバッグと混同しません。

## 5. 将来のデバッガ付きエディタとの連携

参照資料はいずみのデバッガ実装プランと完了レポートです。固定スナップショット、実際に実行中の値、ステップ、ブレークポイント、出力、セッション管理、失敗時の明示という方針を継承します。

ただし、いずみはCLRのPE・Portable PDBを生成するのに対し、本案は独自VMで命令を実行します。**netcoredbgをそのままVMに接続しても、なでしこソースの停止位置やVM変数を自動取得できません。** CLRのPDB生成やいずみの実デバッガ実証を本案の実証済み事項として扱いません。

### 5.1 第一候補: VMデバッグAPIと専用DAPアダプター
- 通常実行とデバッグ実行は同じVM・命令・標準命令を使います。VMに文の実行直前の安全な停止点を設け、命令アドレスからソース文とフレームに対応付けます。別のソース解釈器で値を模擬しません。


# なでしこ２互換コンパイラPOC実装完了レポート
[先の記事](https://qiita.com/mylifewithviolin/items/c9445cca19c3340844fe)で検証した2014/04/22リリース配布版でコンパイル・実行できた２つのサンプルソースコードをコンパイル・実行できることをPoCの課題としました。２つのサンプルソースコードの内容は先の記事をご参照ください。

## 対象

- 対象は `C:\developments\vscode\nadesiko2\src\count2.nako` と `C:\developments\vscode\nadesiko2\src\helloworld2.nako` です。両ファイルはUTF-8のBOMなしで、代入、整数の加減算、範囲指定の繰返し、文字列埋込み、表示、システム時間を使用しています。
- 旧実装の `NakoPluginDateTime` では「システム時間」は初回使用時に開始する `Stopwatch` の経過ミリ秒です。`NakoILWriter` の範囲指定ループは終端を含み、条件を評価するたびに終端式を再評価します。旧CLIの「表示」は改行付きです。

### サンプル実行

次の２コマンドはいずれも**終了コード0**でした。経過時間は実行ごとに変わります。

```powershell
.\src\cnadesiko2\bin\Debug\net10.0\cnadesiko2.exe C:\developments\vscode\nadesiko2\src\count2.nako
.\src\cnadesiko2\bin\Debug\net10.0\cnadesiko2.exe C:\developments\vscode\nadesiko2\src\helloworld2.nako
```

`count2.nako` の実測出力:

```text
処理回数：10回
処理時間：8ミリ秒
```

`helloworld2.nako` は `Hello World!` を10行出力した後、次を出力しました。

```text
処理回数：10回
処理時間：12ミリ秒
```

## 制約

- これはサンプルに必要な範囲のPOCです。一般的ななでしこ２構文、文字列や数値の全仕様、旧プラグイン、取込み、関数、旧CLIオプション、デバッガやDAPは未対応です。未対応構文や未定義変数はエラーを出し、成功として扱いません。


# おわりに
以上です。いかがでしたでしょうか？なにかの参考になれば幸いです。長い道のりの開発がはじまりました。PoC->MVP->互換完了といきたいところですが、カメで進みます:joy:デバッグエンジンはC#実装だからnetcoredbgが使えるかなとか思っていましたが、独自VMとのことでさすがなでしこ２！
