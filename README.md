<p align="center">
  <a href="https://hollowbit.dev/writeshaper/"><img src="assets/icon.png" width="96" height="96" alt="Writeshaper icon"></a>
</p>

<h1 align="center">Writeshaper</h1>

<p align="center"><b>Fix your writing in any app, privately.</b></p>
<p align="center">A free, offline writing assistant for Mac and Windows. Your text is never uploaded.</p>

<p align="center">
  <a href="https://github.com/hollowbit-dev/writeshaper/releases/latest"><img src="https://img.shields.io/github/v/release/hollowbit-dev/writeshaper?style=flat-square&label=release&color=5b6cff" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/price-free-22c55e?style=flat-square" alt="Free">
  <img src="https://img.shields.io/badge/platform-Mac_%2B_Windows-555?style=flat-square" alt="Platforms">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-a78bfa?style=flat-square" alt="MIT licence"></a>
</p>

<p align="center">
  <a href="https://hollowbit.dev/writeshaper/download.html"><img src="https://img.shields.io/badge/Download-Free-2563eb?style=for-the-badge" alt="Download Writeshaper for free"></a>
</p>

<p align="center"><img src="docs/img/app-write.webp" width="880" alt="Writeshaper underlining mistakes in a message, with a suggestion for each fix"></p>

## What it does

Select text anywhere, press **⌥ Space** (Mac) or **Alt + Shift + Space** (Windows), and Writeshaper fixes the mistakes, or makes it clearer, shorter, friendlier or more professional, or translates it. **Replace** pastes the new version back. The Write tab checks as you type.

## Privacy

Everything runs on your own computer: the writing model ([Qwen3.5 4B](https://huggingface.co/Qwen), Apache 2.0) runs locally with [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT). Your text is never uploaded.

## Install

Get the installer from the [website](https://hollowbit.dev/writeshaper/download.html) or the [latest release](https://github.com/hollowbit-dev/writeshaper/releases/latest).

- **Mac:** open the .dmg and drag Writeshaper to Applications. The first time, right-click it and choose **Open**, because the app isn't signed yet.
- **Windows:** run the installer. If SmartScreen appears, click **More info**, then **Run anyway**.

With Homebrew:

```sh
brew tap hollowbit-dev/tap
brew trust hollowbit-dev/tap
brew install --cask writeshaper
```

## Develop

```bash
npm install
npm run llama      # downloads the llama.cpp server builds into vendor/
npm start          # or: npm run demo (made-up answers, no model needed)
npm test           # engine + end-to-end + packaged app (needs the model downloaded)
npm run accuracy   # 12 sentences with known mistakes
npm run dist       # Mac (arm64 + Intel) and Windows installers
npm run site       # builds the website into docs/
```

## More free apps from Hollowbit

- **[Melodyshaper](https://hollowbit.dev/melodyshaper/)**: hum a tune, make a song
- **[Clipshaper](https://hollowbit.dev/clipshaper/)**: long videos to short clips
- **[Captionshaper](https://hollowbit.dev/captionshaper/)**: offline auto subtitles
- **[Lightshaper](https://hollowbit.dev/lightshaper/)**: free photo editor
- **[Fileshaper](https://hollowbit.dev/fileshaper/)**: compress, convert, sign PDFs
- **[Moveshaper](https://hollowbit.dev/moveshaper/)**: move to a new computer
- **[Diskshaper](https://hollowbit.dev/diskshaper/)**: clean up storage
- **[Startshaper](https://hollowbit.dev/startshaper/)**: find out why your PC is slow
- **[Fuseduo](https://fuseduo.com/)**: automate your Mac apps

## Licence

MIT.

---

<p align="center"><sub>Made by <a href="https://hollowbit.dev">Hollowbit Studio</a>. If Writeshaper helped you, a ⭐ helps other people find it.</sub></p>

Also from the maker: [Mendrail](https://mendrail.com/check), a free break test for apps built with AI tools.
