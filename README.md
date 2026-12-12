# Animated Login

Interactive login page with four characters that follow your cursor, lean while you type, look away when the password is shown, and frown when login fails.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

## What this is

A vanilla HTML/CSS/JS recreation of the character-driven login in the reference recording. Geometry and timing were measured frame by frame from the video. The page stays on the login card (no post-login dashboard).

## Character behaviour

| Moment | What you see |
| --- | --- |
| Arrival | Characters land with the measured intro keyframes |
| Idle | Eyes follow the pointer |
| Email | Group turns to the form; purple banana-leans as the address gets longer; orange becomes three dots |
| Password | Milder lean; purple vertical bar mouth |
| Reveal | Characters look away; orange closes its eyes; yellow beak flips left |
| Failed login | Sad faces, purple kink, yellow wavy beak; pose holds briefly |
| Success | Three hops and confetti (still on the login card) |

Demo auth: any valid email and a password of 8+ characters signs in. A password starting with `wrong` fails so you can see the sad pose.

## Reference

[original-b1e2856fed85bfb1db934e7f4802cad5.mp4](original-b1e2856fed85bfb1db934e7f4802cad5.mp4)

## Quick start

```bash
git clone https://github.com/Jithin-J-Nair/Animated-login.git
cd Animated-login
python3 -m http.server 4173
```

Open http://127.0.0.1:4173/

Test hooks: `?pose=idle|field|shy|sad|joy`, `?latency=0`, `?freeze=<ms>`.

## Project structure

```text
.
├── index.html
├── css/styles.css
├── js/scene.js      # measured character geometry + springs
├── js/form.js
├── js/app.js
├── js/confetti.js
├── assets/
├── original-b1e2856fed85bfb1db934e7f4802cad5.mp4
├── LICENSE
└── README.md
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md) before you open a pull request.

## License

[MIT](LICENSE) © 2026 Jithin J Nair

## Author

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair)
