<a href="https://paulcreates.online">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/portrait-banner-dark.png">
    <img src="assets/portrait-banner-light.png" width="100%" alt="Libraries for digital twins and small devices. Portrait of Adarrsh Paul in sunglasses on an orange sunburst.">
  </picture>
</a>

<h1 align="center">Hi, I'm Adarrsh 👋</h1>

<p align="center">Senior Software Engineer at Siemens · Bengaluru 🇮🇳 · Rust, TypeScript and Python</p>

<p align="center">
  <a href="https://paulcreates.online"><img src="assets/link-site.svg" alt="paulcreates.online"></a>
  <a href="https://www.npmjs.com/~adarrsh_dev"><img src="assets/link-npm.svg" alt="npm"></a>
  <a href="https://www.linkedin.com/in/adarrsh-paul/"><img src="assets/link-linkedin.svg" alt="LinkedIn"></a>
  <a href="https://paulcreates.online/Adarrsh-Paul-Resume.pdf"><img src="assets/link-resume.svg" alt="Résumé"></a>
  <a href="mailto:adarrshdeveloper@gmail.com"><img src="assets/link-email.svg" alt="Email"></a>
</p>

- 🏭 7 years in software, now in process automation at **Siemens**: sensors, telemetry and firmware updates on AWS
- 📦 On my own time: **[aasx-voyager](https://github.com/adarrshpaul/aasx-voyager)** for digital twins and **[coap-verified](https://github.com/adarrshpaul/coap-verified)** for small devices
- ✍️ I [write about what I measure](https://paulcreates.online/blog)

<p align="center"><img src="assets/stack.svg" alt="Rust, WebAssembly, TypeScript, Python, Node.js, Angular, React, AWS and Cloudflare"></p>

## 📦 aasx-parser and aasx-viewer

An `.aasx` file holds the digital twin of a machine: its nameplate, technical data and manuals (the Asset Administration Shell, IEC 63278). These packages open one in JavaScript and show it on a page.

```bash
npx aasx-parser sample -o demo.aasx           # make a sample file
npx aasx-parser inspect demo.aasx             # list what's inside
npx aasx-parser to-json demo.aasx -o env.json # export it as JSON
```

<a href="https://aasx.paulcreates.online/"><img src="assets/aasx.jpg" width="100%" alt="An AASX file open in the online viewer, showing the manufacturer name on a sample digital nameplate"></a>

- **[aasx-parser](https://www.npmjs.com/package/aasx-parser)** reads the file in Node.js, browsers and Cloudflare Workers. It's Rust compiled to WebAssembly, and the file is never uploaded.
- **[aasx-viewer](https://www.npmjs.com/package/aasx-viewer)** is a web component for React, Angular, Vue, Svelte and plain HTML.
- **[aasx-viewmodel](https://www.npmjs.com/package/aasx-viewmodel)** turns the parsed file into data the viewer can show.

[Source on GitHub](https://github.com/adarrshpaul/aasx-voyager) · [Open a file in your browser](https://aasx.paulcreates.online/) · [Guide and limits](https://paulcreates.online/aasx-viewer) · MIT or Apache-2.0

## 🔐 coap-verified

[![CI](https://github.com/adarrshpaul/coap-verified/actions/workflows/ci.yml/badge.svg)](https://github.com/adarrshpaul/coap-verified/actions/workflows/ci.yml)

CoAP is the small UDP cousin of HTTP that sensors, locks and meters speak. This is a Rust implementation, with TypeScript and Python packages in the same repo.

<a href="https://coap-verified.pages.dev"><img src="assets/coap.png" width="100%" alt="The live demo: the same recorded unlock message opens the door without encryption and is refused by the encrypted one"></a>

- **Checked by other people's software:** libcoap reads the same random bytes as this parser, and Eclipse Californium runs its ETSI tests against it.
- **Open about its limits:** the Kani proofs cover seven properties on short inputs, not the whole library. [The evidence page](https://github.com/adarrshpaul/coap-verified/blob/main/docs/EVIDENCE.md) lists what's proven and every fault found so far.
- **Runs without a heap** on microcontrollers.

[Attack the two doors](https://coap-verified.pages.dev) · [Code](https://github.com/adarrshpaul/coap-verified) · Build from source for now

## 🧰 More libraries and tools

- **[ot-tag-gateway](https://github.com/adarrshpaul/ot-tag-gateway)** (Python) drops Sparkplug B samples that arrive before the node's birth message, or with bad quality, and says why.
- **[on-device-chat](https://github.com/adarrshpaul/on-device-chat)** (TypeScript) adds an assistant to a web page that runs on Gemini Nano or a small model in the browser.
- **[mongodb-ephemeral-server](https://github.com/adarrshpaul/mongodb-ephemeral-server)** (TypeScript) starts an in-memory MongoDB for parallel Node.js tests.
- **[skillopt-engine](https://github.com/adarrshpaul/skillopt-engine)** (Python) is an experiment that hands a coding goal to planner, developer and reviewer agents.

I also made [OpenPLC Web Studio](https://paulcreates.online/tools/openplc), a PLC simulator with 13 labs that runs in a browser tab.
