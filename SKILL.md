---
name: youtube-latest-video
description: Open YouTube in the user browser, search by creator/channel name, and open the creator's latest video from search results. Use when asked to quickly find and play a specific creator's newest upload on YouTube.
---

# YouTube Latest Video

## Overview

Use this skill to run a reliable browser workflow for: open YouTube -> search creator -> identify the latest video -> open it.

## Workflow

1. Open `https://www.youtube.com` with `browser.open` using `profile="user"`.
2. Capture page refs with `browser.snapshot` (`refs="aria"`).
3. Fill the search box with the requested creator name and submit (Enter or Search button).
4. Capture a fresh snapshot after results load.
5. Prioritize the section `Latest from <creator>` when present.
6. Click the first video item in that latest section.
7. Verify navigation by taking another snapshot and confirming a watch page (`... - YouTube` with video player visible).

## Selection Rules

- Treat creator-channel blocks and ads as non-target items.
- Prefer full videos over Shorts unless the user explicitly asks for Shorts.
- If `Latest from <creator>` is missing, use the first regular video result that clearly belongs to the creator/channel.
- If multiple similar creator names exist, match the exact requested channel name first.

## Reliability Notes

- Always take a new snapshot after search and after click; refs can change between pages.
- If a click opens the wrong target (channel page, ad, or unrelated video), return to results and open the first valid latest video item.
- Keep `targetId` consistent across actions so operations stay in the same tab.

## Completion Response

Report completion in one short line: searched `<creator>` and opened the latest video.