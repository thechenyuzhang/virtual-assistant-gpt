# ConverGPT • Spoken language practice

This browser prototype connects speech recognition, a conversation interface and read-aloud output. A learner can use a short exchange to inspect what the browser heard and how a response would sound.

## How it works

Follow `/gpt` in [the router](src/index.js) to [the app](src/App.js). Compare [BetterUI](src/components/BetterUI.js) with [InteractiveUI](src/components/InteractiveUI.js). The text-to-image concept has [separate notes](README-mobius.md).

Start the React client and inspect microphone permission handling before speaking. Use a synthetic phrase and check the browser’s speech-recognition support. Live recognition and model services may send data off device. Never embed a production key in the frontend.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The source includes speech input and playback flows. Browser support, recognition accuracy and response latency require a live session and were not measured.

Local verification covered syntax in 28 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[Development journal at the original revision](https://github.com/thechenyuzhang/virtual-assistant-gpt/blob/0937c229956e7898d7b8887f62e59348bbbb4436/README.md)
