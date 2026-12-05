<p align="center">
  <img src="https://avatars.githubusercontent.com/u/362469983?v=4&s=192" width="96" height="96" alt="Dokima Lab logo">
</p>
<h3 align="center">Checked, traceable results from raw lab data</h3>
<p align="center">
  <a href="https://github.com/dokima-lab/dokima/blob/main/docs/design.md">Design</a> ·
  <a href="https://github.com/dokima-lab/dokima/blob/main/docs/plugin-spec.md">Plugin spec</a> ·
  <a href="https://github.com/dokima-lab/.github/blob/main/SECURITY.md">Security</a>
</p>

**Dokima Lab** is building open-source tools that turn raw lab-instrument files into checked, traceable
results. The name comes from the Greek *δοκιμή*, "test, proof".

Our main project is **Dokima**, an assistant for analysing experimental data. An AI model reads the messy
files, plans, asks and explains; **validated plugins do the maths**. The assistant, its analysis plugins
and the readers for instrument file formats will all live here.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./flow-dark.svg">
  <img src="./flow-light.svg" width="100%" alt="Raw file (protected), then AI model (reads, plans, asks), then plugin (does the maths), then result (source and badge)">
</picture>

## What Dokima is designed to do

- **The AI model never does the maths.** Numbers come from tested plugin code.
- **Every number shows its source:** file, method, standard and plugin version, and every measured input
  (like a specimen width) must say where it came from.
- **Raw data is never written.** On macOS and Linux the operating system blocks changes. On Windows, for
  now, changes are detected afterwards but not prevented, and the report says so.
- **Every result shows a trust badge.** Only plugins that pass official reference tests with known answers,
  and an independent review, get the *Verified* badge.
- **Any OpenAI-compatible model** works, including local ones. File contents go only to the model you choose.

## Repositories

| Repository | What it is |
|---|---|
| [dokima](https://github.com/dokima-lab/dokima) | The assistant: design documents and plugin specification |
| [pi](https://github.com/dokima-lab/pi) | Dokima's fork of the [pi](https://github.com/earendil-works/pi) agent (branch `dokima`): the `dokima` command, read-only for now |

## Status

Early design stage: **there is no working software yet**. The first milestone covers tensile testing and
areal surface texture (roughness from AFM and profilometers). We are not taking issues or contributions
until then.

Dokima is not certified for any testing standard; always check results against your lab's own procedures.
The core and our own plugins are [MIT-licensed](https://github.com/dokima-lab/dokima/blob/main/LICENSE);
plugins that depend on GPL-licensed readers are published separately under the GPL.
