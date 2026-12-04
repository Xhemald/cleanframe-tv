# CleanFrame

A quieter home screen for Samsung The Frame. Your apps, a photograph and the time, with an interface made for the TV remote.

![CleanFrame browser preview using the bundled Manrope font](docs/images/cleanframe-dock.jpg)

I built CleanFrame for one TV: my own Samsung The Frame, running Tizen. I'm sharing the code and setup notes as a starting point for other people to build on.

**Use it at your own risk.** The web launcher targets Tizen 5.0 and later for installation, with [owner reports](docs/compatibility.md) across several models. That minimum is not a promise that every device flow is verified. The TV setup scripts and native Home helpers still reflect specific computers and firmware, so adapt them and test on your own hardware.

I highly recommend forking it and building on top of it, ideally with a coding agent that can help you understand and adapt the setup. Start with the browser preview, make the interface your own, then work through TV installation when you're ready. Native Home/startup changes need particular care; the setup guide covers the risks and recovery steps.

## This fork — my TV customizations

This is a personal fork of CleanFrame set up for my **Samsung UN43TU7000FXZA** (TU7000, Tizen 5.5). This section records what I changed so I can rebuild or adapt it later. Machine-specific values (SDK path, certificate profile, app identity, TV address, serial/DUID, recovery baselines) stay in the git-ignored `.local/` and are never committed.

### Home screen
- **Dock — 6 apps, in order:** YouTube (opens TizenTube, ad-free — see below), Prime Video, Apple TV, Crunchyroll, Netflix, HBO Max.
- **Weather:** a live conditions pill centred at the top — New York City temperature and sky from Open-Meteo (free, no API key), refreshed every 15 minutes.
- **Wallpaper:** the *Ridgelines* set, rotating with the time of day.
- **Greeting:** a time-of-day line — "Good morning / afternoon / evening, X".
- **App Library** enabled (the *All apps* control on the Home bar).
- **Art Mode control removed** — it is a Samsung *Frame*-only feature (`org.tizen.art-app`) that this TU7000 does not have, so the button did nothing.

Where these live in the code:

| Change | Location |
| --- | --- |
| Dock contents and order | `DEFAULT_HOME` in `app/main.js` |
| Crunchyroll + HBO Max as known apps | `PRIMARY_APPS` in `app/main.js`; `IDS` / `NAME_BRANDS` in `app/device.js` |
| Greeting text and name | `GREETING_NAME` and the time-of-day helper in `app/main.js` |
| Replace older saved layout on reinstall | saved-layout key bumped to `cleanframe.home.v2` in `app/main.js` |
| Weather pill (New York City) | weather module + `fetchWeather()` in `app/main.js`; `.weather-chip` in `app/style.css`; `internet` privilege and Open-Meteo `<access>` in `app/config.xml` |
| YouTube tile opens TizenTube | `appId` of the `youtube` entry in `PRIMARY_APPS`, `app/main.js` |
| Art Mode control removed | `utils()` in `app/main.js` |

The Crunchyroll and HBO Max tiles bind to the real apps automatically once those are installed from the Samsung store (the launcher resolves them by name on next open).

### Ad-free YouTube (TizenTube)
The Home **YouTube** tile launches **TizenTube** (`xvvl3S1TT1.TizenTubeStandalone`), an ad-free YouTube client. I sideloaded the `TizenTubeOld.wgt` build (the one for Tizen 3–5.5), re-signed it with my own certificate (`tizen package -t wgt -s <profile>`) and installed it over SDB with `tizen install`. Samsung's own YouTube stays installed and still appears in *All apps*. For smoother playback, TizenTube's docs suggest setting the Developer-mode Host PC IP to `127.0.0.1` and rebooting once.

### Build, sign and install
Built and signed with my own certificate profile through Tizen Studio, then installed over SDB with `python scripts/tv.py install` and launched with `python scripts/tv.py launch`. The SDK path, certificate profile, app identity and TV address live only in the ignored `.local/` (`signing.json`, `device.json`).

### Native Home button and power-on — attempted, not kept (and why)
I tried the optional native Home-button redirect: a signed key-route package that adds an `override` `XF86Home` rule targeting CleanFrame. On this TU7000 it **installs cleanly but does not win** — the TV arbitrates the Home key through a root-owned priority policy (`/etc/tvctx-manager/`) that keeps Samsung's Smart Hub ahead of any added rule. Outranking it would require editing Samsung's protected system files, which is unsafe and off-limits, so I **rolled the package back to the exact pre-install state** (Samsung's own rules were never modified, and a read-only baseline of the key-rule table was captured first).

Power-on straight into CleanFrame has no safe path on this model either: "Autorun Last App" only resumes live TV, and the only true boot redirect is a boot-partition write that carries a factory-reset risk, which I deliberately avoided.

**Net result:** CleanFrame is a polished home-screen app I open from the Apps row. Deep system integration (physical Home button, power-on) isn't safely achievable on this locked-down 2020 model.

## Try the interface

You need Node.js 22.13+ (22 LTS), or 24+, and Python 3.10+ to run the browser preview.

```sh
git clone https://github.com/nthnclrk/CleanFrame.git
cd CleanFrame
npm ci
npm run dev:public
```

Open [localhost:4795/home/](http://localhost:4795/home/). Use the arrow keys, Enter and Escape, or click the controls. App launches and Samsung screens require a TV; the preview reports that limitation when you select them.

The public preview uses the included Manrope, Geist and Newsreader fonts.

## What you can change

- Choose a List or Dock layout, with icons, names or both.
- Use a photograph, light or dark background, with a simple 12-hour clock.
- Adjust typography, focus and glass materials through the same Settings interface.
- Choose and reorder Home apps; discover installed apps on the TV.
- Select from fifteen wallpapers and save your preferences locally.
- Open Settings → Samsung → Inputs to choose a discovered HDMI source.

The glass and blur are rendered ahead of time. The TV loads the finished images and uses transforms and opacity for focus feedback.

## Use a coding agent

Open this repo in a local coding agent and give it a bounded change:

```text
Read AGENTS.md, docs/development.md and docs/interaction-behaviour.md.
Help me adapt CleanFrame. Start with the public-font browser preview.
My first change is: <describe one change>.
Preserve remote navigation, saved preferences and the ES5 runtime.
Run the source checks and relevant browser checks. Show the result.
This task is browser-only: do not connect to a TV, sign or install a
package, or change Home/startup settings.
```

See [working with an agent](docs/for-agents.md) for the TV setup prompt and the distinction between UI work, app installation and native Home changes. An agent needs local computer access for TV work; a hosted chat cannot reach your TV merely by reading this repo.

## Put it on a TV

Use the staged [Samsung The Frame setup guide](docs/agent-tv-setup-guide.md) to understand the process used on my TV and adapt it to yours. It covers the remote's Developer Mode sequence, official Samsung tools, your own certificates and app identity, installation, visible checks and recovery.

The [latest release](https://github.com/nthnclrk/CleanFrame/releases/latest) includes an unsigned, public-font widget for inspection and adaptation. For your installation, build from source using your own identity in `.local/signing.json` and sign with your own certificates. The download is not a ready-to-install signed package.

Signing supports an ignored `.local/signing.json` based on `signing.example.json`: select your SDK, existing certificate profile and your own SDK-generated app identity. See [local signing setup](docs/development.md#local-tv-tools-and-signing). The TV installation commands and native Home helper still contain reference-machine assumptions. Your agent must check the installed-app IDs and each device stage with you. Installing the app and assigning the remote Home button are separate steps.

| Area | Evidence and limits |
| --- | --- |
| Reference hardware | Samsung QA55LS03DAWXXY / LS03D, firmware 2130.0, Tizen 9.0, 32-bit ARM |
| App installation | Signed installation and launch commands succeeded through 0.6.1. Latest rendering and remote feel still need physical observation. |
| App launch and Home | Netflix/YouTube launch and physical Home from Netflix were confirmed on the reference setup. |
| Still open | Normal power-on after streaming/Art Mode, corrected Smart Hub escape and native Art Mode destinations need definite physical checks. |
| Other TVs | Web installation target: Tizen 5.0+. See the attributed [device reports](docs/compatibility.md) for tested flows and omissions. Android TV, Google TV, LG webOS and Roku need separate implementations. |

The optional [2020 LS03T profile](scripts/native-home/frame-2020/README.md) supplies experimental owner-configured native source. It leaves the reference helper unchanged and is not an unattended installer.

The detailed [device record](docs/tv-status.md) separates observed results from SDK responses. Native Home/startup uses undocumented, guarded helpers; it is optional and can fail after firmware changes. Keep a recovery baseline before attempting that work. The app can be opened manually without it.

## Develop and check

```sh
npm run check
npm run check:tools
npx playwright install chromium
CLEANFRAME_PUBLIC_FONTS=1 npm run check:browser
npm run check:public
npm run export:public
```

`npm run check`, including its `check:device` command, runs only source checks and synthetic device-adapter tests. It never connects to a TV. The browser checks use isolated Chromium profiles and a loopback preview. They never contact a TV. The public export creates `dist/CleanFrame-public-unsigned.wgt`, with public fonts and notices. It needs your own identity and signing before installation. It does not certify asset redistribution rights or device compatibility.

| Location | Purpose |
| --- | --- |
| `app/` | Current packaged UI and runtime assets |
| `scripts/` | Preview, validation, asset generation and reference TV tools |
| [Development](docs/development.md) / [testing](docs/testing.md) | Runtime map, preferences, checks and device boundaries |
| [Assets](docs/assets.md) / [third-party notices](THIRD_PARTY_NOTICES.md) | Rendering recipes, font separation and asset provenance |
| [Asset sources](docs/asset-sources.md) | Photo credits and verification of the bundled third-party assets |
| `.local/`, `dist/` | Ignored private setup, recovery data, generated files and packages |

## Contribute

Fork it, experiment and build something that suits your TV. If you find a useful fix or improve the setup instructions, contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before a larger change. Reports should include model, firmware and the observed result, with private identifiers removed.

## Licence and credits

CleanFrame's original code and documentation use the [MIT licence](LICENSE). Fonts, photographs and logos retain their own terms; read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Paid Pangram binaries are excluded from Git and public exports. A local package may include them, so keep personal builds separate from public downloads.

The [release review](docs/public-release.md) records the publication checks. Third-party assets retain the terms listed in their notices. CleanFrame is an independent project with no Samsung or streaming-service affiliation.

[TV Detox](https://github.com/Ansub/tv-detox) is a useful example of making an agent-assisted TV project approachable. Its Android setup is a different implementation; the prompts and instructions here are written for CleanFrame and Tizen.
