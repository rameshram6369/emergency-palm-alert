# Emergency Palm Alert

Hold an **open palm** to your webcam for 2 seconds and the page sends an **alert email**. Everything runs in the browser.

**Learning project.** Built by modifying a hand sign + age/gender detection page into a simple emergency alert demo.

**Live demo:** https://rameshram6369.github.io/emergency-palm-alert/

## Demo video

<video src="https://github.com/rameshram6369/emergency-palm-alert/raw/main/demo.mp4" controls width="720"></video>

Demo video, 53 seconds, with voiceover. Direct link: https://github.com/rameshram6369/emergency-palm-alert/blob/main/demo.mp4

## What is real and what is simulated

| Part | Status |
|------|--------|
| Hand detection (MediaPipe Hands, in the browser) | Real |
| Alert email to one address | **Real** (sent through FormSubmit.co) |
| Phone call | **SIMULATED**. Only a line in the on-screen log. Nothing is dialled. |
| SMS | **SIMULATED**. Only a line in the on-screen log. Nothing is sent. |

Real calls and SMS need a paid service, so they are not part of this project.

## How it works

1. Webcam frames go to MediaPipe Hands. A simple rule on the 21 hand points decides which sign it is (this rule came from the original page).
2. If the sign is "Open Palm" for about 60 frames in a row (about 2 seconds), the emergency fires.
3. The page logs the simulated call and SMS, then sends the email with one `fetch` call to FormSubmit.co.
4. Safety: the **Armed** switch turns it off, and at most one alert goes out per minute.

The **Send test alert** button runs the same steps without a camera.

## Limits (honest)

- The palm rule is a geometry heuristic. Lighting, angle or a half-open hand can fool it. Test it before you trust it.
- The email goes to one fixed address set in `index.html` (`ALERT_EMAIL`). Change it to use your own. The first send to a new address needs a one-time activation click from an email FormSubmit sends.
- Needs internet (CDN libraries and FormSubmit) and camera permission. Use the https live link, since browsers block the camera on plain http.
- Not a real safety device. Do not rely on it in a real emergency.

## Run it yourself

Open `index.html` through a web server or GitHub Pages (camera needs https or localhost). Add `#dryrun` to the URL to skip the real email while testing.

## Credits

Original hand sign + age/gender page by the repo owner, modified here. Libraries: MediaPipe Hands, face-api.js, Tailwind CSS, Font Awesome (all loaded from CDNs).
