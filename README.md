# johnwils/homebrew-tap

Homebrew tap for Index9 Mac apps. Index9 is a small Mac software studio: https://index9.dev

## Windrose: fan control for Apple Silicon

```sh
brew install --cask johnwils/tap/windrose
```

- Sets fan speed from temperature curves on Apple Silicon Macs with fans.
- Fans return to macOS control on quit, sleep or crash.
- Requires macOS 13.3 or later.
- Measured on an M1 Max. Control confirmed on an M2 Pro and an M4. Index9 has not checked every model.
- Fanless MacBook Airs have no fans to control. Intel Macs are not supported.
- On some Macs the firmware refuses fan control. Windrose reports the refusal and gives the fans back to macOS.
- Notarized, Developer ID signed, updates through Sparkle.

Docs, download and pricing: https://index9.dev/windrose
Fan control for local AI workloads: https://index9.dev/windrose/local-ai
Comparison with TG Pro: https://index9.dev/windrose/vs-tg-pro

## Whetstone: prompt optimizer for Mac

Whetstone is a direct download. There is no cask. Get the notarized DMG at https://index9.dev/whetstone

- Menu-bar panel. Paste a draft, run one rewrite for the model you use, read it beside the draft.
- Bring your own API key. Text goes from your Mac to the provider you choose. Index9 does not proxy it.
- Requires macOS 15 or later.
- Built-in Optimize presets for GPT, Claude, Gemini and Grok.

Docs, download and pricing: https://index9.dev/whetstone
BYOK details: https://index9.dev/whetstone/byok-prompt-optimizer
Model presets: https://index9.dev/whetstone/model-presets

## Tap usage

```sh
brew tap johnwils/tap
brew install --cask windrose
brew upgrade --cask windrose
brew uninstall --cask windrose
```

Pricing and trial terms for both apps: https://index9.dev/pricing.json
Support: support@index9.dev
