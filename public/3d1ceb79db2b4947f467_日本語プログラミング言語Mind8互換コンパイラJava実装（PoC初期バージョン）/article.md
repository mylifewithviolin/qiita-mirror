# はじめに
Java仮想マシン (JVM) 上で走行するMind８中間コードディスパッチャを実装するというテーマ[^1]がわたしの中にあって、それはC言語で実装された公式Mind8コンパイラが生成したmcoファイル（Mind８中間コードファイル）をJava仮想マシン上で動かすという流れです。それと対をなすのが本記事のテーマでMind8互換コンパイラをJavaで実装するというものです。

Javaで実装されたMind8互換コンパイラが生成したmcoファイルは、C言語で実装された公式ディスパッチャでも動きますが、Java仮想マシン (JVM) 上で動作する前記互換ディスパッチャでも動作、または.NETのCLR互換ディスパッチャでも動作するということをめざすものです。



# 日本語プログラミングMind（マインド）とは
プログラミング言語Mind（マインド）は自然な日本語で記述できるスタック指向の軽量中間コードコンパイラ言語です[^2]。単語間の分かち書きが必須であくまで形式言語ですが、逆ポーランド記法[^3]で分かち書きされた日本語単語の語順が自然と日本語の語順となる「自然さ」で書くことができます。実装言語はCまたはTcl/Tk、Mind自身。


# Mind8 Console互換コンパイラJava実装案

実装の流れとしては中間コード実行器（ディスパッチャ）がまずあって、それに対応する生成器（コンパイラ）を段階的に実装していくというものです。実行器の方も完全に互換範囲をカバーしていませんが、ステップバイステップで広げていき、それに対応して生成器も拡張していくという流れとなります。

## 目的

Mindソースから、Mind8のC製コンソールディスパッチャで実行できる `.mco` を生成するJava互換コンパイラを実装します。最初のPoCでは**コンソール用ランタイムを対象とするコンパイラライブラリとCLI**までを完成範囲とします。

コンパイラ本体はファイルI/Oやコンソール出力から分離し、ソース解析からMCOイメージ生成までをライブラリAPIとして提供します。CLIはそのAPIを呼び出して入出力と診断表示を担当します。これはC#互換実装と同じです。

※コンパイラをCLI本体とライブラリAPIで分離しているのは、別テーマのデバッガ機能付きエディタの実装に対応させるため、またはVSCodeのデバッグ機能に対応させるための構想です。

## 構成

C#互換実装と同様に日本語プログラミング言語あおい（Aoi）コンパイラの「ライブラリによる解析・生成」と「薄いCLI」の分離を参考にしています。

Java 20の標準機能であるrecord等を利用し、コンパイラ機能を `rmind8compiler` パッケージにまとめます。ディスパッチャ側の既存パッケージ名 `mind8dispacher` とは分離します。

```text
Rmind8Compiler/
  src/
    rmind8compiler/
      Main.java                  # CLIエントリーポイント
      Rmind8Compiler.java        # コンパイルAPI
      CompilationDiagnostic.java
      CompilationResult.java
      DiagnosticStage.java
      McoTargetProfile.java      # console ABI定義
      McoImage.java
      McoEncoder.java
      MindSourceParser.java
      MindProgram.java           # AST / 構文モデル
      McoCodeGenerator.java      # IRとMコード生成
  tests/
    rmind8compiler/
      RegressionTests.java
    fixtures/
      sources/
      expected/
      mco/
  build/                         # javacの出力先（生成物）
```


### Core API案

```java
package rmind8compiler;

import java.util.List;
import java.util.Objects;
import java.util.Optional;

public record CompilationDiagnostic(
        String code,
        DiagnosticStage stage,
        String sourceName,
        Integer line,
        Integer column,
        String message) {
}

public record CompilationResult<T>(
        Optional<T> value,
        List<CompilationDiagnostic> diagnostics) {
    public CompilationResult {
        value = Objects.requireNonNull(value);
        diagnostics = List.copyOf(Objects.requireNonNull(diagnostics));
    }

    public boolean succeeded() {
        return value.isPresent();
    }
}

public interface Rmind8Compiler {
    CompilationResult<McoImage> compile(
            String source, String sourceName, McoTargetProfile target);
}
```

- `compile` はメモリー上の入力を受け取り、ファイルI/Oや標準出力を行わないとします。
- `McoTargetProfile` はPoCではconsole ABIのみを許可し、MCOバージョン、ランタイム番号、シリアル番号、C関数番号表、文字コード等の確定値を保持します。
- `CompilationResult` は成功時にイメージ、失敗時にソース位置付き診断を返す。診断リストは不変コピーとし、失敗を空の正常イメージとして表現しません。
- 解析ごとの状態を分離し、同じコンパイラインスタンスで複数回コンパイルしてもシンボル表・ラベル・出力バッファが漏れないようにします。
- バイト列を保持する `McoImage` は、生成時・取得時に配列を複製するなどして、呼出し側から内部状態が変更されないようにします。


### CLI案

```text
rmind8cj [--target console] <input.src> <output.mco>
```

PoCのターゲットはconsoleに固定しています。未指定時に異なるABIを暗黙選択せず、明示された非対応ターゲットは使用方法エラーにします。出力先と同じディレクトリに一時ファイルを作り、コンパイル成功後に置換することで、失敗時に既存MCOを壊さないようにします。

## コンパイルパイプライン

1. **ソース入力**: 既存コンパイラが受け付ける文字コード、改行、ファイル分割・インクルード規則を確認します。文字コードを明示してデコードし、未対応文字やデコード失敗を診断する。
2. **字句解析**: Mindの予約語、識別子、数値・文字列リテラル、コメント、区切り記号をトークン化し、各トークンに行・列を付けします。
3. **構文解析**: PoCの対応構文をASTへ変換する。構文木の段階で未対応構文を明確に拒否します。
4. **意味解析**: 語・変数・定数・ラベルを解決し、型やスタック効果、参照先、データサイズを検査します。C語の呼出しはconsole ABIプロファイルに存在する番号のみ許可します。
5. **IRとリンク解決**: ラベルを持つ命令列、データ領域、Mind単語LOC、スタック要件を保持するIRを作ります。分岐先等の未確定参照を一括解決し、オフセット範囲と命令境界を検証します。
6. **MCOエンコード**: ABIに定められたバイト順・ワード幅でMコード、LOCテーブル、固定長メタデータを直列化します。サイズ・オフセットのオーバーフロー、上限超過、未解決ラベルを出力前に検出します。
7. **CLI出力**: Coreの成功結果のみを書き出し、診断は標準エラーへ、終了コードは成功0／失敗非0とします。

※コンパイルパイプラインの実装構成は公式Mind８コンパイラの実装とは大きく異なりますが、C#互換実装とは近い構成となります。

# この記事の状態のMind8互換コンパイラがコンパイルできるソースコードのレベル
厳密には生成できるmco中間コードの範囲はC#互換実装より狭いですが、現時点のC#互換実装がコンパイルしたサンプルコードはJava互換実装でもコンパイルできます。

**Hello表示サンプル hello**
**ローカル変数サンプル variables**
**バイナリサーチサンプル binarysearch**
**バブルソートサンプル bubblesort**
**挿入ソートサンプル insertsort**

これらのMindソースコードの具体的内容は下記の記事をご参照ください。

https://qiita.com/mylifewithviolin/items/1081a3adee8c09b81b81

```cmd
C:\developments\java20\remind8cj\tests\fixtures>dir

2025/12/21  08:28             1,616 binarysearch.src
2025/12/21  09:40             3,064 bubblesort.src
2026/11/17  21:38                50 hello.src
2025/12/27  15:53             2,362 insertsort.src
2026/11/17  21:39               112 variables.src
               5 個のファイル               7,204 バイト
```

## 各ソースコードのコンパイルコマンドライン

**hello**

```powershell
java -cp build rmind8compiler.Main --target console "tests\fixtures\hello.src" "tests\fixtures\hello.mco"
```

**variables**

```powershell
java -cp build rmind8compiler.Main --target console "tests\fixtures\variables.src" "tests\fixtures\variables.mco"
```

**binarysearch**

```powershell
java -cp build rmind8compiler.Main --target console "tests\fixtures\binarysearch.src" "tests\fixtures\binarysearch.mco"
```

**bubblesort**

```powershell
java -cp build rmind8compiler.Main --target console "tests\fixtures\bubblesort.src" "tests\fixtures\bubblesort.mco"
```

**insertsort**

```powershell
java -cp build rmind8compiler.Main --target console "tests\fixtures\insertsort.src" "tests\fixtures\insertsort.mco"
```

## コンパイル生成されたmcoファイル

```cmd
C:\developments\java20\remind8cj\tests\fixtures>dir *.mco

2026/12/05  11:08             2,428 binarysearch.mco
2026/12/05  11:08             3,053 bubblesort.mco
2026/12/05  11:07               189 hello.mco
2026/12/05  11:08             3,602 insertsort.mco
2026/12/05  11:08               207 variables.mco
               5 個のファイル               9,479 バイト
```

### 生成したMCOをJava互換ディスパッチャで実行

Javaコンパイラプロジェクトのルートで、Java互換ディスパッチャのビルド済みクラスが `C:\developments\vscode\mind8dispachjava\build` にある状態で各コマンドを実行します。`--reference-output` は参照出力比較用の出力モードを有効にします。

`--reference-output` は日本語をUTF-8で出力します。各コマンドを実行する前に、同じPowerShellセッションでコンソールの出力文字コードをUTF-8に設定します。

```powershell
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
```

```powershell
java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\hello.mco"
```
```powershell
java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\variables.mco"
```
```powershell
java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\binarysearch.mco"
```
```powershell
java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\bubblesort.mco"
```

```powershell
java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\insertsort.mco"
```

#### 生成したMCOをJava互換ディスパッチャ実行（結果）
**hello**
```powershell
PS C:\developments\java20\remind8cj> java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\hello.mco"
Hello by mind8
PS C:\developments\java20\remind8cj> 
```
**variables**
```powershell
PS C:\developments\java20\remind8cj> java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\variables.mco" 
変数の確認
PS C:\developments\java20\remind8cj> 
```
**binarysearch**
```powershell
PS C:\developments\java20\remind8cj> java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\binarysearch.mco"
探索対象のボール数　18
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　16　17　18　

8つ目にはない
12つ目にはない
14つ目にはない
15つ目にあった！
PS C:\developments\java20\remind8cj> 
```
**bubblesort**
<details><summary>こちらの出力は少し長いので閉じておきます。</summary>

```powershell
PS C:\developments\java20\remind8cj> java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\bubblesort.mco"

整列前　
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　19　18　17　16　15　14　13　12　11　10　 9　 8　 7　 6　 5　

外側要素番号1
　内側要素番号1
　要素番号1と2を入れ替えました。18　⇔　19
　内側要素番号2
　要素番号2と3を入れ替えました。17　⇔　19
　内側要素番号3
　要素番号3と4を入れ替えました。16　⇔　19
　内側要素番号4
　要素番号4と5を入れ替えました。15　⇔　19
　内側要素番号5
　要素番号5と6を入れ替えました。14　⇔　19
　内側要素番号6
　要素番号6と7を入れ替えました。13　⇔　19
　内側要素番号7
　要素番号7と8を入れ替えました。12　⇔　19
　内側要素番号8
　要素番号8と9を入れ替えました。11　⇔　19
　内側要素番号9
　要素番号9と10を入れ替えました。10　⇔　19
　内側要素番号10
　要素番号10と11を入れ替えました。9　⇔　19
　内側要素番号11
　要素番号11と12を入れ替えました。8　⇔　19
　内側要素番号12
　要素番号12と13を入れ替えました。7　⇔　19
　内側要素番号13
　要素番号13と14を入れ替えました。6　⇔　19
　内側要素番号14
　要素番号14と15を入れ替えました。5　⇔　19
　内側要素番号15
外側要素番号2
　内側要素番号1
　要素番号1と2を入れ替えました。17　⇔　18
　内側要素番号2
　要素番号2と3を入れ替えました。16　⇔　18
　内側要素番号3
　要素番号3と4を入れ替えました。15　⇔　18
　内側要素番号4
　要素番号4と5を入れ替えました。14　⇔　18
　内側要素番号5
　要素番号5と6を入れ替えました。13　⇔　18
　内側要素番号6
　要素番号6と7を入れ替えました。12　⇔　18
　内側要素番号7
　要素番号7と8を入れ替えました。11　⇔　18
　内側要素番号8
　要素番号8と9を入れ替えました。10　⇔　18
　内側要素番号9
　要素番号9と10を入れ替えました。9　⇔　18
　内側要素番号10
　要素番号10と11を入れ替えました。8　⇔　18
　内側要素番号11
　要素番号11と12を入れ替えました。7　⇔　18
　内側要素番号12
　要素番号12と13を入れ替えました。6　⇔　18
　内側要素番号13
　要素番号13と14を入れ替えました。5　⇔　18
　内側要素番号14
外側要素番号3
　内側要素番号1
　要素番号1と2を入れ替えました。16　⇔　17
　内側要素番号2
　要素番号2と3を入れ替えました。15　⇔　17
　内側要素番号3
　要素番号3と4を入れ替えました。14　⇔　17
　内側要素番号4
　要素番号4と5を入れ替えました。13　⇔　17
　内側要素番号5
　要素番号5と6を入れ替えました。12　⇔　17
　内側要素番号6
　要素番号6と7を入れ替えました。11　⇔　17
　内側要素番号7
　要素番号7と8を入れ替えました。10　⇔　17
　内側要素番号8
　要素番号8と9を入れ替えました。9　⇔　17
　内側要素番号9
　要素番号9と10を入れ替えました。8　⇔　17
　内側要素番号10
　要素番号10と11を入れ替えました。7　⇔　17
　内側要素番号11
　要素番号11と12を入れ替えました。6　⇔　17
　内側要素番号12
　要素番号12と13を入れ替えました。5　⇔　17
　内側要素番号13
外側要素番号4
　内側要素番号1
　要素番号1と2を入れ替えました。15　⇔　16
　内側要素番号2
　要素番号2と3を入れ替えました。14　⇔　16
　内側要素番号3
　要素番号3と4を入れ替えました。13　⇔　16
　内側要素番号4
　要素番号4と5を入れ替えました。12　⇔　16
　内側要素番号5
　要素番号5と6を入れ替えました。11　⇔　16
　内側要素番号6
　要素番号6と7を入れ替えました。10　⇔　16
　内側要素番号7
　要素番号7と8を入れ替えました。9　⇔　16
　内側要素番号8
　要素番号8と9を入れ替えました。8　⇔　16
　内側要素番号9
　要素番号9と10を入れ替えました。7　⇔　16
　内側要素番号10
　要素番号10と11を入れ替えました。6　⇔　16
　内側要素番号11
　要素番号11と12を入れ替えました。5　⇔　16
　内側要素番号12
外側要素番号5
　内側要素番号1
　要素番号1と2を入れ替えました。14　⇔　15
　内側要素番号2
　要素番号2と3を入れ替えました。13　⇔　15
　内側要素番号3
　要素番号3と4を入れ替えました。12　⇔　15
　内側要素番号4
　要素番号4と5を入れ替えました。11　⇔　15
　内側要素番号5
　要素番号5と6を入れ替えました。10　⇔　15
　内側要素番号6
　要素番号6と7を入れ替えました。9　⇔　15
　内側要素番号7
　要素番号7と8を入れ替えました。8　⇔　15
　内側要素番号8
　要素番号8と9を入れ替えました。7　⇔　15
　内側要素番号9
　要素番号9と10を入れ替えました。6　⇔　15
　内側要素番号10
　要素番号10と11を入れ替えました。5　⇔　15
　内側要素番号11
外側要素番号6
　内側要素番号1
　要素番号1と2を入れ替えました。13　⇔　14
　内側要素番号2
　要素番号2と3を入れ替えました。12　⇔　14
　内側要素番号3
　要素番号3と4を入れ替えました。11　⇔　14
　内側要素番号4
　要素番号4と5を入れ替えました。10　⇔　14
　内側要素番号5
　要素番号5と6を入れ替えました。9　⇔　14
　内側要素番号6
　要素番号6と7を入れ替えました。8　⇔　14
　内側要素番号7
　要素番号7と8を入れ替えました。7　⇔　14
　内側要素番号8
　要素番号8と9を入れ替えました。6　⇔　14
　内側要素番号9
　要素番号9と10を入れ替えました。5　⇔　14
　内側要素番号10
外側要素番号7
　内側要素番号1
　要素番号1と2を入れ替えました。12　⇔　13
　内側要素番号2
　要素番号2と3を入れ替えました。11　⇔　13
　内側要素番号3
　要素番号3と4を入れ替えました。10　⇔　13
　内側要素番号4
　要素番号4と5を入れ替えました。9　⇔　13
　内側要素番号5
　要素番号5と6を入れ替えました。8　⇔　13
　内側要素番号6
　要素番号6と7を入れ替えました。7　⇔　13
　内側要素番号7
　要素番号7と8を入れ替えました。6　⇔　13
　内側要素番号8
　要素番号8と9を入れ替えました。5　⇔　13
　内側要素番号9
外側要素番号8
　内側要素番号1
　要素番号1と2を入れ替えました。11　⇔　12
　内側要素番号2
　要素番号2と3を入れ替えました。10　⇔　12
　内側要素番号3
　要素番号3と4を入れ替えました。9　⇔　12
　内側要素番号4
　要素番号4と5を入れ替えました。8　⇔　12
　内側要素番号5
　要素番号5と6を入れ替えました。7　⇔　12
　内側要素番号6
　要素番号6と7を入れ替えました。6　⇔　12
　内側要素番号7
　要素番号7と8を入れ替えました。5　⇔　12
　内側要素番号8
外側要素番号9
　内側要素番号1
　要素番号1と2を入れ替えました。10　⇔　11
　内側要素番号2
　要素番号2と3を入れ替えました。9　⇔　11
　内側要素番号3
　要素番号3と4を入れ替えました。8　⇔　11
　内側要素番号4
　要素番号4と5を入れ替えました。7　⇔　11
　内側要素番号5
　要素番号5と6を入れ替えました。6　⇔　11
　内側要素番号6
　要素番号6と7を入れ替えました。5　⇔　11
　内側要素番号7
外側要素番号10
　内側要素番号1
　要素番号1と2を入れ替えました。9　⇔　10
　内側要素番号2
　要素番号2と3を入れ替えました。8　⇔　10
　内側要素番号3
　要素番号3と4を入れ替えました。7　⇔　10
　内側要素番号4
　要素番号4と5を入れ替えました。6　⇔　10
　内側要素番号5
　要素番号5と6を入れ替えました。5　⇔　10
　内側要素番号6
外側要素番号11
　内側要素番号1
　要素番号1と2を入れ替えました。8　⇔　9
　内側要素番号2
　要素番号2と3を入れ替えました。7　⇔　9
　内側要素番号3
　要素番号3と4を入れ替えました。6　⇔　9
　内側要素番号4
　要素番号4と5を入れ替えました。5　⇔　9
　内側要素番号5
外側要素番号12
　内側要素番号1
　要素番号1と2を入れ替えました。7　⇔　8
　内側要素番号2
　要素番号2と3を入れ替えました。6　⇔　8
　内側要素番号3
　要素番号3と4を入れ替えました。5　⇔　8
　内側要素番号4
外側要素番号13
　内側要素番号1
　要素番号1と2を入れ替えました。6　⇔　7
　内側要素番号2
　要素番号2と3を入れ替えました。5　⇔　7
　内側要素番号3
外側要素番号14
　内側要素番号1
　要素番号1と2を入れ替えました。5　⇔　6
　内側要素番号2
外側要素番号15
　内側要素番号1
外側要素番号16

整列後　
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 5　 6　 7　 8　 9　10　11　12　13　14　15　16　17　18　19　
PS C:\developments\java20\remind8cj> 
```
</details>

**insertsort**
```powershell
PS C:\developments\java20\remind8cj> java -cp "C:\developments\vscode\mind8dispachjava\build" mind8dispacher.Main --reference-output "tests\fixtures\insertsort.mco"

整列前
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　19　18　17　16　15　14　13　12　11　10　 9　 8　 7　 6　 5　

1回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　18　19　17　16　15　14　13　12　11　10　 9　 8　 7　 6　 5　

2回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　17　18　19　16　15　14　13　12　11　10　 9　 8　 7　 6　 5　

3回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　16　17　18　19　15　14　13　12　11　10　 9　 8　 7　 6　 5　

4回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　15　16　17　18　19　14　13　12　11　10　 9　 8　 7　 6　 5　

5回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　14　15　16　17　18　19　13　12　11　10　 9　 8　 7　 6　 5　

6回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　13　14　15　16　17　18　19　12　11　10　 9　 8　 7　 6　 5　

7回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　12　13　14　15　16　17　18　19　11　10　 9　 8　 7　 6　 5　

8回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　11　12　13　14　15　16　17　18　19　10　 9　 8　 7　 6　 5　

9回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　10　11　12　13　14　15　16　17　18　19　 9　 8　 7　 6　 5　

10回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 9　10　11　12　13　14　15　16　17　18　19　 8　 7　 6　 5　

11回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 8　 9　10　11　12　13　14　15　16　17　18　19　 7　 6　 5　

12回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 7　 8　 9　10　11　12　13　14　15　16　17　18　19　 6　 5　

13回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 6　 7　 8　 9　10　11　12　13　14　15　16　17　18　19　 5　

14回目整列中
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 5　 6　 7　 8　 9　10　11　12　13　14　15　16　17　18　19　

整列後
要素番号　 1　 2　 3　 4　 5　 6　 7　 8　 9　10　11　12　13　14　15　
ボール数　 5　 6　 7　 8　 9　10　11　12　13　14　15　16　17　18　19　

PS C:\developments\java20\remind8cj>
```

# おわりに
以上です。いかがでしたでしょうか？C#による互換実装より対応範囲はまだ狭いのですが、Javaで実装された互換コンパイラが具現化できたことは感慨深いものがあります。


## Mind８互換コンパイラJava実装のライセンスの注意事項
Mindバージョン８（以下Mind８）は長らくフリーソフトとして公開されていましたが、Mindバージョン９（以下Mind９）からは基本機能は無償のままGUIライブラリと今後リリースされるいくつかのライブラリは有償オプションとなっています。また、それに伴いMind９のソースコードの扱いもライセンスが変更されています。本件はソースコードの扱いがMind８の契約条件に基づくもので、さらに著作権者の @killyさんの許諾のもとに進めております。
まだPoC／概念実証版の状態で詳しい準拠ライセンス未定ですが、基本的に無保証です。

# 使用AI
## GitHub Copilot
GitHub CopilotのPro+版。あおい実装[^7]と検証の主担当。スーパバイザとしてMicrosoft Copilotを使いGitHub CopilotのCodeAgent推論量を最小化するプロンプトをCopilotで生成しGitHub CopilotのCodeAgentで実行という工法？を採用していました。ただし、Pro+版移行でこの点はあまり気にしなくなっています。

[^1]: [Java仮想マシン (JVM) 上で走行する日本語プログラミング言語Mind８中間コード（Hello by mind8）](https://qiita.com/mylifewithviolin/items/62d7223140fd1c18d50e) - Qiita
[^2]: Mind7と9のWindowsGUIはTcl/Tkインタプリタで駆動されます。
[^3]: 演算子を被演算子の中間に記述する中置記法 1 + 2、前に記述する前置記法（ポーランド記法）+ 1 2、後に記述する後置記法（逆ポーランド記法）1 2 +がある。日本語は「１と ２を 足す」と通常表現されますので、これは後置記法となります。
[^4]: AIとつくる日本語プログラミング言語Aoi （あおい） - Qiita
[^5]: Microsoft Copilotで日本語トランスコンパイラ言語 Re:Mindをいじりたおす - Qiita
[^6]: Copilotが生成した日本語トランスコンパイラ言語 Re:MindのASTパーサが動作するまで - Qiita
[^7]:Copilotが生成した日本語トランスコンパイラ言語 Re:MindのC#コード生成が動作するまで - Qiita
