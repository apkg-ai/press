# Image prompts for the apkg launch article

Prompts here are designed to feed an AI image tool (Midjourney v6+, GPT-Image-1, Imagen 3, or Flux). Each one notes which tool tends to handle that kind of image best.

**Brand constraints to keep consistent across all images:**
- Background: near-black (`#171717`)
- Foreground: white / light gray
- Optional accent: a single color, used sparingly (suggest a muted electric blue `#4F8AFF` or a warm amber `#F5A623` — pick one and stick with it)
- Aesthetic: minimal, geometric, technical-but-not-clinical, no decorative noise
- Type: when type is rendered in the image, use a clean geometric sans-serif (Inter, IBM Plex Sans, or system-ui)
- No: stock-photo people, gradients, glow effects, AI-art-cliché lighting, "data flowing through a network" tropes

Aspect ratios:
- **Hero**: 1200×630 (also doubles as the OpenGraph card for Medium/dev.to/LinkedIn/Twitter)
- **In-article diagram**: 1600×900 or 16:9
- **Square accent**: 1024×1024 if needed for LinkedIn carousel or X attached image

---

## 1. Hero / banner — `hero.png`

**Goal:** Top of the article. Sets tone. Doubles as the social-share thumbnail.

**Concept:** A single package box at the center, three thin lines fanning out to three minimal labeled folders (`.claude/`, `.cursor/`, `.codex/`). The composition tells the entire value prop at a glance.

**Best tool:** Flux or GPT-Image-1 (both render small typography reasonably well). If using Midjourney, generate without the folder labels and add them in Figma after.

**Prompt:**

> Minimal technical illustration, isometric or flat geometric style. A single dark package box with rounded corners sits at center-left, white outline on a near-black background (#171717). From the box, three thin clean lines extend rightward to three small folder icons arranged vertically, each folder labeled in small white sans-serif type: `.claude/`, `.cursor/`, `.codex/`. Subtle muted blue accent on the connection lines. Generous negative space. No people, no decorative gradients, no glow. Aspect ratio 1200×630. Style references: Stripe documentation diagrams, Linear's marketing site, IBM design language.

**Negative / avoid:** "AI", glowing nodes, neural network mesh, futuristic cityscapes, isometric servers, hands typing on keyboards.

**Post-processing:** If the AI mangles the folder labels (likely), regenerate without text and add `.claude/` / `.cursor/` / `.codex/` as overlay text in Figma.

---

## 2. The "Here's what's different" diagram — `cross-tool-fanout.png`

**Goal:** Sits inside the "Install one" section. Single image that explains cross-tool fan-out — which is the hardest concept to convey in prose.

**Concept:** Left side: a terminal command. Arrow. Right side: same package landing in three folders simultaneously.

**Best tool:** GPT-Image-1 or hand-built in Figma. (Honestly, this one is likely cleaner if you build it manually rather than generating it — text fidelity matters here.)

**Prompt (if you do generate it):**

> Flat technical diagram, near-black background (#171717), white and light-gray elements, single muted blue accent. Left side: a terminal window showing the command `apkg add @sheplu/code-reviewer` in monospace type, no shell prompt decoration. Center: a single horizontal arrow. Right side: three folder icons stacked vertically, labeled `.claude/skills/`, `.cursor/skills/`, `.codex/skills/`. A small package icon appears inside each folder, identical, indicating the same package landed in all three. Clean, geometric, no shadows or 3D effects. 1600×900. Reference style: Stripe docs, Linear, Vercel dashboard.

**Recommended alternative:** build it in Figma in 20 minutes — the AI route will likely require multiple iterations to get the text right.

---

## 3. Open Graph / social card — `og-card.png`

**Goal:** The thumbnail that appears when someone shares the article URL on Twitter, LinkedIn, Slack, Discord, etc. Has to read at small size.

**Concept:** Big "apkg" wordmark + one-line tagline. Almost no other detail.

**Best tool:** Build in Figma (the safest option — image AI tools cannot reliably render specific wordmark typography). If you must generate, use GPT-Image-1.

**Prompt (generate-it-anyway version):**

> Social media card, 1200×630, near-black background (#171717). The word "apkg" rendered in large white lowercase geometric sans-serif type, slightly left of center, taking up about 40% of the image height. Below it in smaller white type: "the package manager for AI tooling". Top-left corner: a small white square with rounded corners containing a white capital "A" (the apkg logo mark). Bottom-right: small light-gray text reading "apkg.ai". Generous negative space. No decorative elements, no patterns, no people.

**Recommended:** build in Figma. Generation will struggle with the precise wordmark.

---

## 4. The DIY-CLI failure-mode illustration — `before-apkg.png` (optional)

**Goal:** Sits inside the "You've probably seen this before" section as visual humor / recognition. Skip if you can't get the tone right — better no image than a cringe one.

**Concept:** A "Rube Goldberg" diagram of the home-grown setup: GitHub repo → hand-rolled CLI → Slack announcements → screenshots in Notion → confused developer.

**Best tool:** Midjourney v6+ or Flux (better at illustration / hand-drawn-feeling output).

**Prompt:**

> Single-panel hand-drawn-style technical illustration on a near-black background (#171717), white and light-gray line work, one muted color accent. A Rube Goldberg contraption: on the left, a "central GitHub repo" box with markdown files spilling out. A pipe leads to a small home-rolled "CLI" terminal box, then to a Slack window with a notification bubble reading "v2 deployed!!", then to a Notion page titled "prompts I like" with screenshots taped to it. On the right, a small confused developer figure (faceless, geometric, not photorealistic) shrugs. Whimsical but technical. No text inside the diagram apart from the labels mentioned. 1600×900. Style: xkcd meets Stripe docs.

**Negative:** photorealistic people, anime, 3D, detailed faces, complex backgrounds.

---

## 5. Registry screenshot — `registry-screenshot.png` (do not generate)

**Goal:** Show that apkg.ai is real and looks good.

**How to make it:**
1. Go to [apkg.ai](https://apkg.ai) in a clean browser window (no extensions, hide bookmarks bar).
2. Use a 16:9 viewport (resize browser to ~1600×900).
3. Take a screenshot of the homepage with the "trending" or "recently published" packages visible.
4. Crop out the browser chrome (no URL bar, no tabs).
5. Optionally: light vignette or rounded corners (8px) for visual softness.

**Do not** AI-generate this — viewers will spot a fake registry instantly.

---

## Suggested placement in the article

| Image | Location |
|-------|----------|
| `hero.png` | Top of the article, between the dekline (line 3) and the lede (line 7). Also use as OG image. |
| `cross-tool-fanout.png` | After the "Here's what's different" paragraph in the "Install one" section. |
| `registry-screenshot.png` | After the "What ships today" bullet list, OR after the "Try it" section. |
| `before-apkg.png` (optional) | Inside "You've probably seen this before", between the two paragraphs. |
| `og-card.png` | Not embedded in the article — used as the OpenGraph meta tag for Medium/dev.to/personal blog. |

## Markdown insertion syntax

```markdown
![Hero — apkg fans a single package out to .claude/, .cursor/, and .codex/](images/hero.png)
```

GitHub renders relative paths from the same folder, so `images/hero.png` works as long as the article's `README.md` is at `articles/apkg-launch/README.md` and the image at `articles/apkg-launch/images/hero.png`.

## Quick budget check

If you're paying for image generations, prioritize in this order:
1. `hero.png` — highest ROI, also the OG card.
2. `cross-tool-fanout.png` — clarifies the value prop.
3. `registry-screenshot.png` — free, just a screenshot.
4. `before-apkg.png` — nice-to-have, skip if budget or tone is uncertain.
5. `og-card.png` — only if you need a separate one from `hero.png`.
