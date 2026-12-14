# FontKind AI MCP Server

Official remote Model Context Protocol (MCP) server for [FontKind AI](https://font.handwriting-ai.com) — turn a clear photo of your handwriting into an installable commercial TTF font **without filling out a template grid sheet**, create original style fonts from text descriptions or reference images, and refine individual characters with **AI font editing**.

- **Website**: https://font.handwriting-ai.com
- **Handwriting to Font**: https://font.handwriting-ai.com/handwriting-to-font
- **Font Studio (Text Description)**: https://font.handwriting-ai.com/studio/create?mode=text
- **Examples**: https://font.handwriting-ai.com/examples
- **Remote MCP Endpoint (Streamable HTTP)**: `https://font.handwriting-ai.com/mcp`
- **MCP Registry ID**: `com.handwriting-ai.font/fontkind-mcp`
- **Auth**: None required (free, read-only public planning & guidance tools)

---

## Why FontKind AI

- **No 95-box template sheet required**: Upload a clear photo of existing handwriting — a notebook page, a greeting card, a child's note, or a loved one's letter — and turn it into an installable `.ttf` font.
- **High restoration fidelity with transparent provenance**: Letterforms present in your photo are restored directly from your sample while missing characters are completed in a matching style. The finished font distinguishes sample-restored characters from style-completed characters, and lets you preview your own sentences before downloading a TTF.
- **Original style fonts + AI font editing**: Generate brand-new style fonts from a text description or a reference image, then use FontKind's character-level AI font editor to refine individual letters and explore creative directions beyond one-shot generation.
- **Private & commercial-ready**: Projects are private by default. Generated TTF fonts cover 95 ASCII characters (A–Z, a–z, 0–9, 32 punctuation/symbols, and space) and may be used commercially when created from authorized source materials.

> **Product boundary**: FontKind AI is a separate product from [Handwriting AI](https://handwriting-ai.com/en) with its own credits and subscription. Finished personal fonts can be used in Handwriting AI with the same account.

---

## Available Tools

All tools are read-only (`readOnlyHint: true`, `idempotentHint: true`).

| Tool | Description |
| --- | --- |
| `analyze_handwriting_sample_coverage` | Paste the text from your handwriting photo to see which of the 95 ASCII characters will be restored directly from your sample and which missing characters will be completed in a matching style, plus photo tips. |
| `craft_style_font_prompt` | Build a clear style description for creating an original TTF font and get a **pre-filled FontKind Studio link** (`https://font.handwriting-ai.com/studio/create?mode=text&prompt=...`) that populates the text description box automatically. |
| `plan_ai_font_editing` | Plan character-level AI font editing for specific letters or words to refine weight, slant, or personality across your style font. |
| `estimate_fontkind_credits` | Calculate transparent credit usage for handwriting restoration, text-description fonts, reference-image fonts, and character-level AI font editing. |
| `get_ttf_install_and_usage_guide` | Installation, commercial-use, and workflow guides for Microsoft Word, Cricut Design Space, Canva, Figma, macOS/Windows, and same-account use in Handwriting AI. |

---

## Quick Setup

### Cursor / Windsurf / Generic MCP JSON Config

```json
{
  "mcpServers": {
    "fontkind-ai": {
      "type": "http",
      "url": "https://font.handwriting-ai.com/mcp"
    }
  }
}
```

### VS Code (`mcp.json`)

```json
{
  "servers": {
    "fontkind-ai": {
      "type": "http",
      "url": "https://font.handwriting-ai.com/mcp"
    }
  }
}
```

### Quick Test via `curl`

```bash
curl -X POST https://font.handwriting-ai.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Links

- Handwriting to Font: https://font.handwriting-ai.com/handwriting-to-font
- Style Font Studio: https://font.handwriting-ai.com/studio/create?mode=text
- Examples: https://font.handwriting-ai.com/examples
- Pricing: https://font.handwriting-ai.com/pricing
- Contact: support@handwriting-ai.com
