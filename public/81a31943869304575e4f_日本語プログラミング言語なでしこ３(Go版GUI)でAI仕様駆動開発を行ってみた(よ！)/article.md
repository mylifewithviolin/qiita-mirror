# はじめに
日本語プログラミング言語なでしこ３のGo言語版が正式にリリースされたので、さっそく動かしてみましたシリーズです。本記事ではなでしこユーザー@snowdrops89さんの超傑作[なでしこ20周年を祝って花火を打ち上げるよ！](https://qiita.com/snowdrops89/items/afc583c323046e63ece1)をなでしこ３(Go版)で再現させようとする試みで、時間がないのでAI仕様駆動開発してみたというお話です。

文字花火の原型は上記のなでしこv3(Node.js版）ではなくC#で実装したものです。文字花火の処理概要（仕様）はC#実装版からリバース生成しました。

# なでしこ３(Go版)のインストール
お手数ですが詳しくは[こちらの記事](https://qiita.com/mylifewithviolin/items/2a67a4fd44b997a2bc89)をご参照ください。

## なでしこ３(Go版)のgitレポジトリのローカルクローン
お手数ですが詳しくは[こちらの記事](https://qiita.com/mylifewithviolin/items/d3ec3f892b6fae4bf8f9)をご参照ください。
レポジトリの状態はこのときのもので、さらにローカルクローンには「実経過時間ミリ秒」という単語が追加された状態です。

## 作業フォルダとファイル配置

この実装の作業フォルダは `C:\developments\vscode\gonako` とし、ランタイム本体の開発リポジトリ `C:\nadesiko3\nadesiko3go` とは役割を分けています。

```text
C:\developments\vscode\gonako\
├── docs\firework実装方針案.md
├── cs\                         C#の参照実装
├── firework\                   アプリケーション側のなでしこソースと専用リソース
└── runtime-diff\               Go版ランタイムに加えた変更の確認用コピー
    └── internal\...            ランタイムリポジトリ内と同じ相対パス
```
 Go版には `キャンバス作成`、DOM要素・属性・スタイル操作などのGUI命令がある一方、現状のその `キャンバス作成` はWebViewにcanvas要素を作るところまでで、2Dコンテキストを取得して円や文字を描く命令はない模様。このため「実経過時間ミリ秒」の追加時と同様にgitレポジトリのローカルクローン側にも修正追加がありますが、今回その差分はruntime-diffにミラーリングします。


## csフォルダ
csフォルダに文字花火の処理概要（仕様）のmdと参考実装のC#のソースコードを格納してあります。

```cmd
C:\developments\vscode\gonako>>dir cs\
2026/08/09  12:05            11,451 FireWork.cs
2026/08/09  12:21             3,560 FireWorkForm.cs
2026/08/08  21:25             1,067 Program.cs
2025/01/12  01:24               425 WinFormsApp.csproj
2026/08/09  11:53             4,255 処理概要.md
```

# 実装方針案
**docs\firework実装方針案.md** 一部抜粋
```md
# 打ち上げ花火アニメーションの実装方針案

## 目的
C# の `Firework`、`FireworkTextEffect`、`FireWorkForm` が行う打ち上げ・破裂・粒子の
減衰・文字の粒子化を、なでしこGo版の画面で再現する。実行形態は `gonako-gui` の
ウィンドウ実行とし、CUIだけでの実行やGoソース生成バックエンドでのビルドは対象外とする。

## 先に確認しておく制約
既存のなでしこ命令だけで描画まで完結できるとは見込まず、**なでしこソースをアニメーション
の状態・計算の主担当にし、Go版GUIに小さなCanvas描画ブリッジを追加する**方針を推奨する。
既存のWebView/GUI連携を使い、C#のWinForms全体を移植するのではなく、Canvas 2Dの描画と
文字点群取得に必要な範囲に絞る。

## 機能の分担
```

機能分担表はmdソースの状態では読みづらいのでQiitaでレンダリングします。

| 層 | 担当 |
|---|---|
| なでしこソース | 花火・粒子の状態、乱数による初期値、座標・速度・寿命・透明度の更新、打ち上げタイミング、描画用データの組み立て |
| gonako-gui / WebView連携 | canvasの生成、画面クリアと粒子の描画、文字点群要求への応答。描画操作は既存の非同期ポーリング経路で反映 |
| Canvas描画ブリッジ（追加が必要） | 粒子円の一括描画と、指定文字列の幅・アルファ点群を取得する命令 |

```md
描画命令は粒子ごとにWebViewとの往復を行わず、1フレーム分の粒子配列をまとめて渡す。
既存GUIのイベント実行経路に載せ、UIスレッドをブロックしないこと。フレームループはGUI実行
プロセス内で動かし、ウィンドウ終了時に画面操作の待ちやコールバックが残らないようにする。
```

# 使用AI
## GitHub Copilot
GitHub CopilotのPro+版。
### プロンプト１
docs\firework実装方針案.md
を実行して区切りの都度
docs\firework実装完了レポート.md
に出力してください。
なるべく中断せず最終まで実行してください。
レポートは各区切り毎に出力のこと。
#### 生成レスポンス１
実装を完了し、ランタイム側の変更11ファイルを runtime-diff にコピーして、正本との一致を確認しました。
花火アプリ：firework.nako3
方針書：firework実装方針案.md
区切りごとの完了レポート：firework実装完了レポート.md
Nadesikoソースのコンパイル確認、関連するVM・コンパイラー・パーサーのGoテスト、JavaScript構文確認は成功しました。一方、環境が CGO_ENABLED=0 のためWebViewを含むランタイムテストと実画面での表示確認はできず、その制約をレポートに記載しています。

# GCCのインストール
>環境が CGO_ENABLED=0 のためWebViewを含むランタイムテストと実画面での表示確認はできず、その制約をレポートに記載しています。

実行してみたところgccでのリビルドが実行されていないことが原因の事象が発覚したので、だいぶ前にアンインストールしたgccをなでしこGo版で適合するバージョンで再インストールしました。

```pwsh
PS C:\nadesiko3\nadesiko3go> winget install --id MSYS2.MSYS2 --exact                                      
見つかりました MSYS2 Installer [MSYS2.MSYS2] バージョン 20260927
ダウンロード中 https://github.com/msys2/msys2-installer/releases/download/2026-09-27/msys2-x86_64-20260927.exe
  ██████████████████████████████  81.1 MB / 81.1 MB
インストーラーハッシュが正常に検証されました
パッケージのインストールを開始しています...
インストールが完了しました
```
```pwsh
PS C:\nadesiko3\nadesiko3go> C:\msys64\usr\bin\bash.exe -lc "pacman -S --needed mingw-w64-ucrt-x86_64-gcc"

mingw-w64-ucrt-x86_64-gcc の提案パッケージ
    mingw-w64-ucrt-x86_64-libatomic [インストール済み]
    mingw-w64-ucrt-x86_64-libgomp: OpenMP
    mingw-w64-ucrt-x86_64-libquadmath: Quad Math [インストール済み]
```

```pwsh
PS C:\nadesiko3\nadesiko3go> $env:Path = "C:\msys64\ucrt64\bin;$env:Path"
PS C:\nadesiko3\nadesiko3go> $env:CGO_ENABLED = "1"
PS C:\nadesiko3\nadesiko3go> gcc --version
gcc.exe (Rev4, Built by MSYS2 project) 16.2.0
Copyright (C) 2026 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

### プロンプト２
docs\firework実装不具合修正案.md
を実行して区切りの都度
docs\firework実装不具合修正完了レポート.md
に出力してください。
なるべく中断せず最終まで実行してください。
レポートは各区切り毎に出力のこと。
#### 生成レスポンス２
黒画面の原因だったループ条件を修正しました。WebViewで1分間の描画継続と関連テストの成功を確認しています。
不具合修正完了レポートに結果を記録しました。

# 実装結果
**docs\firework実装不具合修正完了レポート.md**一部抜粋
```md
# 打ち上げ花火 不具合修正完了レポート
## 区切り4: GUI再検証・差分コピー — 完了

- Windows WebViewを用いた自動検証で、修正済みの実アプリを約1分間実行した。文字点群
　1,952点の取得、445フレームの描画操作、最大4,449個の粒子、終了直前までの描画、および
 エラー表示が空であることを確認した。
- GUI・Canvas関連の対象Goテストは成功した。ランタイム変更と関連テスト・文書を
 `runtime-diff\` に同期し、13ファイルすべてが正本とバイト一致することを確認した。
 一時診断ファイルは削除済み。
```
## お題のソースコード
変数名はなるべく日本語名でねと注意すればもう少し日本字が増えたかもしれません。グラフィックス系は中間変数が多いので、それが英字だとあまりなでしこっぽくない印象になりますが、日本語の制御構文が際立ってわたしの中ではこれはこれで読みやすい印象です。

<details><summary>firework\firework.nako3</summary>

```text:firework\firework.nako3
SCREEN_WIDTH=1200
SCREEN_HEIGHT=600
RELEASE_MESSAGE=「祝！日本語プログラミング言語なでしこGo版リリース！」
PALETTE=["orange","crimson","gold","deepskyblue","limegreen","fuchsia"]
TEXT_PALETTE=["gold","crimson","orange","deepskyblue"]

{"サイズ":[1220,660],"位置":"中央","タイトル":"Firework Display"}で母艦のウィンドウ変更
CANVAS=[SCREEN_WIDTH,SCREEN_HEIGHT]のキャンバス作成
CANVASに{"position":"fixed","left":"0","top":"0","width":"1200px","height":"600px","margin":"0","display":"block","backgroundColor":"black"}をDOMスタイル一括設定

newParticle=関数(x,y,vx,vy,size,color,alpha,life,maxLife)
    particle={"X":x,"Y":y,"速度X":vx,"速度Y":vy,"サイズ":size,"色":color,"透明度":alpha,"寿命":life,"最大寿命":maxLife}
    particleで戻る
ここまで

newFirework=関数(x,targetY,height)
    safeTargetY=targetY
    もし、safeTargetY<80ならば
        safeTargetY=80
    ここまで
    firework={"X":x,"Y":height,"目標Y":safeTargetY,"上昇速度":8+乱数(5),"活動中":はい,"爆発済":いいえ,"寿命":0,"最大寿命":0,"粒子一覧":[]}
    fireworkで戻る
ここまで

explode=関数(firework)
    firework["爆発済"]=はい
    firework["寿命"]=22
    firework["最大寿命"]=22
    particles=[]
    sparkCount=120+乱数(60)
    radius=70+乱数(40)
    radiusHalf=(radius/2)を整数変換
    i=0
    i<sparkCountの間
        angle=6.283185307179586*i/sparkCount
        speed=4+乱数(8)
        vx=(COS(angle)*speed)を整数変換
        vy=(SIN(angle)*speed)を整数変換
        size=3+乱数(4)
        color=PALETTE[乱数(6)]
        life=18+乱数(10)
        particle=newParticle(firework["X"],firework["Y"],vx,vy,size,color,255,life,24)
        particles[particlesの配列要素数]=particle
        i=i+1
    ここまで

    i=0
    i<24の間
        angle=6.283185307179586*i/24
        radiusOffset=20+乱数(radiusHalf-20)
        boost=6+乱数(4)
        vx=(COS(angle)*(radiusOffset+boost))を整数変換
        vy=(SIN(angle)*(radiusOffset+boost))を整数変換
        size=2+乱数(3)
        color=PALETTE[乱数(6)]
        life=16+乱数(10)
        particle=newParticle(firework["X"],firework["Y"],vx,vy,size,color,255,life,24)
        particles[particlesの配列要素数]=particle
        i=i+1
    ここまで
    firework["粒子一覧"]=particles
ここまで

updateFirework=関数(firework)
    もし、firework["活動中"]ならば
        もし、firework["爆発済"]ならば
            particles=firework["粒子一覧"]
            updated=[]
            i=0
            i<(particlesの配列要素数)の間
                particle=particles[i]
                particle["X"]=particle["X"]+particle["速度X"]
                particle["Y"]=particle["Y"]+particle["速度Y"]
                particle["速度Y"]=particle["速度Y"]+1
                life=particle["寿命"]-1
                particle["寿命"]=life
                alpha=(life*255/particle["最大寿命"])を整数変換
                もし、alpha<0ならば
                    alpha=0
                ここまで
                もし、alpha>255ならば
                    alpha=255
                ここまで
                particle["透明度"]=alpha
                もし、life>0ならば
                    updated[updatedの配列要素数]=particle
                ここまで
                i=i+1
            ここまで
            firework["粒子一覧"]=updated
            life=firework["寿命"]-1
            firework["寿命"]=life
            もし、life<=0ならば
                firework["活動中"]=いいえ
            ここまで
            もし、(updatedの配列要素数)=0ならば
                firework["活動中"]=いいえ
            ここまで
        違えば
            y=firework["Y"]-firework["上昇速度"]
            もし、y<=firework["目標Y"]ならば
                y=firework["目標Y"]
                firework["Y"]=y
                explode(firework)
            違えば
                firework["Y"]=y
            ここまで
        ここまで
    ここまで
ここまで

triggerText=関数(textEffect,mask,burstY)
    particles=[]
    maskWidth=mask[0]
    points=mask[1]
    halfWidth=(maskWidth/2)を整数変換
    x=SCREEN_WIDTH/2-halfWidth
    もし、x<20ならば
        x=20
    ここまで
    y=burstY-80
    もし、y<60ならば
        y=60
    ここまで
    i=0
    i<(pointsの配列要素数)の間
        point=points[i]
        vx=-4+乱数(9)
        vy=2+乱数(6)
        size=1+乱数(3)
        color=TEXT_PALETTE[乱数(4)]
        life=16+乱数(8)
        particle=newParticle(x+point[0]-20,y+point[1]-20,vx,vy,size,color,220,life,24)
        particles[particlesの配列要素数]=particle
        i=i+1
    ここまで
    textEffect["X"]=x
    textEffect["Y"]=y
    textEffect["寿命"]=20
    textEffect["最大寿命"]=20
    textEffect["粒子一覧"]=particles
    textEffect["保持開始"]=-1
    textEffect["活動中"]=はい
ここまで

updateText=関数(textEffect)
    もし、textEffect["活動中"]ならば
        holdStart=textEffect["保持開始"]
        もし、holdStart<0ならば
            0で戻る
        ここまで
        now=実経過時間ミリ秒
        もし、now-holdStart<2000ならば
            0で戻る
        ここまで
        particles=textEffect["粒子一覧"]
        updated=[]
        i=0
        i<(particlesの配列要素数)の間
            particle=particles[i]
            particle["X"]=particle["X"]+particle["速度X"]
            particle["Y"]=particle["Y"]+particle["速度Y"]
            vx=particle["速度X"]
            もし、vx>0ならば
                vx=vx-1
            違えば
                vx=vx+1
            ここまで
            particle["速度X"]=vx
            particle["速度Y"]=particle["速度Y"]+1
            life=particle["寿命"]-1
            particle["寿命"]=life
            alpha=(life*220/particle["最大寿命"])を整数変換
            もし、alpha<0ならば
                alpha=0
            ここまで
            もし、alpha>255ならば
                alpha=255
            ここまで
            particle["透明度"]=alpha
            もし、life>0ならば
                updated[updatedの配列要素数]=particle
            ここまで
            i=i+1
        ここまで
        textEffect["粒子一覧"]=updated
        life=textEffect["寿命"]-1
        textEffect["寿命"]=life
        もし、life<=0ならば
            textEffect["活動中"]=いいえ
        ここまで
        もし、(updatedの配列要素数)=0ならば
            textEffect["活動中"]=いいえ
        ここまで
    ここまで
ここまで

renderFrame=関数(fireworks,textEffect,canvas)
    drawParticles=[]
    i=0
    i<(fireworksの配列要素数)の間
        firework=fireworks[i]
        もし、firework["活動中"]ならば
            もし、firework["爆発済"]ならば
                particles=firework["粒子一覧"]
                j=0
                j<(particlesの配列要素数)の間
                    particle=particles[j]
                    drawParticles[drawParticlesの配列要素数]=[particle["X"],particle["Y"],particle["サイズ"],particle["色"],particle["透明度"]]
                    j=j+1
                ここまで
            違えば
                drawParticles[drawParticlesの配列要素数]=[firework["X"]-2,firework["Y"]+4,4,"white",120]
                drawParticles[drawParticlesの配列要素数]=[firework["X"]-3,firework["Y"]-3,6,"white",255]
            ここまで
        ここまで
        i=i+1
    ここまで

    もし、textEffect["活動中"]ならば
        particles=textEffect["粒子一覧"]
        i=0
        i<(particlesの配列要素数)の間
            particle=particles[i]
            drawParticles[drawParticlesの配列要素数]=[particle["X"],particle["Y"],particle["サイズ"],particle["色"],particle["透明度"]]
            もし、particle["透明度"]>40ならば
                trailSize=particle["サイズ"]+2
                halfSize=(particle["サイズ"]/2)を整数変換
                trailAlpha=(particle["透明度"]/3)を整数変換
                drawParticles[drawParticlesの配列要素数]=[particle["X"]-halfSize,particle["Y"]-halfSize,trailSize,"white",trailAlpha]
            ここまで
            i=i+1
        ここまで
    ここまで
    drawParticlesをcanvasにキャンバス粒子描画
    もし、textEffect["活動中"]ならば
        もし、textEffect["保持開始"]<0ならば
            textEffect["保持開始"]=実経過時間ミリ秒
        ここまで
    ここまで
ここまで

fireworks=[]
i=0
i<4の間
    fireworks[i]=newFirework(0,0,SCREEN_HEIGHT)
    i=i+1
ここまで
textEffect={"活動中":いいえ,"X":0,"Y":0,"寿命":0,"最大寿命":0,"保持開始":-1,"粒子一覧":[]}
mask=RELEASE_MESSAGEを[1600,220,"bold 32px 'Yu Gothic UI'"]でキャンバス文字点群取得
frameCount=0

1の間
    0.03秒待つ
    frameCount=frameCount+1
    i=0
    i<(fireworksの配列要素数)の間
        firework=fireworks[i]
        もし、firework["活動中"]=いいえならば
            offset=i*110
            cycle=(frameCount+offset)%360
            もし、cycle=0ならば
                x=180+(i*250)
                もし、i%2=0ならば
                    x=x+80
                違えば
                    x=x-40
                ここまで
                targetY=130+(i*40)
                fireworks[i]=newFirework(x,targetY,SCREEN_HEIGHT)
            ここまで
        違えば
            updateFirework(firework)
            もし、firework["活動中"]=いいえならば
                もし、textEffect["活動中"]=いいえならば
                    triggerText(textEffect,mask,firework["Y"])
                ここまで
            ここまで
        ここまで
        i=i+1
    ここまで
    updateText(textEffect)
    renderFrame(fireworks,textEffect,CANVAS)
ここまで

```

</details>

このソースコードは修正されたランタイム依存です。純正ランタイムでは動作しません。

```cmd
C:\developments\vscode\gonako\runtime-diff>tree /f
C:.
├─cmd
│  └─gonako-gui
│      │  bundled.go
│      │  bundled_test.go
│      │  gui_session.go
│      │  gui_session_test.go
│      │  window_run.go
│      └─ui
│          └─bundled
│                  app.css
│                  app.js
├─docs
│      gonako-gui.md
├─internal
│  └─guilib
│          guilib.go
│          guilib_test.go
│          screen.go
└─manual
    └─gonako
            キャンバス文字点群取得.txt
            キャンバス粒子描画.txt
```

## 実行のご様子

レポジトリのローカルクローンに移動してなでしこGo版エディタを起動します。
```pwsh
PS C:\nadesiko3\nadesiko3go> Set-Location C:\nadesiko3\nadesiko3go
PS C:\nadesiko3\nadesiko3go> go run .\cmd\gonako-gui C:\developments\vscode\gonako\firework\firework.nako3
```

実行の種類を「ウィンドウ(GUI)」にして実行します。
なでしこGo版エディタはじめて起動しました:relaxed:
![nadesikoeditor.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3118036/004b567c-00f5-40fa-882e-c7d829675b93.jpeg)

粗削りながらAIが自動生成したソースによる実行状態です。:joy:
![nadegofire.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3118036/b8d1f8d1-e83b-4334-92dd-c0168bc25086.gif)




# おわりに
以上です。いかがでしたでしょうか？なにかの参考になれば幸いです。



# 参考情報
これまでの　**なでしこ３(Go版)「してみた」**　シリーズ

[日本語プログラミング言語なでしこv1のソースをなでしこ３(Go版)で動くように修正してみた](https://qiita.com/mylifewithviolin/items/2865dfc407bdf4feb0fa)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)に「実経過時間ミリ秒」という単語をGitHubCopilotで追加してみた](https://qiita.com/mylifewithviolin/items/257a774a14d9e99499b0)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)がトランスコンパイルしたGoソースをGoでビルドしてみた](https://qiita.com/mylifewithviolin/items/d3ec3f892b6fae4bf8f9)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)でGoソースにトランスコンパイルしてみた](https://qiita.com/mylifewithviolin/items/e13c206648f232796c6c)  - Qiita

[日本語プログラミング言語なでしこ３(Go版)をVSCodeのターミナルからインストールしてみた](https://qiita.com/mylifewithviolin/items/2a67a4fd44b997a2bc89)  - Qiita
