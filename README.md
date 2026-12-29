**English** · **[Русская версия](https://github.com/Alexish-AI/Alexish-AI/blob/main/README.ru.md)**

I build AI tools for developers and small businesses. I use them to investigate software bugs, look up past decisions and prepare replies to customers.

## [Alexish MCP Desktop](https://github.com/Alexish-AI/alexish-mcp-desktop) for Windows

**[Download 0.7.2 for Windows x64](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/Alexish-MCP-Desktop-Setup-0.7.2.exe)** · [Setup guide](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.md#setup) · [All 39 tools with examples](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.md#tools)

Connect ChatGPT to your PC through an OpenAI tunnel. Ask ChatGPT to read an error in a shared window, compare two files or review a Git diff. With DeepSeek Harness connected, you can assign a coding task and check the result in the same chat.

> “The export failed again. Read the message in the window I shared, look for a matching event in the Windows log and tell me what to check first. Leave everything unchanged.”

Desktop supports 11 languages and runs without a separate server. You’ll need a ChatGPT workspace with custom MCP and tunnel access. DeepSeek Harness is optional. The installer includes Python, Tk and the tunnel client.

**You choose what to share.** Start with view-only access to one window. Enable mouse and keyboard control separately. Desktop asks before running arbitrary PowerShell commands by default. For a trusted connection, you can [grant access once](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.md#permissions).

[Release notes](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/tag/v0.7.2) · [SHA-256](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/SHA256SUMS.txt) · [MCP Desktop discussions](https://github.com/Alexish-AI/alexish-mcp-desktop/discussions) · [Report a bug](https://github.com/Alexish-AI/alexish-mcp-desktop/issues)

## [Alexish NetScope](https://github.com/Alexish-AI/alexish-netscope-windows) for Windows

**[Download installer 0.3.0 (EXE)](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/Alexish-NetScope-Setup-0.3.0.exe)** · **[Download portable version 0.3.0 (ZIP)](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/Alexish-NetScope-0.3.0-Windows.zip)** · [English guide](https://github.com/Alexish-AI/alexish-netscope-windows/blob/main/README.en.md) · [Discussions](https://github.com/Alexish-AI/alexish-netscope-windows/discussions)

**NetScope and its installer support 11 languages.** Change the interface language in Settings without restarting. Choose a separate language for support reports in the event journal.

Two meters in the Windows tray show the status of your Internet connection and VPN. Click the icon to open six strip charts on a shared timeline. Each connection has three charts showing measured or estimated download bandwidth, live traffic in both directions and latency. With VPN monitoring off, you get one meter and three charts.

![NetScope showing 15 minutes of bandwidth, traffic and latency for the Internet connection on the left and VPN on the right](https://raw.githubusercontent.com/Alexish-AI/Alexish-AI/main/assets/netscope.webp)

**Was your Internet connection still working when the VPN dropped?** Press **Ctrl+J** on the panel and double-click an event to see both connections side by side. The journal suggests a possible cause and lets you save an HTML or text report for support.

Both downloads work on Windows 10 and 11 and share the same seven-day history on your PC.

## More projects

| Project | What you can explore |
| --- | --- |
| **[Alexish Archive](https://github.com/Alexish-AI/alexish-archive-windows/blob/main/README.en.md)**<br>[Download 1.0.0 for Windows x64](https://github.com/Alexish-AI/alexish-archive-windows/releases/tag/v1.0.0) | Search exported chats from ChatGPT, Claude, Gemini, Grok and DeepSeek in one local archive. Find an old decision and open the file that went with it. |
| **[Alexish Desktop](https://github.com/Alexish-AI/alexish-desktop)**<br>Working prototype | A digital companion for Windows. The character shifts posture between replies using clips played on the CPU. |
| **[Nika](https://github.com/Alexish-AI/alexish-nika)**<br>Restricted access | Send a Telegram voice note after a sales call. Nika picks out the order details, flags missing measurements and drafts a reply. |
| **[Alexish AI Box](https://github.com/Alexish-AI/alexish-ai-box)**<br>Lab prototype | Search documents on a company server. Does a warranty apply to this exact part number? Check the source passage behind the answer. |
| **[AlePer](https://github.com/Alexish-AI/aleper)**<br>Research prototype | A browser agent that fills in a quote request, waits for approval to send it and checks whether the site acknowledged it. |

## Feedback and contact

[Discussions](https://github.com/Alexish-AI/Alexish-AI/discussions) · [Ask a question](https://github.com/Alexish-AI/Alexish-AI/discussions/new?category=q-a) · [Suggest an idea](https://github.com/Alexish-AI/Alexish-AI/discussions/new?category=ideas) · [contact@alexish.ru](mailto:contact@alexish.ru)
