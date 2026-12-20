# はじめに
Qiitaではかなりレアなユーザー層かもしれませんが、日本語プログラミング言語ユーザーのみなさまは「日本語プログラミング言語でもデバッガでステップ実行したい！」と思われたことはございませんか？

# わたしのアンサー
わたしは「あるある」で、メジャーな日本語プログラミング言語でも標準添付コードエディタにおいてステップ実行で中間変数やスタックをウォッチしながらデバッグできるというプログラミング体験はあまり提供されていないような印象です。VSCode拡張などもたぶん。(あったらごめんなさい)


## 日本語プログラミング言語Mindの事例
コードエディタのGUIでソースコードの実行位置をカレント強調して、該当実行位置の変数やスタック状態をモニタしてGUIに表示するとかはなかなか難易度が高く、日本語プログラミング言語MindのC実行系を手書きでC#に書き換えていたころは遠い夢という感じでしたが、AIエージェントの強力な支援のもと下記の記事でいったんその入口に到達しました。

https://qiita.com/mylifewithviolin/items/305e2b4d909ccb416aac

デバッガでステップ実行となると、実行系から変数状態を返す他、コンパイラ側の字句解析処理も連携しなければならず、とりあえずMindの場合は先行していた実行系の互換実装にコンパイラ系もおいついてきたので日の目をみることができました。

日本語プログラミング言語Mindの実行系は独自の中間コードを使った独自のスタック仮想マシン系による処理のため、独自のデバッグ支援処理を実装しました。netcoredbgは使っていません。

# 日本語プログラミング言語いずみ（Izumi）とは
いずみ（Izumi）はシステムエンジニアなどソースコードを直接生産しない職種の方々が、自ら考案したロジックをコンパイル検証するためのコンソールアプリベースのコンパイラ言語となります。

制御構文の開始シンボルとして、◇、〇、・、□などの全角記号を用い、箇条書きされた日本文としての体裁を[日本語プログラミング言語あおい三姉妹](
https://qiita.com/mylifewithviolin/items/9749c4942748b3a743d6)で共有しています。


|言語名| カテゴリ | 用途 | 現状 |
|:-|:-|:-|:-|
| あおい（Aoi）| 日本語トランスコンパイラ言語 | 実装・開発  | 開発中 |
| いずみ（Izumi）| 日本語コンパイラ言語  | 内部設計記述  | 開発中 |
| なごみ（Nagomi）| 日本語モデリング言語  | 要求仕様記述  | 開発中  |


日本語プログラミング言語あおい（Aoi）のMVP実装完了を受けて、日本語プログラミング言語 いずみ（Izumi）の開発を急いでおります。

現在の参照実装は[オープンな設計言語仕様 日本語プログラミング言語 いずみ（Izumi）2026 Lv1.1](https://qiita.com/mylifewithviolin/items/0fe05e162f9d46b1042f)で規定したMVPの範疇のもので、MVPはC#で実装しています。定番アルゴリズムのいくつかが限定的ながらもコンパイル実行できるようになりましたので、コードエディタも実装していることにします。

# デバッグエンジンをどうするか
その際にデバッグエンジンをどうするかということで少し事前の調査を行いました。
## Microsoft Copilot
独自のプログラミング言語IDEに導入容易なC#のPEのデバッグエンジンでオープンソースのものの比較調査に使用しました。

## いずみ（Izumi）コードエディタに組み込むデバッグエンジン比較検討結果
下表はMicrosoft Copilotが出力した比較表を要約したものです。

わたしが選定の際に参考にした現状有姿情報の再掲で、この表および評価の事実性を保証するものではありません。

### Microsoft Copilotのレコメンド
>Visual Studio 相当のデバッグエンジンを作りたい場合
オープンソースなら次が参考になります。

|プロジェクト|	内容|
|---|---|
|dnSpyCE|	.NET デバッガ実装を含む|
|dnSpy|	元祖実装|
|SharpDevelop Debugger|	ICorDebug ラッパ|
|Mono.Debugger.Soft|	Mono/Unity 用|
|CLRMD|	ランタイム解析ライブラリ|
|NetCoreDbg|	.NET Core 用 OSS デバッガ|


>「自作IDE・自作コンパイラから C# PE をデバッグしたい」という目的なら、
>
>ICorDebug
NetCoreDbg
dnSpyCE のデバッガ部分
>
>この3つが有力候補です。
特に NetCoreDbg + DAP(Debug Adapter Protocol) は現代的な構成なので、自作エディタとの統合もしやすいです。

### わたしからの補足情報の提示
GitHub Copilotがnetcoredbgについて下記のように報告したがライセンスは問題ないか？
>公式の <code spellcheck="false" data-lexical-text="true">3.2.0-1092</code> Windows x64アーカイブを作業専用領域に取得し、SHA-256 <code spellcheck="false" data-lexical-text="true">3c410a45fa502415203a94fcb88654af65bf8e3dac158a5527a722e7a6b9274a</code> が公式公開値に一致した。<code spellcheck="false" data-lexical-text="true">--version</code> は <code spellcheck="false" data-lexical-text="true">3.2.0-1 (9744e1f, Release)</code>。
本体はMIT。アーカイブには本体のほか <code spellcheck="false" data-lexical-text="true">dbgshim.dll</code>、<code spellcheck="false" data-lexical-text="true">ManagedPart.dll</code>、Microsoft.CodeAnalysis関連DLLが入っており、ライセンス文書は入っていない。同梱依存物を含む再配布条件の確認は未完了であり、アプリには同梱していない。

### Microsoft CopilotのNetCoreDbgのライセンスについての補足
>結論から言うと、
netcoredbg 本体のライセンスは MIT なので、商用・OSS問わず組み込みや再配布は基本的に問題ありません。
ただし、GitHub Copilot の報告にある
「同梱依存物を含む再配布条件の確認は未完了」
という注意は妥当です。
商用製品として配布する場合は最終的に 配布予定の ZIP 内の DLL 一覧を出して Third-Party Notices を確認する のが確実です。

実際にはDLLの内容について詳しく評価情報が展開されました。
>Microsoft.CodeAnalysis
いわゆる Roslyn です。
これも Microsoft から MIT ライセンスで提供されています。

など。

# netcoredbgを使ってみることにする
以上より、netcoredbgを使ってみることにします。

# おわりに
いかがでしたでしょうか？なにかの参考になれば幸いです。デバッガの実装はこの記事の状態より進んではおりますので、おって別記事でご紹介いたしたく、よろしくお願いいたします。
