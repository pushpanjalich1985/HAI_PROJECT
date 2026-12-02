# AI Virtual Teacher in VR — Solar System Classroom

A single-file A-Frame 1.5.0 WebXR experience. Everything after the tiny entry card is
inside the 3D planetarium: the miniature solar system, Ms. Nova, the quiz wall, and all
panels/buttons are 3D objects. There is no 2D fallback room.

## Run it

1. Put `index.html` on an **HTTPS** host (microphone access and WebXR require a secure context).
   - **Netlify:** drag the folder containing `index.html` into Netlify Drop, or connect a repo
     and use publish directory `.` — no build command.
   - **GitHub Pages:** push `index.html` to a repo, enable Pages (Deploy from a branch → main / root).
   - For local development, `python -m http.server 8000` then open `http://localhost:8000`.
     `localhost` is treated as secure, but a real headset needs HTTPS.
2. On the entry card, optionally paste a Gemini API key (kept in memory only — never stored or
   logged), then choose **Enter with AI Teacher** or **Enter Baseline**.

A-Frame loads from `aframe.io` with a jsDelivr fallback. If both CDNs fail, the entry card
shows an error instead of silently degrading to a fake 2D scene.

## Controls

| Action | Laptop | VR / WebXR |
|---|---|---|
| Look | click scene to pointer-lock, move mouse | head / controller |
| Move | WASD | thumbstick-forward + trigger teleport |
| Pick up / return planet | mouse click on planet | point + trigger |
| Talk to Ms. Nova | hold **Space** | hold **grip** button |
| Type a question | press **Enter**, type, Enter to send | in-world ASK panel buttons |
| Barge in | start talking while she speaks | start talking while she speaks |
| Hands-free listening | HANDS-FREE button in the control panel | same panel |
| Quiz | point at the wall-screen buttons | point at the wall-screen buttons |

Gaze-fuse cursor (1.2 s) is enabled automatically in VR if no controller is detected.
Quick questions, language (EN/HI), voice speed, quiz start, hands-free toggle and the
summary actions are all in-world holographic panels.

## Gemini key and model

The model name is defined once at the top of `index.html`:

```js
const GEMINI_MODEL = 'gemini-3.5-flash-lite';
```

If Google returns **404**, the in-world notice names the likely cause: that model id is not
available on the `v1beta` endpoint for this key/region. Change the single constant to a model
your key supports. With no key, on timeout, on bad JSON, or on any HTTP error, Ms. Nova uses
the offline answer engine. Replies must be JSON:
`{"answer":"…","pointAt":"<planet id>","action":"none|bring_closer|show_orbit|challenge"}`.
The last four conversation turns are sent as context so follow-up questions work.

## Testing in the WebXR emulator

1. In Chrome, install the **WebXR API Emulator** extension (or use Chrome DevTools WebXR
   emulation), open the page over `localhost`/HTTPS, and enable the emulator.
2. Choose a device with controllers, click **Enter with AI Teacher**, then click the
   **Enter VR** button in the bottom-right of the scene.
3. Emulate controller moves: trigger selects planets/buttons, grip starts push-to-talk,
   thumbstick-forward + trigger teleports. Check the status icon above Ms. Nova cycles
   through IDLE / LISTENING / THINKING / SPEAKING and that captions appear below her.
4. Test the no-controller path by hiding controllers in the emulator — the gaze cursor
   appears after ~2 s. Test Baseline with the same scene and quiz.

## Known limitations

- **Speech recognition does not work in most standalone headset browsers (e.g. Quest).**
  It is tested on laptop Chrome; in a headset use the in-world quick-question buttons.
- Browser TTS voices vary by OS. If no Hindi voice is installed, Ms. Nova speaks English
  and an in-world notice explains why. Speech recognition uses `en-IN` / `hi-IN`.
- Gemini calls need a network connection and a valid key; everything else works offline.
- `prefers-reduced-motion` disables orbital motion, bobbing and gesture animation; learning
  interactions stay available.
- WebXR requires HTTPS and a compatible browser; the experience does not pretend to be a
  website when WebXR is missing — laptop mouse-look + WASD is the intended desktop mode.

## Study data

Events are timestamped in memory and exported as CSV and JSON from the summary card.
A CSV is downloaded automatically before **New session**. The API key is never logged.

`session_start`, `mode_switch`, `question` (voice / typed / quick-button), `answer`
(engine used), `planet_pickup`, `planet_gaze_dwell`, `your_turn_attempt` (success / fail),
`proactive_prompt_triggered`, `quiz_answer`, `quiz_complete`, `speech_error`.
