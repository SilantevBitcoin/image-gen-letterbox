# image-gen-letterbox

A [Claude Code](https://claude.com/claude-code) skill that teaches the assistant how to generate images in **non-standard aspect ratios** (YouTube banners, Twitter/X headers, LinkedIn banners, ultra-wide or ultra-tall formats) via Gemini / nano-banana / gemini-3-pro-image-preview and similar "Banana" family image models.

## The problem

Gemini image models only accept a fixed set of aspect ratios:

```
1:1   16:9   9:16   4:3   3:4
```

Ask for anything else and the model:

1. Silently picks the nearest supported ratio and ignores your intended framing.
2. "Creatively" regenerates the scene and destroys the composition you wanted to preserve.
3. Stops honoring spatial instructions in the prompt ("top-left corner", "right third", ...) because it's reasoning about its own frame, not yours.

So a YouTube channel banner at 2560×423 (≈ 6:1), a Twitter header at 1500×500 (3:1), or any other non-standard shape simply does not work out of the box.

## The fix (letterbox trick)

Always work inside a standard ratio:

1. Pick the standard ratio that contains your target with the least padding (16:9 for ultra-wide, 9:16 for ultra-tall, ...).
2. Pad every input image (base, style references) up to the chosen standard ratio with solid black bands.
3. Tell the model explicitly that the black bands are padding and must stay empty.
4. Run generation at the standard ratio.
5. Resize the result back to your letterbox canvas size.
6. Crop out the central strip / column — that's your final image at exactly the target size.

The skill contains the full algorithm, sample code, failure modes, and anti-patterns.

## Install

Drop the folder into your Claude Code skills directory:

```bash
cd ~/.claude/skills
git clone https://github.com/SilantevBitcoin/image-gen-letterbox.git
```

Claude Code will pick up `SKILL.md` on the next conversation and trigger it automatically when the target aspect ratio is non-standard.

To verify:

```
ls ~/.claude/skills/image-gen-letterbox
# SKILL.md  README.md  LICENSE
```

## Triggers

The skill fires automatically when Claude is about to call a Gemini image model and the target aspect ratio is outside `{1:1, 16:9, 9:16, 4:3, 3:4}`. Common real-world triggers:

| Format               | Size       | Ratio  |
| -------------------- | ---------- | ------ |
| YouTube banner       | 2560×423   | ≈ 6:1  |
| Twitter / X header   | 1500×500   | 3:1    |
| LinkedIn banner      | 1584×396   | 4:1    |
| Ultra-wide cinematic | custom     | > 16:9 |
| Tall story strip     | custom     | > 9:16 |

## License

MIT — see [LICENSE](LICENSE).
