# Foldbench

A live paper-tray designer. Size the tray, check the folds in 3D and print a full-scale template that fits your paper.

[Open Foldbench](https://winterlabs.srv1165436.hstgr.cloud/foldbench/) · [Watch the 42-second film](https://winterlabs.srv1165436.hstgr.cloud/foldbench/watch.html) · [Read the project notes](projects/foldbench/README.md)

[![Foldbench film poster](projects/foldbench/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/foldbench/watch.html)

Built for [Silicon Valley Buildathon](https://silicon-valley-buildathon.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/foldbench/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/foldbench/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py foldbench
```

To test the hosted app and film playback, run `python test/flows.py foldbench --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/foldbench/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/foldbench/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/foldbench) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/foldbench.mp4) or read the [captions](projects/foldbench/captions.vtt). The film’s SHA-256 digest is `ad84de838a8a724e77188fa441322b62648b1498ab57f3b53eb840a23d88286a`.
