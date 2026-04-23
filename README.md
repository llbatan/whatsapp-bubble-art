# 💬 whatsapp-bubble-art

A **Claude Code skill** that turns any quote or testimonial into a WhatsApp-style dark mode PNG image — ready to use in stories, posts, sales pages, or landing pages.

![WhatsApp Dark Mode](https://img.shields.io/badge/style-WhatsApp%20Dark%20Mode-25D366?style=flat-square&logo=whatsapp)
![Python](https://img.shields.io/badge/requires-Python%203%20%2B%20Pillow-3776AB?style=flat-square&logo=python)
![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange?style=flat-square)

## What it does

Given a name, a message, and an optional timestamp, the skill generates a `.png` that looks exactly like a WhatsApp message bubble in dark mode:

- Dark background (`#111B21`)
- Rounded bubble (`#202C33`)
- Colored sender name (deterministic palette — same name always gets the same color, just like WhatsApp)
- White message text
- Timestamp in the bottom-right corner (`#8696A0`)
- Circular avatar with the sender's initial

File is saved to `~/Desktop/bubble-[name]-[keyword].png`, where `keyword` is a result-specific word extracted from the testimonial (e.g. `bubble-andreia-sem-doce.png`).

## Example output

| Field | Value |
|-------|-------|
| Name | Andreia |
| Text | Fiz 3 semanas sem comer doce depois da sessão |
| Time | 14:21 |
| Output | `bubble-andreia-sem-doce.png` |

The image looks like a real WhatsApp screenshot — no design tools needed.

## Trigger phrases

Use this skill when you say things like:

- "cria arte do depoimento"
- "gera balão de WhatsApp"
- "faz print estilo WhatsApp"
- "cria imagem de depoimento"
- "monta arte de testemunho"
- "transforma essa frase em imagem de WhatsApp"

## Requirements

- **Claude Code** (claude.ai/code)
- **Python 3** with **Pillow** (`pip3 install Pillow`)

Pillow is installed automatically if missing.

## Installation

Copy the `SKILL.md` file into your Claude skills directory:

```bash
# Clone this repo
git clone https://github.com/llbatan/whatsapp-bubble-art ~/.claude/skills/whatsapp-bubble-art
```

Or manually copy `SKILL.md` to `~/.claude/skills/whatsapp-bubble-art/SKILL.md`.

The skill also depends on `create_bubble.py` from the [whatsapp-mentoria-garimpo](https://github.com/llbatan/whatsapp-mentoria-garimpo) skill. Install that too:

```bash
git clone https://github.com/llbatan/whatsapp-mentoria-garimpo ~/.claude/skills/whatsapp-mentoria-garimpo
```

## Usage

Just talk to Claude naturally:

> "Cria uma arte de balão de WhatsApp com o depoimento da Karina: 'Finalmente quebrei os ciclos que me prendiam.' Horário: 21:36"

Claude will:
1. Choose a meaningful keyword from the testimonial (`quebrei-ciclos`)
2. Generate `bubble-karina-quebrei-ciclos.png` on your Desktop
3. Tell you exactly where the file is

## Visual style

The generated image faithfully reproduces the WhatsApp dark mode aesthetic:

- **8-color name palette** — same color logic WhatsApp uses internally (hash-derived, so consistent)
- **Auto-sized bubble** — expands to fit any text length
- **Authentic typography** — uses system Helvetica (macOS) or Liberation Sans (Linux)

## License

MIT — use freely, attribution appreciated.

---

*Built as a Claude Code skill for content creators, coaches, and marketers who want to turn client testimonials into beautiful social proof images instantly.*
