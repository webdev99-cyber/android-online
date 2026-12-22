# Android Online

A browser-based remote Android workspace with a phone-sized touch interface. The frontend is a single self-contained `index.html`; the Android runtime is provided by a separately hosted emulator service.

## Current status

This repository contains the web interface and deployment configuration. A real Android device requires a compatible remote emulator runtime and a reachable streaming/control endpoint. The interface does not pretend to be an emulator when that runtime is unavailable.

## Deploy

Deploy this repository as a Render web service using the included `render.yaml`. The app serves `index.html` and a small same-origin API gateway. Configure `EMULY_URL` only after you have a working Emuly instance and its documented public connection endpoint. Do not put provider tokens in `index.html`.

## Free-tier note

A persistent Android emulator is not realistically available 24/7 on a free web-hosting tier. GitHub Codespaces and other free compute allowances are limited and may stop when idle or when usage limits are reached.
