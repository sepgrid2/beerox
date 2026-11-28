# Beerox 3D

Beerox is a 3D character that lives in a single HTML page. She has curly hair that moves, big eyes, one of them with a black pupil that follows your finger or mouse, six emotions with smooth transitions, and a chat powered by Gemini. Whenever she talks, she introduces herself as Beerox.

Live page: https://sepgrid2.github.io/beerox/

There is nothing to install. The whole project is one file, `index.html` (about 5 MB), with the 3D model and texture embedded inside. It uses no external libraries.

## What she does

- **3D model** rendered with WebGL2, built from the original `Untitled.glb` file.
- **Animated hair**: a constant sway, inertia (the curls lag behind and bounce when the head moves) and a different hair movement for each emotion.
- **Six emotions**: Neutral, Happy, Sad, Surprised, Listening, Thinking. Each one has its own head pose, gaze, eyelids and pupil size. Switching between them is a cross-fade of about half a second, with a small kick to the hair.
  - **Sad**: the curls on the sides stretch downward and hang toward the shoulders, while the face keeps its size.
- **Eyes**: the pupil follows the mouse or touch, always stays inside the eye, and she blinks from time to time.
- **Chat** with Beerox through Gemini. She always answers as a girl and never calls herself a robot. In her first reply, or when you ask who she is or about her emotions or hair, she starts with "Hi, I am Beerox!" and goes on from there. While she thinks or replies, her emotion changes by itself.
- **Sound**: a babble sound that is different for each emotion and for her replies. The speaker icon next to the text box turns sound on or off.
- **Voice input** with the Speak button, where the browser supports dictation.
- **Emotion buttons** are six icons with small labels. The active one is highlighted in orange.

## How to use it

1. Open `index.html` in a modern browser (Safari, Chrome, Edge, Firefox), or open the live page above.
2. Tap an emotion icon to change her state.
3. To chat, type your Gemini API key in the "Gemini API key" field and press Save. Then write a message and press Send.

### Gemini API key

You can get a free key from Google AI Studio. The key is saved only in the browser of whoever enters it (in the browser's local storage) and goes directly to Google. It is not written in the file and does not pass through any other server. The default model is `gemini-flash-lite-latest`; you can change it in the field next to the key.

## Publish on GitHub Pages

1. Create a repository and upload the files to the main folder: `index.html`, `preview.png`, `icon-180.png`, `favicon.png` and `README.md`. The page file must be named `index.html`.
2. Go to Settings, then Pages. Choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save. (If you picked the "Static HTML" workflow instead, set the source to "GitHub Actions" and wait for the job in the Actions tab to turn green.)
3. After a minute or two the site is live at `https://YOUR-USER.github.io/YOUR-REPO/`.
4. On iPhone, open it in Safari, tap Share, then "Add to Home Screen" to use it like an app.

Note: with GitHub Pages the site is public even if the repository is private (except on Enterprise plans). For password protection you can use Cloudflare Pages with Access, or Netlify with a password.

### Link preview and icons

The page includes the tags needed for link previews and icons:

- `preview.png` (1200 x 630) is the image shown when the link is shared, for example on WhatsApp.
- `icon-180.png` is the icon for the iPhone home screen, and `favicon.png` is the browser tab icon.
- The tags in `index.html` point to the live address above. If you publish on another address, change the `og:url` and `og:image` lines in the `<head>`.
- WhatsApp remembers the first preview it saw for a link for a long time. To force a refresh, add `?v=2` to the end of the link.

## Embedding in other sites

- **Plain iframe** (for example on Wix, with an "Embed a site" or "Embed code" element):

  ```html
  <iframe src="https://sepgrid2.github.io/beerox/" width="100%" height="100%" style="border:0" allow="autoplay; microphone"></iframe>
  ```

  A size of about 460 x 700 pixels works well on desktop. The microphone (Speak) may be blocked inside a frame depending on the host.
- **Canva**: in a Canva Website, use Elements, then Embed, and paste the live link. The frame is interactive only when the site is published or previewed.

## Phone and embedded frames

- **Dark theme** on phones, with larger and brighter text.
- **Keyboard**: opened directly in the browser, the image stays fixed at the top and only the text box rises with the keyboard. Tapping the image closes the keyboard. While typing, the emotion icons and the API key box hide to leave room for the messages.
- **Inside a frame (iframe)** the browser cannot tell the page how tall the keyboard is. On touch devices the page therefore uses a compact layout: smaller image, messages, text box, and below them the emotion icons and the key box. On desktop a frame uses the normal layout.
- **Sound on iPhone**: audio starts after the first tap on the page. With the silent switch on, some iPhones can mute the page. If you hear nothing, check the switch, the volume and the speaker icon.

## How it is built

Everything is in `index.html`:

- **Model**: compact geometry (positions, normals, UVs, indices) plus a JPEG texture, encoded in base64. The head and hair are one mesh; the two eyes and the pupil are separate objects.
- **Hair**: the shader moves the vertices with two layers of waves (large and slow, plus a small vibration for each curl). Outer curls move more than the ones near the head, and curls near the eyes move much less so they do not cover them. A spring simulates inertia. A per-vertex weight, computed from the color of the texture, tells hair apart from the head so the face never deforms.
- **Eyelids**: painted on the eye spheres by the shader.
- **Emotions**: parameters for each state (pose, hair, eyes) blended with a cross-fade.
- **Audio**: synthesis with Web Audio (no audio files), with a gain stage and a limiter.

## Things you can change

In the code inside `index.html`:

- `PUPIL_EYE`: which eye has the pupil (`1` = right side of the screen, `0` = left side).
- The gaze limit: the value `.52` in the line that computes `L`, to let the pupil move more or less.
- How much the face changes size between emotions: the `.2` factor in the head scale. At `0` the face never changes size.
- How long the curls get in the Sad state: the `0.75` factor and the `0.22` cap in the line that computes `hang`.
- The emotion parameters: the `P` object (hair amplitude, droop, gaze, eyelids, pupil, curl length) and the `pose` function (head movement).
- The default Gemini model: `gemini-flash-lite-latest`.
- Beerox's personality: the `RULES` text, which tells Gemini her name, how she speaks and when to introduce herself.

## Known limits

- WebGL2 is required (all modern browsers).
- The model has no bones or morph targets, so the hair moves only through the shader and has no real physics. The long curls in the Sad state are the existing curls stretched downward, not true spirals.
- The voice is only the babble: she does not read her replies aloud.
- Inside third-party apps (Canva and similar) the keyboard, sound and microphone depend on how the app embeds the page.
