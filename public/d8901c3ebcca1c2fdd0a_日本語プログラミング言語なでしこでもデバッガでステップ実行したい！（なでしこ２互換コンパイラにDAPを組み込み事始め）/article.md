# はじめに
日本語プログラミング言語なでしこユーザーのみなさまは「日本語プログラミング言語なでしこでもデバッガでステップ実行したい！」と思われたことはございませんか？

日本語プログラミング言語なでしこ２(C#. NETmono版)のC#. NETCore版互換実装の許諾をなでしこ開発者の@kujirahandさんよりいただいたので、日本語プログラミング言語なでしこ２互換実装でもコードエディタにおいてステップ実行で中間変数やスタックをウォッチしながらデバッグできるというプログラミング体験をめざしてみます。

# なでしこ２互換コンパイラのデバッガ構想
なでしこ２はC#実装なので互換実装でnetcoredbgが使えるかもと読みましたが、そうではありませんでした。構想図をよく見ると「ＶＭ」という単語があることがわかります。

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

## VM（なでしこ２仮想マシン）の扱い

旧版の `NakoInterpreter` は、コンパイラが生成したなでしこ独自の命令列を、計算スタック・変数・呼出し履歴を使って実行します。すごい！これをなでしこ２VM（なでしこ２仮想マシン）と呼称します。

```text
旧版: なでしこソース → 旧コンパイラ → 旧独自命令列 → 旧VM → 実行結果
          │                                                │
          │ 同じソース                                     │ 比較
          ▼                                                ▼
新版: なでしこソース → 新コンパイラ → 新独自命令列 → 新VM → 実行結果
                                                    │
                                    デバッグAPI ←───┘
```

## デバッガ付きエディタとの連携

参照実装は日本語プログラミング言語いずみのデバッガ実装プランと完了レポートです。固定スナップショット、実際に実行中の値、ステップ、ブレークポイント、出力、セッション管理、失敗時の明示という方針を継承します。

ただし、いずみはCLRのPE・Portable PDBを生成するのに対し、なでしこ２は独自VMで命令を実行します。**netcoredbgをそのままVMに接続しても、なでしこソースの停止位置やVM変数を自動取得できません。** CLRのPDB生成やいずみの実デバッガ実証を本案の実証済み事項として扱うことはできません。

そこで新互換実装では、**旧VMのバイナリの実行方式と挙動を参考に、.NET 10向けのなでしこ２VMを `nadesiko2Core.dll` 内に実装する**方針とします。

### なでしこ２コード・プロジェクト構成

```text
nadesiko2code/
├─ docs/
│  └─ テキストエディタアプリケーション実装プラン.md
├─ src/
│  └─ Nadesiko2Code/
│     ├─ Views/
│     │  ├─ MainWindow.xaml
│     │  ├─ EditorView.xaml
│     │  └─ ConsoleView.xaml
│     ├─ ViewModels/
│     │  ├─ MainViewModel.cs
│     │  ├─ EditorViewModel.cs
│     │  ├─ DebuggerViewModel.cs
│     │  └─ ConsoleViewModel.cs
│     ├─ Models/
│     │  ├─ DocumentState.cs
│     │  └─ DebugState.cs
│     ├─ Services/
│     │  ├─ FileSystemService.cs
│     │  ├─ CompilationService.cs
│     │  ├─ ExecutionService.cs
│     │  ├─ DebugSessionService.cs
│     │  └─ DapClient.cs
│     └─ Nadesiko2Code.csproj
├─ tests/
│  ├─ Nadesiko2Code.Tests/
│  └─ DapProbe/
├─ Nadesiko2Code.sln
└─ global.json
```


### エディタ画面構成
まだPoCなので、日本語プログラミング言語なでしこ２固有の雰囲気といったものはだせていませんが、VSCodeのような王道パターンを基本系といたします。

```text
┌──────────────────────────────────────────────────────────────┐
│ ファイル   編集   表示   ビルド   デバッグ                  │
├──────────────────────┬───────────────────────────────────────┤
│ デバッガ             │ [ソースコードエディタ] [実行コンソール]│
│ 状態・停止理由       │                                       │
│ コールスタック       │ エディタ: 行番号・診断・停止・BP       │
│ 引数・ローカル       │ コンソール: 出力・診断・終了状態       │
├──────────────────────┤                                       │
│ フォルダエクスプローラ│                                       │
│  作業フォルダ         │                                       │
│   ├─ sample.nako      │                                       │
│   └─ ...              │                                       │
├──────────────────────┴───────────────────────────────────────┤
│ 文書パス / 文字コード / 改行 / 未保存 / 行・列 / 実行状態  │
└──────────────────────────────────────────────────────────────┘
```

## デバッグエンジン構想

通常実行とデバッグ実行は同じVM命令と標準命令を使用するようにします。独立した疑似インタープリタで表示値を計算しないようにします。

```text
Nadesiko2Code
  固定ソーススナップショット
       │
       ▼
nadesiko2Core.dll
  Lexer / Parser / Compiler / VM
       │
       ├─ NakoDebugSession
       │    Step / Continue / Breakpoints / Variables
       │
       ▼
cnadesiko2.exe --dap または専用DAPホスト
       │ stdin / stdout / DAP
       ▼
Nadesiko2Code DAPクライアント
  コールスタック / 停止位置 / 変数表示
```

初期版の連携方式は次のいずれかをPoCで選択できるようにします。

1. `nadesiko2Core.dll`をエディタへ直接参照し、エディタ内で同期デバッグを試験する。
2. `cnadesiko2.exe --dap`を別プロセスとして起動し、UIとコアを分離する。

後者はいずみに近い感じです。こちらもまだPoC実装ですがnetcoredbg.exeとDAPで通信している構想となっています。前者はMind8互換コンパイラの実装に近いような印象です。


# おわりに
以上です。いかがでしたでしょうか？なにかの参考になれば幸いです。長い道のりの開発がはじまりました。次回はエディタ画面PoCが動いているところをご紹介できるように頑張ります。（いつになるかは未定:relaxed:）
