# SVG Diagram for Obsidian

![SVG Diagram templates in Obsidian](assets/cover.png)

Add polished diagrams to your notes. Browse every SVG Diagram template (funnels, pyramids, cycles, roadmaps, frameworks, charts and more), restyle its example with your own title, style, font and accent, and add it to the current note. Or describe an idea and let AI draw it, with 10 free AI generations per installation.

Each diagram is saved as a standalone `.svg` file in your attachments folder and embedded at the cursor. Fonts are embedded in the file, so it looks the same in light and dark themes, on other devices, and outside Obsidian.

## Use it

1. Run **SVG Diagram: Create diagram** from the command palette, or select the diagram icon in the ribbon.
2. Search or filter the **Templates** and pick one. Changes to its title, style, font and accent apply as you make them.
3. Select **Add to note**. In Reading view, or with no note open, the file is saved without an embed.

## Network use and privacy

The plugin needs an internet connection. Nothing from your vault is read or sent.

- **Templates**: the template list, preview images and example renders come from `https://svgdiagram.ai/rest/v1/designs`. A render request contains only the template ID and your chosen title, style, font and accent. No account or allowance is involved.
- **AI generation** is optional and off until you tick the consent box each session. It sends your prompt and a random installation ID to `https://svgdiagram.ai/rest/v1/obsidian`. The installation ID is created on first use, stored in this plugin's `data.json`, and only counts your free generations. Each installation gets 10 successful AI generations; failed generations are not counted.
- The plugin has no payments, ads or telemetry. svgdiagram.ai offers paid plans on its website, but they are not needed for this plugin, and templates stay free.
- The service keeps prompts, generated diagrams and the installation ID to deliver the result and enforce the allowance. See the [privacy policy](https://svgdiagram.ai/privacy) and [terms](https://svgdiagram.ai/terms).

## Build from source

Requires [Bun](https://bun.sh). This repository contains the complete plain JavaScript and Vue source, including the shared template browser and the engine helpers it uses.

```sh
bun install --frozen-lockfile --ignore-scripts
bun run build
```

The build writes `main.js` and `styles.css` next to `manifest.json`.

## License

GPL-2.0-or-later. Vue is MIT; see `LICENSES/`.

Support: support@svgdiagram.ai · Made by Tony Zedginidze · https://svgdiagram.ai
