# はじめに
C#のWindowsFormアプリケーションプロジェクトをVisual Studio Codeでデバッグ実行できるようにするための備忘録です。[前回の記事](https://qiita.com/mylifewithviolin/items/02533f09badbc4ef0558)でWindowsFormに雪（っぽいの）を降らしてみることができましたので、今回はWindowsFormに文字花火（っぽいの）を打ち上げてみます。前回は手書きコーディングでしたが、今回はAIバイブコーディングです。


VSCodeや.NETCore、C#とそのVSCodeエクステンションはコンソールアプリケーションがデバッグ実行できる程度には用意されていることを前提とします。

# 使用AI
## GitHub Copilot
GitHub CopilotのFree版。スーパバイザとしてMicrosoft Copilotを使いGitHub CopilotのCodeAgent推論量を最小化するプロンプトをCopilotで生成しGitHub CopilotのCodeAgentで実行という工法？を採用していました。ただし、この実装をしていたときはFree版でしたが、その後Pro+版移行でこの点はあまり気にしなくなっています。

# C# Windowsフォームアプリケーションプロジェクトの作成
たいへんお手数ですが、[こちらの記事](https://qiita.com/mylifewithviolin/items/b526928ce01df7d2104d)をご参照ください。



# どうやって打ち上げるの？
今回はGitHub Copilotにお任せです。
### プロンプト１
>SnowFallを花火みたいにできますか？
#### 生成レスポンス１
>はい、花火みたいな演出に変更しました。
変更内容
上へ飛び上がるように動く粒子に変更
画面上部で爆発して、カラフルなスパークが広がるように調整
ちらつきや見栄えを少し良くするため、光のような描画にしました

ここからバイブコーディングの長いやりとりが続きました。
普通の花火っぽいのができてきた後に文字花火をリクエストしました。

### プロンプト（最後のころ）
>文字列が爆発する前に数秒ディレイしてください。また下方に散らせてください。粒子をさらに細かく。
#### 生成レスポンス（最後のころ）
>対応しました。
>変更内容
文字が爆発する前に約 3 秒ほど待機するようにしました
爆発後は粒子が下方向へ散るように変更しました
粒子をさらに細かくして、より繊細なスパーク感にしました

**docs\処理概要.md** 一部抜粋
このときは、事前に処理概要をまとめるのではなく、細かくやりとりしてイメージに近い実装を実現した後に、ソースコードから処理概要をリバース生成してもらいました。

```md
打ち上げ → 爆発 → 粒子の拡散と減衰 → 描画」という花火アニメーションの
完全なライフサイクルを C# で実装している

## Firework クラス（通常の花火）

### 1. **打ち上げフェーズ**
- 初期位置は画面下（`Y = height`）。
- 目標高度 `TargetY` に向けて上昇（`Y -= VelocityY`）。
- 目標高度に達すると **爆発処理 `Explode()`** を実行。

### 2. **爆発フェーズ（粒子生成）**
`Explode()` 内で以下を行う：

#### ● メインの火花粒子（120?180個）
- 360度に均等配置（角度 = 2π * i / sparkCount）
- ランダム速度（4?12）
- ランダムサイズ（3?7）
- ランダム色（6色のパレット）
- ライフ（18?28）
- α値（透明度）255

#### ● 外周の強調粒子（24個）
- 半径方向に強めの速度を付与
- サイズは小さめ（2?5）
- ライフ（16?26）

### 3. **拡散フェーズ（Update）**
各粒子に対して：

- 位置更新  
  `p.X += p.VelocityX`  
  `p.Y += p.VelocityY`
- 重力効果  
  `p.VelocityY += 1`
- ライフ減少  
  `p.Life--`
- α値計算（ライフに応じてフェードアウト）
- ライフが尽きた粒子は削除

花火全体のライフも減少し、粒子がなくなると `IsActive = false`。

### 4. **描画フェーズ（Draw）**
- 打ち上げ中は白い光点（本体）＋薄い尾を描画。
- 爆発後は粒子をそれぞれ円として描画（透明度付き）。

## FireworkTextEffect クラス（文字を花火として散らす効果）

### 1. **Trigger() で文字を粒子化**
- 1600×220 のビットマップに文字を描画。
- 2px 間隔で走査し、文字のピクセル（α > 20）だけ粒子化。
- 粒子の初期位置は文字の描画位置に対応。
- 粒子の初期速度はランダム（左右 ±4、下方向 2?8）。
- 色は Gold / Crimson / Orange / DeepSkyBlue のいずれか。
```


```mermaid
flowchart TD

A[Firework 初期化<br>位置X, Y=画面下<br>TargetY設定<br>VelocityY設定] --> B{Update}

B -->|未爆発| C[上昇処理<br>Y -= VelocityY]
C -->|Y <= TargetY| D[Explode<br>粒子生成]
C -->|まだ上昇| B

B -->|爆発後| E[粒子更新ループ]
E --> F[粒子位置更新<br>X+=vx, Y+=vy]
F --> G[重力適用<br>vy+=1]
G --> H[Life-- / Alpha計算]
H --> I{Life<=0?}
I -->|Yes| J[粒子削除]
I -->|No| B

B --> K{花火Life<=0 または 粒子0?}
K -->|Yes| L[IsActive=false]
K -->|No| B

D --> B

%% 描画
M[Draw] --> N{未爆発?}
N -->|Yes| O[打ち上げ光点描画]
N -->|No| P[粒子描画]
```
## 生成されたソースコードファイル

```md
C:\developments\vscode\FormsApp>dir

2025/01/12  01:21                85 .editorconfig
2026/08/08  19:12    <DIR>          .vscode
2026/08/08  19:12    <DIR>          bin
2026/08/09  12:05            11,451 FireWork.cs
2026/08/09  12:21             3,560 FireWorkForm.cs
2026/08/08  19:17    <DIR>          obj
2026/08/08  21:25             1,067 Program.cs
2025/01/12  01:24               425 WinFormsApp.csproj
2026/08/09  11:53             4,255 処理概要.md
```

# お題のソースコード
ソースコードファイルFireWork.csの中身はかなり長いので割愛です。

```cs:FireWorkForm.cs
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;

/// <summary>
/// 花火アニメーションと文字花火エフェクトを表示するフォーム。
/// タイマーでフレーム更新し、複数の花火と文字エフェクトを描画する。
/// </summary>
public class FireWorkForm : Form
{
    /// <summary>アニメーション更新用タイマー。</summary>
    private readonly System.Windows.Forms.Timer timer;

    /// <summary>画面に表示する複数の花火オブジェクト。</summary>
    private readonly List<Firework> fireworks;

    /// <summary>花火が消えたタイミングで表示する文字エフェクト。</summary>
    private readonly FireworkTextEffect textEffect;

    /// <summary>同時に打ち上げる花火の数。</summary>
    private readonly int numberOfFireworks = 4;

    /// <summary>文字花火として表示するメッセージ。</summary>
    private readonly string releaseMessage = "祝！日本語プログラミング言語Mindバージョン９リリース！";

    /// <summary>フレームカウンタ。花火の周期制御に使用。</summary>
    private int frameCount;

    /// <summary>
    /// フォームを初期化し、花火と文字エフェクトを設定する。
    /// タイマーを開始してアニメーションを実行する。
    /// </summary>
    public FireWorkForm()
    {
        DoubleBuffered = true;
        ClientSize = new Size(1200, 600);
        Text = "Firework Display";
        BackColor = Color.Black;

        fireworks = new List<Firework>();
        for (int i = 0; i < numberOfFireworks; i++)
        {
            fireworks.Add(new Firework(0, 0, ClientSize.Height));
        }

        textEffect = new FireworkTextEffect(releaseMessage);

        timer = new System.Windows.Forms.Timer();
        timer.Interval = 30;
        timer.Tick += OnTimerTick;
        timer.Start();
    }

    /// <summary>
    /// タイマーの Tick イベント。
    /// 花火の更新、再生成、文字エフェクトの発火、再描画を行う。
    /// </summary>
    private void OnTimerTick(object? sender, EventArgs e)
    {
        frameCount++;

        for (int i = 0; i < fireworks.Count; i++)
        {
            var firework = fireworks[i];

            // 花火が非アクティブなら周期に応じて再生成
            if (!firework.IsActive)
            {
                int offset = i * 110;
                int cycle = (frameCount + offset) % 360;

                if (cycle == 0)
                {
                    int x = 180 + (i * 250) + (i % 2 == 0 ? 80 : -40);
                    int targetY = 130 + (i * 40);
                    fireworks[i] = new Firework(x, targetY, ClientSize.Height);
                }
                continue;
            }

            // 花火の更新
            firework.Update(ClientSize.Width, ClientSize.Height);

            // 花火が消えた瞬間に文字エフェクトを発火
            if (!firework.IsActive && !textEffect.IsActive)
            {
                textEffect.Trigger(ClientSize.Width, ClientSize.Height, firework.X, firework.Y);
            }
        }

        // 文字エフェクト更新
        textEffect.Update();

        // 再描画要求
        Invalidate();
    }

    /// <summary>
    /// フォームの描画処理。
    /// 花火と文字エフェクトを Graphics に描画する。
    /// </summary>
    /// <param name="e">描画イベントデータ。</param>
    protected override void OnPaint(PaintEventArgs e)
    {
        base.OnPaint(e);
        Graphics g = e.Graphics;

        foreach (var firework in fireworks)
        {
            firework.Draw(g);
        }

        textEffect.Draw(g);
    }
}

```

# 実行イメージ

実行時の様子は下記の感じです。絵文字の待機秒数が少ないため、文字がちょっと識別できていませんね:joy:

![csfirework.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3118036/5ba71647-1840-41a3-b528-436192bc9822.gif)



# おわりに
いかがでしたでしょうか？なにかの役にたてば幸いです。

