# ConverGPT · When the tutor hears Tuesday

I built this 2023 voice tutoring experiment around the pause between speaking and hearing a reply. If a learner says “Thursday” and the tutor answers about Tuesday, did the learner make a mistake, or did the system mishear them?

[InteractiveUI](src/components/InteractiveUI.js#L133-L167) submits the transcript when listening stops. It saves the exchange for later turns. Automatic submission keeps conversation moving, but one recognition error can follow the learner into the next turn.

## A fictional repair sequence

| Stage | What to look for |
|---|---|
| Learner says “Could we meet on Thursday instead?” | Compare the spoken day with the transcript on screen. |
| Transcript reads “Tuesday” | The mismatch happened before a tutor response. Pause any judgment about language ability. |
| Learner clarifies “I meant Thursday” | Check whether the next written reply reflects the correction. |
| Reply shows Thursday but stays silent | Inspect voice initialization and playback separately. |

The last two steps describe a test I would run. I would also compare automatic submission with a brief chance to correct the transcript. The tradeoff is the extra pause on every accurate turn. Recognition accuracy, playback reliability and latency remain unmeasured.

<details>
<summary>Compare the two speech interfaces</summary>

```sh
npm ci && npm start
```

Follow `/gpt` in [the router](src/index.js) to [App](src/App.js). Compare the active [InteractiveUI](src/components/InteractiveUI.js) with [BetterUI](src/components/BetterUI.js), which submits the current transcript alone. [Mobius notes](README-mobius.md) cover a separate text-to-image experiment.

Check speech support and microphone permission before testing. A denied permission blocks input. Speech recognition and model services can transmit data off device. Use fictional phrases and keep credentials out of browser builds.

</details>

[Development journal (archive)](https://github.com/thechenyuzhang/virtual-assistant-gpt/blob/0937c229956e7898d7b8887f62e59348bbbb4436/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
