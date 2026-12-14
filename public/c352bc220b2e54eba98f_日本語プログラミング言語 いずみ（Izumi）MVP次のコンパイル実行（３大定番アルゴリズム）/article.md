# はじめに
日本語プログラミング言語あおい（Aoi）のMVP実装完了を受けて、日本語プログラミング言語 いずみ（Izumi）の開発を急いでおります。この参照実装は[オープンな設計言語仕様 日本語プログラミング言語 いずみ（Izumi）2026 Lv1.1](https://qiita.com/mylifewithviolin/items/0fe05e162f9d46b1042f)で規定したMVPの範疇のものです。今回３大定番アルゴリズムのコンパイル実行の結果をご紹介いたします。


# 日本語プログラミング言語いずみ（Izumi）とは
いずみ（Izumi）はシステムエンジニアなどソースコードを直接生産しない職種の方々が、自ら考案したロジックをコンパイル検証するためのコンソールアプリベースのコンパイラ言語となります。

制御構文の開始シンボルとして、◇、〇、・、□などの全角記号を用い、箇条書きされた日本文としての体裁を[日本語プログラミング言語あおい三姉妹](
https://qiita.com/mylifewithviolin/items/9749c4942748b3a743d6)で共有しています。

ターゲット言語実行系のライブラリは基本的にサポートせず、あくまでロジックの検証用にコンソール出力の実行コードを生成するものとなります。ただし、近い将来データベース照会言語は一般的なSQL文記述で実行可能な状態をサポートする予定です。（このバージョンでの言及はありません。）

# この記事の状態のMVPコンパイラがコンパイルできるソースコードのレベル
あおいのMVPは配列は拡張対象として実装されたのですが、いずみのMVPは配列が対象外となっておりますので、その点複数変数に書き換えています。

**バイナリサーチサンプル**
定番アルゴリズムのバイナリサーチを記述したサンプルコードです。
```izumi:binarysearch.izm
▽main()
    ・整数 要素0 = 1
    ・整数 要素1 = 4
    ・整数 要素2 = 6
    ・整数 要素3 = 9
    ・整数 要素4 = 13
    ・整数 要素5 = 15
    ・整数 探す値 = 4
    ・整数 該当インデックス = 二分探索する(要素0, 要素1, 要素2, 要素3, 要素4, 要素5, 探す値)
    ◇該当インデックス >= 0 の場合
        □コンソール.一行表示する(該当インデックス)
    ◇他に
        □コンソール.一行表示する("該当なし")
    ◇ここまで
△

▽整数 要素を取得する(整数 位置, 整数 値0, 整数 値1, 整数 値2, 整数 値3, 整数 値4, 整数 値5)
    ◇位置 == 0 の場合
        □値0 を 返す
    ◇他に 位置 == 1 の場合
        □値1 を 返す
    ◇他に 位置 == 2 の場合
        □値2 を 返す
    ◇他に 位置 == 3 の場合
        □値3 を 返す
    ◇他に 位置 == 4 の場合
        □値4 を 返す
    ◇他に
        □値5 を 返す
    ◇ここまで
△

▽整数 二分探索する(整数 値0, 整数 値1, 整数 値2, 整数 値3, 整数 値4, 整数 値5, 整数 探す値)
    ・整数 左端 = 0
    ・整数 右端 = 5
    〇左端 <= 右端 の間は
        ・整数 中央 = (左端 + 右端) / 2
        ・整数 中央の値 = 要素を取得する(中央, 値0, 値1, 値2, 値3, 値4, 値5)
        ◇中央の値 == 探す値 の場合
            □中央 を 返す
        ◇ここまで
        ◇中央の値 < 探す値 の場合
            □左端 = 中央 + 1
        ◇他に
            □右端 = 中央 - 1
        ◇ここまで
    〇ここまで
    □-1を 返す
△
```
**バブルソートサンプル**
定番アルゴリズムのバブルソートを記述したサンプルコードです。

<details><summary>bubblesort.izm</summary>

```mind:bubblesort.izm
▽main()
    ・整数 要素0 = 15
    ・整数 要素1 = 13
    ・整数 要素2 = 9
    ・整数 要素3 = 6
    ・整数 要素4 = 4
    ・整数 要素5 = 1
    ・整数 外側 = 0
    〇外側 < 6 の間は
        ・整数 内側 = 0
        〇内側 < 6 - 外側 - 1 の間は
            ・整数 左の値 = 要素を取得する(内側, 要素0, 要素1, 要素2, 要素3, 要素4, 要素5)
            ・整数 右の値 = 要素を取得する(内側 + 1, 要素0, 要素1, 要素2, 要素3, 要素4, 要素5)
            ◇左の値 > 右の値 の場合
                ◇内側 == 0 の場合
                    □要素0 = 右の値
                    □要素1 = 左の値
                ◇他に 内側 == 1 の場合
                    □要素1 = 右の値
                    □要素2 = 左の値
                ◇他に 内側 == 2 の場合
                    □要素2 = 右の値
                    □要素3 = 左の値
                ◇他に 内側 == 3 の場合
                    □要素3 = 右の値
                    □要素4 = 左の値
                ◇他に
                    □要素4 = 右の値
                    □要素5 = 左の値
                ◇ここまで
            ◇ここまで
            □内側 = 内側 + 1
        〇ここまで
        □外側 = 外側 + 1
    〇ここまで
    ・整数 位置 = 0
    〇位置 < 6 の間は
        □コンソール.一行表示する(要素を取得する(位置, 要素0, 要素1, 要素2, 要素3, 要素4, 要素5))
        □位置 = 位置 + 1
    〇ここまで
△

▽整数 要素を取得する(整数 位置, 整数 値0, 整数 値1, 整数 値2, 整数 値3, 整数 値4, 整数 値5)
    ◇位置 == 0 の場合
        □値0 を 返す
    ◇他に 位置 == 1 の場合
        □値1 を 返す
    ◇他に 位置 == 2 の場合
        □値2 を 返す
    ◇他に 位置 == 3 の場合
        □値3 を 返す
    ◇他に 位置 == 4 の場合
        □値4 を 返す
    ◇他に
        □値5 を 返す
    ◇ここまで
△

```
このバージョンではエントリポイントのメインが英字のままですが、これは近いうちに解消いたします。

</details>

**リニアサーチサンプル**
定番アルゴリズムのリニアサーチを記述したサンプルコードです。
```mind:linearsearch.izm
▽main()
    ・整数 要素0 = 15
    ・整数 要素1 = 13
    ・整数 要素2 = 9
    ・整数 要素3 = 6
    ・整数 要素4 = 4
    ・整数 要素5 = 1
    ・整数 探す値 = 4
    ・整数 該当インデックス = 線形探索する(要素0, 要素1, 要素2, 要素3, 要素4, 要素5, 探す値)
    ◇該当インデックス >= 0 の場合
        □コンソール.一行表示する(該当インデックス)
    ◇他に
        □コンソール.一行表示する("該当なし")
    ◇ここまで
△

▽整数 要素を取得する(整数 位置, 整数 値0, 整数 値1, 整数 値2, 整数 値3, 整数 値4, 整数 値5)
    ◇位置 == 0 の場合
        □値0 を 返す
    ◇他に 位置 == 1 の場合
        □値1 を 返す
    ◇他に 位置 == 2 の場合
        □値2 を 返す
    ◇他に 位置 == 3 の場合
        □値3 を 返す
    ◇他に 位置 == 4 の場合
        □値4 を 返す
    ◇他に
        □値5 を 返す
    ◇ここまで
△

▽整数 線形探索する(整数 値0, 整数 値1, 整数 値2, 整数 値3, 整数 値4, 整数 値5, 整数 探す値)
    ・整数 インデックス = 0
    〇インデックス < 6 の間は
        ◇要素を取得する(インデックス, 値0, 値1, 値2, 値3, 値4, 値5) == 探す値 の場合
            □インデックス を 返す
        ◇ここまで
        □インデックス = インデックス + 1
    〇ここまで
    □-1を 返す
△

```

### 各ソースコードのコンパイル・実行コマンドライン
**バイナリサーチサンプル**
```pwsh
& 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\binarysearch.izm' '.\algorithm\bin\binarysearch'
if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\binarysearch.exe' }
```
**バブルソートサンプル**
```pwsh
& 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\bubblesort.izm' '.\algorithm\bin\bubblesort'
if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\bubblesort.exe' }
```
**リニアサーチサンプル**
```pwsh
& 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\linearsearch.izm' '.\algorithm\bin\linearsearch'
if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\linearsearch.exe' }
```
### 各ソースコードのコンパイル・実行結果
**バイナリサーチサンプル**
```pwsh
PS C:\developments\vscode\izumi> & 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\binarysearch.izm' '.\algorithm\bin\binarysearch'
PS C:\developments\vscode\izumi> if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\binarysearch.exe' }
1
PS C:\developments\vscode\izumi> 
```
**バブルソートサンプル**
```pwsh
PS C:\developments\vscode\izumi> & 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\bubblesort.izm' '.\algorithm\bin\bubblesort' 
PS C:\developments\vscode\izumi> if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\bubblesort.exe' }
1
4
6
9
13
15
PS C:\developments\vscode\izumi> 
```
**線形探索サンプル**
```pwsh
PS C:\developments\vscode\izumi> & 'C:\developments\cs14\aoi\artifacts\publish\izumi\izumi.exe' '.\algorithm\linearsearch.izm' '.\algorithm\bin\linearsearch'
PS C:\developments\vscode\izumi> if ($LASTEXITCODE -eq 0) { & '.\algorithm\bin\linearsearch.exe' }
4
PS C:\developments\vscode\izumi> 
```
### コンパイル生成されたexeファイル

```cmd
C:\developments\vscode\izumi\algorithm\bin>dir

2026/12/14  00:08             2,560 binarysearch.dll
2026/12/14  00:08           160,768 binarysearch.exe
2026/12/14  00:08               184 binarysearch.runtimeconfig.json
2026/12/14  00:09             2,560 bubblesort.dll
2026/12/14  00:09           160,768 bubblesort.exe
2026/12/14  00:09               184 bubblesort.runtimeconfig.json
2026/12/14  00:09             2,560 linearsearch.dll
2026/12/14  00:09           160,768 linearsearch.exe
2026/12/14  00:09               184 linearsearch.runtimeconfig.json
              9 個のファイル             490,536 バイト
```


# おわりに
以上です。いかがでしたでしょうか？何かの参考になれば幸いです。引き続き実装を続けてまいります。
