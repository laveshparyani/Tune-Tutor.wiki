# FAQ

## What is Tune Tutor?

A responsive front-end demo for an online music-learning platform, built with
HTML, CSS, JavaScript, and Tailwind CSS. It was created as a portfolio /
assignment project.

## Is there a backend?

No. Tune Tutor is front-end only. The demo booking form and login page are
illustrative and do not submit data anywhere.

## Why do some links not work?

The navbar and footer reference the full product vision, which includes many
catalog and tool pages that are not part of this demo. See the [Roadmap](Roadmap)
for the planned set.

## Why must I run a local server instead of opening the HTML file?

The shared navbar and footer are loaded at runtime with `fetch()`. Browsers block
`fetch()` from `file://` URLs, so the navbar and footer will not appear unless the
site is served over HTTP. See [Getting Started](Getting-Started).

## How do I build the styles?

Run `npm install` and then `npm run build`. Use `npm run watch` to rebuild
automatically while editing.

## Can I reuse this project?

The code is MIT-licensed, so yes, subject to the license terms. However, the
images, logos, and personal photos are for demonstration only and remain the
property of their respective owners, so do not reuse those.

## How do I report a bug or request a feature?

Open an [issue](https://github.com/laveshparyani/Tune-Tutor/issues) using the
provided templates, or start a
[discussion](https://github.com/laveshparyani/Tune-Tutor/discussions).
