<a href="https://paulcreates.online">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" width="100%" alt="Industrial tools that run in a browser. AI that runs on your device.">
  </picture>
</a>

I'm Adarrsh. I write process-automation software at Siemens in Bengaluru, and on my own time I build the things below. The first three open in your browser, with nothing to install.

**[paulcreates.online](https://paulcreates.online)** · [Blog](https://paulcreates.online/blog) · [LinkedIn](https://www.linkedin.com/in/adarrsh-paul/) · [Email](mailto:adarrshdeveloper@gmail.com)

## OpenPLC Web Studio

<a href="https://paulcreates.online/tools/openplc"><img src="assets/openplc.jpg" width="100%" alt="OpenPLC Web Studio running a motor starter lab: ladder diagram on the left, a simulated motor and push buttons on the right"></a>

`Live` An online PLC simulator with 13 labs for ladder, structured text and function blocks (IEC 61131-3). Your program runs in the tab on a Rust/WASM runtime.

[Open the studio](https://paulcreates.online/tools/openplc) · [About the project](https://paulcreates.online/openplc-web-studio)

## EdgeOperator

<a href="https://github.com/adarrshpaul/on-device-chat">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/edge-dark.png">
    <img src="assets/edge-light.png" width="100%" alt="The EdgeOperator chat panel next to its install command, npm install on-device-chat">
  </picture>
</a>

`npm` An assistant that reads the page you're on, lists what you can do there and does it for you, using Gemini Nano or a small model in your browser. One script tag adds it to a site.

[Code](https://github.com/adarrshpaul/on-device-chat) · [npm](https://www.npmjs.com/package/on-device-chat) · [Try it on my site](https://paulcreates.online)

## AASX Voyager

<a href="https://paulcreates.online/tools/aasx"><img src="assets/aasx.jpg" width="100%" alt="AASX Voyager showing the manufacturer name element of a sample digital nameplate"></a>

`Prototype` Opens AASX digital-twin packages (IEC 63278) with a Rust/WASM parser, so the files stay on your device.

[Explore a package](https://paulcreates.online/tools/aasx) · [About the project](https://paulcreates.online/aasx-viewer) · [npm](https://www.npmjs.com/package/aasx-viewer)

## Smaller tools, with source

- **[ot-tag-gateway](https://github.com/adarrshpaul/ot-tag-gateway)** (Python) drops Sparkplug B samples that arrive before the node's birth message, or with bad quality, and says why.
- **[coap-verified](https://github.com/adarrshpaul/coap-verified)** (Rust) is a `no_std` CoAP parser and encoder that never touches a socket, tested against the RFC 7252 vectors.
- **[mongodb-ephemeral-server](https://github.com/adarrshpaul/mongodb-ephemeral-server)** (TypeScript) starts an in-memory MongoDB for parallel Node.js tests.

## Writing

- [How much does a 2 to 4-bit KV cache cost LFM3-1.7B?](https://paulcreates.online/blog/lfm3-kv-cache-low-bit)
- [Searching my own files with 4-bit vectors](https://paulcreates.online/blog/turboquant-file-search)
