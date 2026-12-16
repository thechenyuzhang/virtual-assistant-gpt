# ConverGPT · Spoken language practice

This 2023 experiment treats turn-taking as part of the learning experience. A learner needs to know whether the browser is listening, the tutor is thinking or the reply is ready to hear.

## One phrase, three places to notice an error

Try a fictional practice line, “Could we meet on Thursday instead?” The transcript, the conversational reply and the audio each offer a different clue about what happened.

1. **Listen.** If the transcript says “Tuesday,” inspect recognition before judging the assistant's reply.
2. **Respond.** If the text is correct but the reply ignores the changed day, inspect what the conversation component sent.
3. **Play back.** If the reply is visible but silent, check voice availability and the speech playback path.

This makes the transcript useful as a diagnostic surface. It also gives the learner a chance to spot a misheard word before interpreting feedback.

## Implementation

Follow `/gpt` in [the router](src/index.js) to [the app](src/App.js). Compare [BetterUI](src/components/BetterUI.js) with [InteractiveUI](src/components/InteractiveUI.js). The text-to-image concept has [separate notes](README-mobius.md).

Start the React client and inspect microphone permission handling before speaking. Use a synthetic phrase and check the browser’s speech-recognition support. Live recognition and model services may send data off device. Never embed a production key in the frontend.

## Run locally

```sh
npm ci && npm start
```

## Prototype scope

The source includes speech input and playback flows. Browser support, recognition accuracy and response latency require a live session and were not measured.

## A small evaluation

Use the same invented phrase with two browser configurations. Record transcription, permission state, response availability and playback success separately. A denied microphone permission should be reported as a blocked input. Counting that case as incorrect pronunciation would misrepresent the learner.

[Development journal (archive)](https://github.com/thechenyuzhang/virtual-assistant-gpt/blob/0937c229956e7898d7b8887f62e59348bbbb4436/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
