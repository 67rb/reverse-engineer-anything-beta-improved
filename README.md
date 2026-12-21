# Reverse Engineer Anything — Local Analyzer

> **BETA:** an experimental, macOS-focused local web interface for selected REA workflows. It is not hosted and does not expose every REA command.

This project wraps a separately installed `rea` command to inspect JavaScript/Electron applications and capture public websites for analysis. It does not include or install REA itself.

## What it does

- Analyze a macOS app bundle, an `app.asar` file, or an extracted JavaScript/Electron app folder.
- Capture a public HTTP(S) website and analyze JavaScript loaded by up to five selected same-origin pages.
- Show page structure, screenshots, accessibility snapshots, network events, and REA's analysis findings.
- Optionally ask ChatGPT to explain the displayed findings.

Website page discovery reads up to 2 MiB of HTML from the starting page, follows up to four redirects, then selects links from that page's final origin. It does not discover routes that appear only after scripts run or menus are opened. Website capture does not sign in, submit forms, replay interactions, or inspect server-side code.

## Requirements

- macOS with Node.js 18 or newer.
- The separate REA CLI installed and available as `rea` in the Terminal session used to start this app. Confirm its installation with `rea --version`.
- For website capture, Google Chrome, Chromium, Brave, or Microsoft Edge installed in `/Applications`. The analyzer looks for the standard app executable inside those application bundles.
- For ChatGPT explanations, a network connection and a ChatGPT account that can authorize plan usage and access GPT-6 Luna. No OpenAI API key is used by this app.

App analysis needs Node.js and REA. The browser requirement applies to website capture. ChatGPT sign-in and explanations are optional.

## Install and run

Clone this repository, then start the launcher from its directory:

~~~sh
git clone https://github.com/67rb/reverse-engineer-anything-beta-improved.git
cd reverse-engineer-anything-beta-improved
zsh "./Start REA Website.command"
~~~

Keep the Terminal window open while using the app. Open the local URL printed in Terminal if it does not open automatically, then press Ctrl+C in that Terminal window to stop the server.

You can also start the server directly:

~~~sh
node server.mjs          # print the local URL without opening a browser
node server.mjs --open   # open the local URL with macOS's default browser
~~~

The default port is `4173`. Set `PORT` to try another port, for example `PORT=4174 node server.mjs`. If the chosen port is already in use, the server falls back to an available port and prints its URL. It listens only on `127.0.0.1`.

If REA is not found on `PATH`, set `REA_BIN` to the absolute path of the installed executable before starting the server:

~~~sh
REA_BIN="/absolute/path/to/rea" node server.mjs
~~~

The first time you choose **Continue with ChatGPT**, the system browser opens for sign-in and permission review. Return to the analyzer after authorizing usage. The account must have access to GPT-6 Luna for explanations to work.

## Privacy and network behavior

- App files and website captures are processed on this Mac. This wrapper does not upload the selected application files.
- Website capture starts a temporary browser session without saved cookies or local/session storage. The local proxy pins public IPv4 destinations and blocks private and local address ranges. IPv6-only website hosts are not supported.
- When you ask ChatGPT for an explanation, the question and up to 80,000 characters of the displayed REA output are sent to OpenAI. That output may include local file paths, website URLs, page text, or code excerpts. Review it before sending.
- ChatGPT OAuth credentials are stored in `~/Library/Application Support/REA Local Analyzer/chatgpt-credentials.json`, outside this repository. Do not commit that file or local analysis captures.
- The local server is intended for use on this Mac and is not configured for public or remote deployment.

## Checks and contributing

There is no package manager setup, build step, or automated test suite in this repository. The app uses Node.js built-ins and the installed REA executable. Before submitting a change, run syntax checks and a local smoke check:

~~~sh
node --check server.mjs
node --check public/app.js
node server.mjs
~~~

In another Terminal window, check the local health endpoint (replace the port if the server printed a different one):

~~~sh
curl http://127.0.0.1:4173/api/health
~~~

The response reports whether `rea` was found. For changes to analysis flows, also try an app bundle or public website in the UI; those checks require REA, and website capture additionally requires one of the supported browsers. Use `git diff --check` to catch whitespace errors before committing.

The wrapper calls `rea analyze-javascript-application`, `rea capture-browser-scenario`, and `rea export-web-scripts`, and depends on the JSON formats those commands return. Incompatible REA versions can fail an analysis; the website workflow reports an unexpected capture or export shape when it detects one.
