# はじめに
みなさまはC言語でWindowsアプリケーションを書いたことはございますでしょうか？

わたしは1996年ごろハードウェアエンジニアからシステムエンジニアに職種転向したころ、ちょうどWindows95が日本で出荷された翌年くらいに書いたことがあります。Windowメッセージをループでディスパッチするコードが興味深かったのをいまでも覚えております。その後開発業務ではMFCを使ったC++での実装となったのでこのコードは実務的には書いたことはありませんでした。

そんなことで、C言語アドベントカレンダー2026向けの記事としてC言語でWin32 API によるネイティブウィンドウを起動するところまでをAIに書いてもらうこととします。

# 前提条件
VSCodeはなんらかのバージョンがインストールされていることが前提です。
MSCもなんらかのバージョンのVisualC++がインストールされていることが前提です。
今回は具体的には下記のバージョンを想定してお話が進みます。

Windows11 Pro 22H2
VSCode(Visual Studo Code)　1.150.0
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
   └─ C言語でWindows実装プラン.md
```
### tasks.json
```json:tasks.json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "C: build",
            "type": "process",
            "command": "cmd.exe",
            "args": ["/d", "/c", "build.cmd"],
            "options": {
                "cwd": "${workspaceFolder}"
            },
            "problemMatcher": "$msCompile",
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}

```
### launch.json

```json:launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "C: Debug Win32",
            "type": "cppvsdbg",
            "request": "launch",
            "program": "${workspaceFolder}\\build\\app.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "preLaunchTask": "C: build"
        }
    ]
}
```
### c_cpp_properties.json

```json:c_cpp_properties.json
{
    "configurations": [
        {
            "name": "MSVC x64",
            "compilerPath": "C:\\Program Files\\Microsoft Visual Studio\\2022\\Community\\VC\\Tools\\MSVC\\14.44.35207\\bin\\Hostx64\\x64\\cl.exe",
            "intelliSenseMode": "windows-msvc-x64",
            "cStandard": "c17",
            "defines": ["UNICODE", "_UNICODE"],
            "includePath": ["${workspaceFolder}\\src"]
        }
    ],
    "version": 4
}
```

# お題のソースコード

```c:main.c
#include <windows.h>
#include <stdio.h>

static void show_error(const wchar_t *operation)
{
    DWORD error = GetLastError();
    wchar_t message[256];

    swprintf_s(message, _countof(message),
               L"%ls に失敗しました。エラーコード: %lu", operation, error);
    MessageBoxW(NULL, message, L"エラー", MB_OK | MB_ICONERROR);
}

static LRESULT CALLBACK window_proc(HWND window, UINT message, WPARAM wparam, LPARAM lparam)
{
    if (message == WM_DESTROY) {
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
        NULL, NULL, instance, NULL);
    if (window == NULL) {
        show_error(L"ウィンドウの作成");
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

下記のあたりがWindowメッセージをループでディスパッチするコードですね。今回はさらのウィンドウのみの実装なので単純です。

```c:main.c
    while ((result = GetMessageW(&message, NULL, 0, 0)) > 0) {
        TranslateMessage(&message);
        DispatchMessageW(&message);
    }
```

## 実装概要
GitHub Copilot Pro+が生成した**C言語でWindows実装プラン.md**の抜粋です。
### 1. C言語の GUI アプリケーション

- `src\main.c` を C 言語で作成し、`windows.h` と Win32 API を使用します。Unicode 版 API を使用し、ウィンドウタイトルは日本語も扱えるようワイド文字列にします。
- `wWinMain` でウィンドウクラスの登録、ウィンドウの作成・表示、メッセージループを実装します。ウィンドウプロシージャは未処理のメッセージを `DefWindowProcW` に渡します。
- `WM_DESTROY` で `PostQuitMessage` を呼び、閉じる操作で終了します。クラス登録やウィンドウ作成の失敗は `MessageBoxW` 等で通知し、異常終了します。`GetMessageW` の `-1` もエラーとして扱います。
- 最初の成果物はタイトル付きの空のウィンドウとします。ボタン等のコントロールは必要になった時点で追加します。

# 実行の様子
さらのウィンドウが起動するだけです。実施にはGUI要素を載せていろいろメッセージを処理していくことなります。

![c-winodws.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3118036/379e3e6c-8dd3-4138-bd18-1518a8d7fb82.jpeg)


# 実行時のデバッグコンソールの出力
どんなdllが呼び出されているかわかりますね。

```
------------------------------------------------------------------------------
You may only use the C/C++ Extension for Visual Studio Code with Visual Studio
Code, Visual Studio or Visual Studio for Mac software to help you develop and
test your applications.
------------------------------------------------------------------------------
app.exe (39720): Loaded 'C:\developments\vscode\cwindows\build\app.exe'. Symbols loaded.
app.exe (39720): Loaded 'C:\Windows\System32\ntdll.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\kernel32.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\KernelBase.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\user32.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\win32u.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\gdi32.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\gdi32full.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\msvcp_win.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\ucrtbase.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\imm32.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\uxtheme.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\combase.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\rpcrt4.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\msctf.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\msvcrt.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\kernel.appcore.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\bcryptprimitives.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\sechost.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\bcrypt.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\TextInputFramework.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\oleaut32.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\CoreMessaging.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\CoreUIComponents.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\WinTypes.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\advapi32.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\cryptbase.dll'. 
app.exe (39720): Loaded 'C:\Windows\System32\ole32.dll'. 
The program '[39720] app.exe' has exited with code 0 (0x0).
```

# おわりに
いかがでしたでしょうか？なにかの参考になれば幸いです。のっぺりしたままではなんなので次回時間があったらなにかGUI要素を載せてみます。

### 参考情報
https://qiita.com/mylifewithviolin/items/c7747d2616213be9b442
