> 注意: `adev` 網站無法在 Windows 環境建置，一定要在 macOS/Linux 環境下才能建置成功，所以不能把整個 Repo 都掛進去。

## 先建立開發環境所需的 Image

```ps1
docker run -it --name=adev -w /usr/src/app -p 4200:4200 node:18.18.2-buster bash
```

```sh
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant
cd angular
yarn
exit
```

```ps1
docker commit adev angular:adev
docker rm adev
```

> 已建立 `angular:adev` 容器映像

## 準備開發環境

```ps1
cd g:\Projects
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant

code g:\Projects\angular\adev\src\content
```

> 主要內容: `g:\Projects\angular\adev\src\content`

## 啟動文件網站的開發伺服器

```ps1
docker run -it --rm --name=adev -v "g:\Projects\angular\adev\src\content:/usr/src/app/angular/adev/src/content" -w /usr/src/app/angular -p 4200:4200 angular:adev bash
```

安裝一下 `vim` 編輯器

```sh
apt update
apt install -y vim
```

修改容器中 `/usr/src/app/angular/adev/BUILD.bazel` 的內容，然後加入 `"--host=0.0.0.0",` 設定到 `args` 參數中： 

```bazel
architect(
    name = "serve",
    args = [
        "angular-dev:serve",
        "--poll=1000",
        "--live-reload",
        "--watch",
        "--host=0.0.0.0",
    ],
    chdir = package_name(),
    data = APPLICATION_DEPS + [
        ":application_files_bin",
    ],
)
```

啟動開發伺服器

```sh
yarn docs
```

## 建置文件網站

```ps1
docker run -it --rm --name=adev -v "g:\Projects\angular\adev\src\content:/usr/src/app/angular/adev/src/content" -w /usr/src/app/angular -p 4200:4200 angular:adev bash
```

```sh
yarn docs:build
```

## 複製產出檔案出來

```ps1
docker cp adev:/usr/src/app/angular/dist/bin/adev/build/browser g:\Projects\adev_output
cd g:\Projects\adev_output

npm i -g lite-server

lite-server
```

產出網站: `g:\Projects\angular\dist\bin\adev\build\browser`

## 其他注意事項

翻譯的文件中有以下幾個自訂的 Markdown 標籤，前三個可以跳過不翻譯：

```txt
docs-code
docs-code-multifile
docs-video

docs-callout
docs-card
docs-card-container
docs-decorative-header
docs-pill
docs-pill-row
docs-step
docs-workflow
```

預計要寫個自訂的 BLockParser 給 Markdig 使用:

```csharp
using Markdig.Helpers;
using Markdig.Syntax;

namespace Markdig.Parsers;

public class AngularDevDocsHtmlBlockParser : BlockParser
{
    /// <summary>
    /// Initializes a new instance of the <see cref="AngularDevDocsHtmlBlockParser"/> class.
    /// </summary>
    public HtmlBlockPAngularDevDocsHtmlBlockParserarser()
    {
        OpeningCharacters = ['<'];
    }
       
    public override BlockState TryOpen(BlockProcessor processor)
    {
        var result = MatchStart(processor);

        // An end-tag can occur on the same line, so we try to parse it here
        if (result == BlockState.Continue)
        {
            result = MatchEnd(processor, (HtmlBlock) processor.NewBlocks.Peek());
        }
        return result;
    }

    public override BlockState TryContinue(BlockProcessor processor, Block block)
    {
        var htmlBlock = (HtmlBlock) block;
        return MatchEnd(processor, htmlBlock);
    }

    private BlockState MatchStart(BlockProcessor state)
    {
        if (state.IsCodeIndent)
        {
            return BlockState.None;
        }

        var line = state.Line;
        var startPosition = line.Start;
        line.SkipChar();
        var result = TryParseTagType16(state, line, state.ColumnBeforeIndent, startPosition);

        // HTML blocks of type 7 cannot interrupt a paragraph:
        if (result == BlockState.None && !(state.CurrentBlock is ParagraphBlock))
        {
            result = TryParseTagType7(state, line, state.ColumnBeforeIndent, startPosition);
        }
        return result;
    }

    private BlockState TryParseTagType7(BlockProcessor state, StringSlice line, int startColumn, int startPosition)
    {
        var builder = new ValueStringBuilder(stackalloc char[ValueStringBuilder.StackallocThreshold]);
        var c = line.CurrentChar;
        var result = BlockState.None;
        if ((c == '/' && HtmlHelper.TryParseHtmlCloseTag(ref line, ref builder)) || HtmlHelper.TryParseHtmlTagOpenTag(ref line, ref builder))
        {
            // Must be followed by whitespace only
            bool hasOnlySpaces = true;
            c = line.CurrentChar;
            while (true)
            {
                if (c == '\0')
                {
                    break;
                }
                if (!c.IsWhitespace())
                {
                    hasOnlySpaces = false;
                    break;
                }
                c = line.NextChar();
            }

            if (hasOnlySpaces)
            {
                result = CreateHtmlBlock(state, HtmlBlockType.NonInterruptingBlock, startColumn, startPosition);
            }
        }

        builder.Dispose();
        return result;
    }

    private BlockState TryParseTagType16(BlockProcessor state, StringSlice line, int startColumn, int startPosition)
    {
        char c;
        c = line.CurrentChar;
        if (c == '!')
        {
            c = line.NextChar();
            if (c == '-' && line.PeekChar() == '-')
            {
                return CreateHtmlBlock(state, HtmlBlockType.Comment, startColumn, startPosition); // group 2
            }
            if (c.IsAlphaUpper())
            {
                return CreateHtmlBlock(state, HtmlBlockType.DocumentType, startColumn, startPosition); // group 4
            }
            if (c == '[' && line.Match("CDATA[", 1))
            {
                return CreateHtmlBlock(state, HtmlBlockType.CData, startColumn, startPosition); // group 5
            }

            return BlockState.None;
        }

        if (c == '?')
        {
            return CreateHtmlBlock(state, HtmlBlockType.ProcessingInstruction, startColumn, startPosition); // group 3
        }

        var hasLeadingClose = c == '/';
        if (hasLeadingClose)
        {
            c = line.NextChar();
        }

        Span<char> tag = stackalloc char[10];
        var count = 0;
        for (; count < tag.Length; count++)
        {
            if (!c.IsAlphaNumeric())
            {
                break;
            }
            tag[count] = char.ToLowerInvariant(c);
            c = line.NextChar();
        }

        if (
            !(c == '>' || (!hasLeadingClose && c == '/' && line.PeekChar() == '>') || c.IsWhitespace() ||
              c == '\0'))
        {
            return BlockState.None;
        }

        if (count == 0)
        {
            return BlockState.None;
        }

        if (!HtmlTags.TryMatchExact(tag.Slice(0, count), out var match))
        {
            return BlockState.None;
        }

        int tagIndex = match.Value;

        // Cannot start with </script </pre or </style or </textArea
        if ((tagIndex == 49 || tagIndex == 50 || tagIndex == 53 || tagIndex == 56))
        {
            if (c == '/' || hasLeadingClose)
            {
                return BlockState.None;
            }
            return CreateHtmlBlock(state, HtmlBlockType.ScriptPreOrStyle, startColumn, startPosition);
        }

        return CreateHtmlBlock(state, HtmlBlockType.InterruptingBlock, startColumn, startPosition);
    }

    private const string EndOfComment = "-->";
    private const string EndOfCDATA = "]]>";
    private const string EndOfProcessingInstruction = "?>";

    private BlockState MatchEnd(BlockProcessor state, HtmlBlock htmlBlock)
    {
        state.GoToColumn(state.ColumnBeforeIndent);

        // Early exit if it is not starting by an HTML tag
        var line = state.Line;
        var result = BlockState.Continue;
        int index;
        switch (htmlBlock.Type)
        {
            case HtmlBlockType.Comment:
                index = line.IndexOf(EndOfComment);
                if (index >= 0)
                {
                    htmlBlock.UpdateSpanEnd(index + EndOfComment.Length);
                    result = BlockState.Break;
                }
                break;
            case HtmlBlockType.CData:
                index = line.IndexOf(EndOfCDATA);
                if (index >= 0)
                {
                    htmlBlock.UpdateSpanEnd(index + EndOfCDATA.Length);
                    result = BlockState.Break;
                }
                break;
            case HtmlBlockType.ProcessingInstruction:
                index = line.IndexOf(EndOfProcessingInstruction);
                if (index >= 0)
                {
                    htmlBlock.UpdateSpanEnd(index + EndOfProcessingInstruction.Length);
                    result = BlockState.Break;
                }
                break;
            case HtmlBlockType.DocumentType:
                index = line.IndexOf('>');
                if (index >= 0)
                {
                    htmlBlock.UpdateSpanEnd(index + 1);
                    result = BlockState.Break;
                }
                break;
            case HtmlBlockType.ScriptPreOrStyle:
                index = line.IndexOf("</script>", 0, true);
                if (index >= 0)
                {
                    htmlBlock.UpdateSpanEnd(index + "</script>".Length);
                    result = BlockState.Break;
                }
                else
                {
                    index = line.IndexOf("</pre>", 0, true);
                    if (index >= 0)
                    {
                        htmlBlock.UpdateSpanEnd(index + "</pre>".Length);
                        result = BlockState.Break;
                    }
                    else
                    {
                        index = line.IndexOf("</style>", 0, true);
                        if (index >= 0)
                        {
                            htmlBlock.UpdateSpanEnd(index + "</style>".Length);
                            result = BlockState.Break;
                        }
                        else
                        {
                            index = line.IndexOf("</textarea>", 0, true);
                            if (index >= 0)
                            {
                                htmlBlock.UpdateSpanEnd(index + "</textarea>".Length);
                                result = BlockState.Break;
                            }
                        }
                    }
                }
                break;
            case HtmlBlockType.InterruptingBlock:
                if (state.IsBlankLine)
                {
                    result = BlockState.BreakDiscard;
                }
                break;
            case HtmlBlockType.NonInterruptingBlock:
                if (state.IsBlankLine)
                {
                    result = BlockState.BreakDiscard;
                }
                break;
        }

        // Update only if we don't have a break discard
        if (result != BlockState.BreakDiscard)
        {
            htmlBlock.Span.End = line.End;
            htmlBlock.NewLine = state.Line.NewLine;
        }

        return result;
    }

    private BlockState CreateHtmlBlock(BlockProcessor state, HtmlBlockType type, int startColumn, int startPosition)
    {
        var htmlBlock = new HtmlBlock(this)
        {
            Column = startColumn,
            Type = type,
            // By default, setup to the end of line
            Span = new SourceSpan(startPosition, startPosition + state.Line.End),
            //BeforeWhitespace = state.PopBeforeWhitespace(startPosition - 1),
        };

        if (state.TrackTrivia)
        {
            htmlBlock.LinesBefore = state.UseLinesBefore();
            htmlBlock.NewLine = state.Line.NewLine;
        }

        state.NewBlocks.Push(htmlBlock);
        return BlockState.Continue;
    }

    private static readonly CompactPrefixTree<int> HtmlTags = new(66, 94, 83)
    {
        { "address", 0 },
        { "article", 1 },
        { "aside", 2 },
        { "base", 3 },
        { "basefont", 4 },
        { "blockquote", 5 },
        { "body", 6 },
        { "caption", 7 },
        { "center", 8 },
        { "col", 9 },
        { "colgroup", 10 },
        { "dd", 11 },
        { "details", 12 },
        { "dialog", 13 },
        { "dir", 14 },
        { "div", 15 },
        { "dl", 16 },
        { "dt", 17 },
        { "fieldset", 18 },
        { "figcaption", 19 },
        { "figure", 20 },
        { "footer", 21 },
        { "form", 22 },
        { "frame", 23 },
        { "frameset", 24 },
        { "h1", 25 },
        { "h2", 26 },
        { "h3", 27 },
        { "h4", 28 },
        { "h5", 29 },
        { "h6", 30 },
        { "head", 31 },
        { "header", 32 },
        { "hr", 33 },
        { "html", 34 },
        { "iframe", 35 },
        { "legend", 36 },
        { "li", 37 },
        { "link", 38 },
        { "main", 39 },
        { "menu", 40 },
        { "menuitem", 41 },
        { "nav", 42 },
        { "noframes", 43 },
        { "ol", 44 },
        { "optgroup", 45 },
        { "option", 46 },
        { "p", 47 },
        { "param", 48 },
        { "pre", 49 },      // <=== special group 1
        { "script", 50 },   // <=== special group 1
        { "section", 51 },
        { "source", 52 },
        { "style", 53 },    // <=== special group 1
        { "summary", 54 },
        { "table", 55 },
        { "textarea", 56 }, // <=== special group 1
        { "tbody", 57 },
        { "td", 58 },
        { "tfoot", 59 },
        { "th", 60 },
        { "thead", 61 },
        { "title", 62 },
        { "tr", 63 },
        { "track", 64 },
        { "ul", 65 },
        { "docs-code", 66 },
    };
}
```