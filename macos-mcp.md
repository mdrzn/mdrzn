# macOS Computer Use MCP

**Local prototype · Apple Silicon · Swift and MLX**

I'm testing a Mac version of [Windows Computer Use MCP](https://github.com/mdrzn/windows-computer-use-mcp). It lets an MCP client capture a window, read text with Apple Vision and preview a pointer target with Dexter-1.

![Illustration of an OCR test locating the words Salva documento](assets/mac-use.svg)

In this test, I asked the tool to locate “Salva documento” in a sample Mac window. It returned the center of the label at (163, 100). The illustration shows that result. No click was sent.

The Mac prototype shares the main desktop and pointer. The Windows version also supports a separate desktop session. I'm still testing input and remote access on macOS.

The Mac source and installer are not public yet. [Explore the Windows version](https://github.com/mdrzn/windows-computer-use-mcp) · [Back to my profile](https://github.com/mdrzn)
