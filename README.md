# opencode-translate-ko

Korean ↔ English translation bridge for [opencode](https://opencode.ai).

You type in Korean. The plugin translates your message to English before
sending it to the main model (so the model gets cleaner English context),
then translates the model's English reply back to Korean before showing it
to you.

```
You (Korean)
   │ chat.message hook → Anthropic Haiku → English
   ▼
Main model (e.g. opencode/claude-opus-4-7)  ← sees English only
   │
   ▼ experimental.text.complete hook → Anthropic Haiku → Korean
You (Korean)
```

Code blocks, inline code, and URLs are masked before translation and
restored after, so the translator never rewrites your code.

## Requirements

- opencode `>= 1.15`
- An Anthropic API key (used only for translation, via `claude-haiku-4-5`)

The main coding model is whatever you already have configured in opencode
(e.g. `opencode/claude-opus-4-7`). The plugin does not change it.

## Installation

1. Save the plugin file to your global opencode plugins directory:

   ```sh
   mkdir -p ~/.config/opencode/plugins
   curl -fsSL https://raw.githubusercontent.com/42tape/opencode-translate-ko/main/translate-ko.ts \
     -o ~/.config/opencode/plugins/translate-ko.ts
   ```

   Or for a single project, save it to `.opencode/plugins/translate-ko.ts`
   in the project root.

2. Install the plugin SDK in your opencode config directory (one-time):

   ```sh
   cd ~/.config/opencode
   npm init -y >/dev/null
   npm install @opencode-ai/plugin
   ```

3. Set your Anthropic API key:

   ```sh
   export ANTHROPIC_API_KEY=sk-ant-...
   ```

   Add it to your shell rc file (`~/.zshrc`, `~/.bashrc`) to persist.

4. Restart opencode.

That's it. opencode auto-loads any `.ts` / `.js` file under
`~/.config/opencode/plugins/` or `.opencode/plugins/` at startup.

## Notes

- Every user message and every assistant text reply is sent to Anthropic
  Haiku for translation. This adds extra token cost on top of your main
  model usage.
- If `ANTHROPIC_API_KEY` is not set, the plugin silently passes text
  through untranslated — opencode keeps working, just without translation.
- If the assistant reply already contains any Hangul, the en→ko step is
  skipped to avoid double-translating mixed text.

## License

[The Unlicense](./LICENSE) — public domain, do whatever you want.
