# Lean Coffee Timer

[![CI](https://github.com/paulchiu/lean-coffee-timer/actions/workflows/ci.yml/badge.svg)](https://github.com/paulchiu/lean-coffee-timer/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/paulchiu/lean-coffee-timer/graph/badge.svg?token=FWQEFXSRBB)](https://codecov.io/gh/paulchiu/lean-coffee-timer)
[![License](https://img.shields.io/github/license/paulchiu/lean-coffee-timer)](https://github.com/paulchiu/lean-coffee-timer/blob/main/LICENSE)

A timer for [Lean Coffee](https://www.leancoffee.org) meetings, where the group picks topics and timeboxes each discussion.

## Usage

1. Set the time per topic (5 minutes by default) and the extension time (2 minutes by default).
2. Click "Start Discussion" to start the timer.
3. A beep sounds when time is running low, and an alarm sounds when it runs out.
4. Click "Extend" to add the extension time if the group wants to keep talking.
5. Click "Reset" to start again with the next topic.

There is a dark/light theme toggle, and the layout works on mobile.

## Development

Needs Node.js 24 or later.

```bash
git clone https://github.com/paulchiu/lean-coffee-timer.git
cd lean-coffee-timer
npm install
npm run dev
```

The dev server runs at http://localhost:5173. `npm run build` builds for production.

Built with [React](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Vite](https://vitejs.dev/), [Shadcn](https://ui.shadcn.com/), [Howler](https://howlerjs.com/) and [Lucide Icons](https://lucide.dev/).

## License

MIT
