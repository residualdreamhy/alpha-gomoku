# Alpha Gomoku v11

Alpha 是面向 Botzone 的 15×15 无禁手五子棋 Bot。程序从标准输入读取一行 JSON 棋局历史，并向标准输出返回本回合的落子坐标。

## 源码与提交

- [`botzone_gomoku_v11.cpp`](botzone_gomoku_v11.cpp) 是用于阅读和编译的单文件 C++14 源码。
- [`alpha.txt`](alpha.txt) 是 Botzone 提交版，与 `.cpp` 文件内容完全相同。在 Botzone 创建五子棋 Bot，选择 C++，提交 `alpha.txt` 中的源码。

## 本地运行

使用支持 C++14 的 GCC。程序只依赖 C++ 标准库，开局库已嵌入源码。

在 Windows PowerShell 中编译并测试黑方首手：

```powershell
g++ -std=c++14 -O2 botzone_gomoku_v11.cpp -o alpha-gomoku.exe
'{"requests":[{"x":-1,"y":-1}],"responses":[]}' | .\alpha-gomoku.exe
```

`requests` 和 `responses` 分别记录对方与本方的历史落子。上例中的 `(-1, -1)` 表示执黑先行。输出 JSON 的 `response.x` 和 `response.y` 为本回合落子，坐标范围为 `0` 到 `14`。

## 第三方声明

源码中保留了第三方 MIT 版权声明和许可文本。
