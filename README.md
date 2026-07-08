# 🎭 Position Password

A deceptive login system where your **real password is a sequence of grid positions**, not the characters on screen. Even if someone watches you log in, they can never replicate it.

## How It Works

1. **Enrollment** — Enter a public decoy password (e.g. `A3bZ`), then click grid squares to define your **real position password** (e.g. `#5 → #12 → #3 → #18`).

2. **Login** — The grid is randomly reshuffled with new characters each time. You click your memorised positions. The characters at those positions appear in the input field — fooling onlookers into thinking that's the password.

3. **The trick** — An onlooker sees you type `A3bZ` (the characters that happen to be at your positions this round). They try those same characters — but the grid changed. The characters are now at different positions. They fail. You never do.

## Why It Works

| What | Password |
|------|----------|
| **What you tell people** | A decoy character string (e.g. `A3bZ`) |
| **What the system checks** | A sequence of grid positions (e.g. `#5 → #12 → #3 → #18`) |
| **What an onlooker sees** | Characters appearing in the password field |
| **What an onlooker misses** | Positions are randomised every single attempt |

## Try It

Open `index.html` in any browser. No build step, no dependencies.

### Live Demo

https://position-password-chengheerics-projects.vercel.app

### Deploy on Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/ChengHeEric/position-password)

Or deploy manually:

```bash
npm install -g vercel
vercel
```

Zero configuration — it's a static site.

## Security Notes

This is a **concept demo**, not a production authentication system. It demonstrates:

- **Shoulder-surfing resistance** — observing the login once reveals nothing
- **Replay attack prevention** — captured keystrokes/coordinates from one session are useless for the next
- **Social engineering protection** — even if you voluntarily tell someone your "password", they cannot use it

## License

MIT
