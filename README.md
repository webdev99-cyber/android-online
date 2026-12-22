# Android Online

A single-file, mobile-friendly launch portal for a real Android emulator running remotely.

## How it works

- `index.html` is the complete frontend—no build step, framework, or client-side secret.
- The **Open cloud Android** link opens [Emuly](https://emuly.xyz), which provisions Android in your own GitHub Codespaces account and provides the live screen/touch controls.
- The page can be hosted as a free Render static site using `render.yaml`.

The portal intentionally does not proxy or imitate the emulator. Emuly owns the actual Android runtime, GitHub sign-in, screen streaming, and input handling. A public proxy that exposes Emuly's self-host API would be unsafe: its self-host API is documented as unauthenticated and must be kept private.

## Deploy

1. Open the repository in Render and create a **Static Site** from this repo, or use the Blueprint in `render.yaml`.
2. No build command or environment variables are required.
3. Open the deployed URL on iPhone Safari and tap **Open cloud Android**.

## Free usage

The portal hosting can be free. The Android runtime is separate and uses GitHub Codespaces allowances. Emuly's documentation describes approximately 30 hours/month on a 4-core machine for GitHub Free, subject to GitHub's current quotas and stopping/idle rules. It is not a guaranteed always-on free Android server.

## Files

- `index.html` — entire user-facing site.
- `render.yaml` — Render static-site configuration.
