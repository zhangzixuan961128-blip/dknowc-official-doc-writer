# 深知写作助手 (dknowc-official-doc-writer)

A comprehensive Chinese government document (公文) writing skill for AI agents, powered by [Dknowc (深知可信)](https://platform.dknowc.cn) search API.

## Features

- **Policy Search** — Search government policies, regulations, and data via Dknowc search engine
- **Document Writing** — Support for 15 types of statutory government documents + administrative documents
- **Word Formatting** — Auto-generate formatted `.docx` files following national standards, with red-header template support

## Supported Document Types

**Statutory Documents (15 types):** Resolution, Order, Communiqué, Announcement, Notice, Opinion, Notification, Bulletin, Report, Request for Instructions, Reply, Proposal, Letter, Minutes

**Administrative Documents:** Work summary, annual summary, study plan, speech draft, management regulations, implementation rules, briefing materials, etc.

## Requirements

- Python 3.8+
- `requests`, `python-docx` packages
- `DKAG_API_KEY` environment variable (optional — needed for policy search; document writing works without it)

## Setup

1. Register at [Dknowc Platform](https://platform.dknowc.cn/auth/#/register?channel=CC8976E1-9DDF-4498-BFCF-5B387F5FB236&type=6) to get an API Key
2. Set the environment variable: `DKAG_API_KEY=your_key_here`
3. Install the skill to your agent's skills directory

## File Structure

```
├── SKILL.md                          # Skill definition and execution flow
├── setup_guide.md                    # Setup instructions
├── scripts/
│   ├── dkag_search.py               # Dknowc search API client
│   ├── format_document.py           # Word document formatter
│   ├── merge_search_results.py      # Search result merger
│   └── template_generator.py        # Red-header document generator
├── reference/
│   ├── search_guide.md              # Search usage guide
│   ├── output_guide.md              # Output formatting guide
│   ├── standards/                   # Document type standards (15 types)
│   └── 单位简称对照表.md             # Organization name reference
├── templates/                        # Red-header .docx templates
└── config/
    └── format.json                  # Formatting configuration
```

## Compatibility

Works with Hermes, Claude Code, OpenClaw, and other agent platforms that support the standard skill format (SKILL.md).

## License

MIT
