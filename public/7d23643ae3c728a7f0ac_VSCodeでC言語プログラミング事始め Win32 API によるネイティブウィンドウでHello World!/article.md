# はじめに
みなさまはC言語でWindowsアプリケーションを書いたことはございますでしょうか？

前回の記事ではC言語アドベントカレンダー2026向けの記事としてC言語でWin32 API によるネイティブウィンドウを起動するところまでをAIに書いてもらいましたので、今回はボタンをクリックしてダイアログでHello World!してみます。

# 前提条件
VSCodeはなんらかのバージョンがインストールされていることが前提です。
MSCもなんらかのバージョンのVisualC++がインストールされていることが前提です。
今回は具体的には下記のバージョンを想定してお話が進みます。

Windows11 Pro 22H2
VSCode(Visual Studo Code)　1.151.0
C/C++ コンパイラ	MSVC 19.44.35230、x64
C/C++ 拡張機能	ms-vscode.cpptools 1.35.6

## 使用AI
### GitHub Copilot Pro+版
スーパバイザとしてMicrosoft Copilotを使いGitHub CopilotのCodeAgent推論量を最小化するプロンプトをCopilotで生成しGitHub CopilotのCodeAgentで実行という工法？を採用していました。その後Pro+版移行でこの点はあまり気にしなくなっています。

## 作業フォルダ構成
```text
.
├─ .vscode
│  ├─ c_cpp_properties.json  IntelliSense 設定
│  ├─ launch.json            デバッグ起動設定
│  └─ tasks.json             ビルドタスク
├─ src
│  └─ main.c                 ウィンドウとメッセージ処理
├─ build.cmd                 MSVC の環境設定とデバッグビルド
├─ build                     ビルド時に作成する出力先
└─ docs
   ├─ C言語でWindows実装プラン.md
   └─ C言語でWindows実装プランv2.md
```

# お題のソースコード

```c:main.c
#include <windows.h>
#include <stdio.h>

#define ID_MESSAGE_BUTTON 1001
#define BUTTON_WIDTH 120
#define BUTTON_HEIGHT 32

static void show_error(const wchar_t *operation)
{
    DWORD error = GetLastError();
    wchar_t message[256];

    swprintf_s(message, _countof(message),
               L"%ls に失敗しました。エラーコード: %lu", operation, error);
    MessageBoxW(NULL, message, L"エラー", MB_OK | MB_ICONERROR);
}

static BOOL center_button(HWND window, HWND button)
{
    RECT client;

    if (!GetClientRect(window, &client)) {
        show_error(L"クライアント領域の取得");
        return FALSE;
    }

    if (!MoveWindow(button,
                    (client.right - client.left - BUTTON_WIDTH) / 2,
                    (client.bottom - client.top - BUTTON_HEIGHT) / 2,
                    BUTTON_WIDTH, BUTTON_HEIGHT, TRUE)) {
        show_error(L"ボタンの配置");
        return FALSE;
    }

    return TRUE;
}

static LRESULT CALLBACK window_proc(HWND window, UINT message, WPARAM wparam, LPARAM lparam)
{
    switch (message) {
    case WM_CREATE: {
        const CREATESTRUCTW *create = (const CREATESTRUCTW *)lparam;
        BOOL *creation_error = (BOOL *)create->lpCreateParams;
        HWND button = CreateWindowExW(
            0, L"BUTTON", L"message",
            WS_CHILD | WS_VISIBLE | WS_TABSTOP | BS_PUSHBUTTON,
            0, 0, BUTTON_WIDTH, BUTTON_HEIGHT,
            window, (HMENU)(INT_PTR)ID_MESSAGE_BUTTON, create->hInstance, NULL);

        if (button == NULL) {
            show_error(L"ボタンの作成");
            *creation_error = TRUE;
            return -1;
        }
        if (!center_button(window, button)) {
            *creation_error = TRUE;
            return -1;
        }
        return 0;
    }
    case WM_SIZE:
        if (wparam != SIZE_MINIMIZED) {
            HWND button = GetDlgItem(window, ID_MESSAGE_BUTTON);
            if (button == NULL) {
                show_error(L"ボタンの取得");
            } else {
                center_button(window, button);
            }
        }
        return 0;
    case WM_COMMAND:
        if (LOWORD(wparam) == ID_MESSAGE_BUTTON &&
            HIWORD(wparam) == BN_CLICKED &&
            (HWND)lparam == GetDlgItem(window, ID_MESSAGE_BUTTON)) {
            if (MessageBoxW(window, L"Hello World!", L"message", MB_OK) == 0) {
                show_error(L"ダイアログの表示");
            }
            return 0;
        }
        break;
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }

    return DefWindowProcW(window, message, wparam, lparam);
}

int WINAPI wWinMain(HINSTANCE instance, HINSTANCE previous_instance,
                    PWSTR command_line, int show_command)
{
    const wchar_t class_name[] = L"CWin32Window";
    WNDCLASSW window_class = {0};
    HWND window;
    MSG message;
    BOOL result;
    BOOL creation_error = FALSE;

    (void)previous_instance;
    (void)command_line;

    window_class.lpfnWndProc = window_proc;
    window_class.hInstance = instance;
    window_class.hCursor = LoadCursorW(NULL, IDC_ARROW);
    window_class.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    window_class.lpszClassName = class_name;

    if (!RegisterClassW(&window_class)) {
        show_error(L"ウィンドウクラスの登録");
        return 1;
    }

    window = CreateWindowExW(
        0, class_name, L"C言語のウィンドウ", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 800, 600,
        NULL, NULL, instance, &creation_error);
    if (window == NULL) {
        if (!creation_error) {
            show_error(L"ウィンドウの作成");
        }
        return 1;
    }

    ShowWindow(window, show_command);
    UpdateWindow(window);

    while ((result = GetMessageW(&message, NULL, 0, 0)) > 0) {
        TranslateMessage(&message);
        DispatchMessageW(&message);
    }

    if (result == -1) {
        show_error(L"メッセージの取得");
        return 1;
    }

    return (int)message.wParam;
}

```

static LRESULT CALLBACK window_procの中にswitch (message)のCASE文が生成されました。
ここでメッセージを処理しているわけですね。

参考に、下記は前回記事の更のウィンドウを展開する状態のwindow_proc関数です。
```c:main.c
static LRESULT CALLBACK window_proc(HWND window, UINT message, WPARAM wparam, LPARAM lparam)
{
    if (message == WM_DESTROY) {
        PostQuitMessage(0);
        return 0;
    }

    return DefWindowProcW(window, message, wparam, lparam);
}

```

## 実装概要
GitHub Copilot Pro+が生成した**C言語でWindows実装プランv2.md**の抜粋です。人間系で少しはしょってます。

## 実装手順

### 1. ボタンの作成と中央配置

- ウィンドウプロシージャの `WM_CREATE` で `CreateWindowExW` を使い、親ウィンドウに標準の `BUTTON` コントロールを作成します。一意のコントロール ID を割り当てます。
- ボタンのサイズは固定とし、`GetClientRect` で取得したクライアント領域の幅と高さから中央座標を計算して配置します。作成時と `WM_SIZE` の受信時に配置を更新し、ウィンドウのサイズ変更後も中央に保ちます。

### 2. クリック時のダイアログ

- `WM_COMMAND` でコントロール ID と通知コード `BN_CLICKED` を確認し、対象のボタンがクリックされた場合に `MessageBoxW` を呼び出します。
- メッセージ本文は `L"Hello World!"`、キャプションは `L"message"` とし、親ウィンドウを指定した OK ボタン付きのダイアログにします。


# 実行の様子
無事にHello World!が表示されました:relaxed:

![c-winodws2.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3118036/535d066a-8c43-4871-9bb5-53a5cf01f1a5.jpeg)


# おわりに
いかがでしたでしょうか？なにかの参考になれば幸いです。

### 参考情報
https://qiita.com/mylifewithviolin/items/c7747d2616213be9b442

https://qiita.com/mylifewithviolin/items/179dff913a8e419530d1
