# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A small playground of static web pages, in German (`lang="de"`). There is no build step, no package manager, no dependencies and no tests. Each page is one self-contained `.html` file with inline `<style>` and `<script>`. To run a page, open it directly in a browser.

The repo is pushed to GitHub (`origin` → `KingJashugan/testseite`). Pages often get replaced wholesale. The history shows `index.html` switching between a test page, a used-EV comparison page and a neighbourhood board. Read git history before assuming a feature was never there.

## Conventions

- All UI text, code comments and commit messages are in German.
- Shared visual style: background `#e8f0f7`, ink `#1a3a5c`, accent blue `#004b87`, gold `#f1c40f`, `system-ui` font. New pages should match it. `vokabeln.html` defines these as CSS custom properties in `:root`.
- Exception: `termine.html` uses its own coffee-house look modelled on deltacafes.com, at the user's request. Crème surfaces (`--bg #f8eae0`, `--paper #fcf3ed`), espresso ink `#35221a`, brown selection `--roast #56372a`, yellow `#ffd300` for "passt allen", red `#e70025` for warnings and the current step. Headings carry one serif-italic word (`<em>`, Georgia). Labels, buttons and steps use a narrow uppercase font (`--narrow`). Buttons are pills (radius 60px), cards have radius 16px with no shadow. No brand fonts or logos are copied.
- Plain vanilla JS and CSS only. No frameworks and no external assets. The illustrations are inline SVG.

## Pages

- `index.html`: Start page. Shows an inline-SVG stick figure that waves both arms (CSS `@keyframes` on the `.arm` / `.arm-left` groups, each with its own `transform-origin` at the shoulder) and holds a simplified Bundesbank flag in each hand (the left one mirrored). It links to `vokabeln.html`, `urlaub.html`, `termine.html` and `schaetzen.html`.
- `schaetzen.html`: Daily estimation question for team meetings. People enter name + estimate, then "Auflösen" shows the winner (smallest absolute deviation, ties share the place), the answer, a number line (dots per person, gold answer mark, dashed average; switches to a log scale when values span more than ×30; label rows are laid out in px and re-rendered on resize), a ranking with the team average sorted in, and an all-time Bestenliste of daily wins.
  - **Data**: `QUESTIONS` array (`q`, `a`, `u` unit, `y: true` for years = no thousands separator, optional `info`). The question of a day is `dayNum(iso) % QUESTIONS.length`; "Andere Frage" steps to the next one. Custom questions (`day.c = {q, u, a}`) get their answer only when revealing. Question changes are locked once someone has estimated.
  - **State/persistence**: `localStorage` `sf-days` = `{ ISO: { qi, c, e: [{n, v}], r } }` and `sf-hidden` (estimates covered until reveal, default on). Same name (case-insensitive) overwrites the estimate. `parseNum` accepts German input (`1.250`, `3,5`).
- `termine.html`: Shared scheduling where the options narrow step by step. Each later person only sees (and can only pick from) the intersection of everyone before them. Input is a click-driven wizard (`state.draft`, `step` 1–3): 1 occasion tiles (`OCCASIONS`, creator only) and name, 2 days in a month calendar (`monthHTML('pick')`), 3 painting time slots in a day × time grid (`timelineHTML('pick')`) with presets (`PRESETS`). New polls use a fixed raster `H0`–`H1` (06–24 Uhr) in `ST` = 30-min steps. In the draft, slots are keyed `"ISO|row"` and turned into indices on `commit()`. The creator's days become `poll.d` (only days with slots). With no poll, the page starts straight in the creator wizard.
  - **Data**: one `poll` object: `t` title, `e` emoji, `d` ISO dates (sorted, need not be contiguous), `h0`/`h1` start/end in minutes, `st` slot length, `p` = `[{ n: name, s: Set of slot indices }]`, `fx` = fixed appointment `[day, rowFrom, rowTo)`. Slot index = `day * rows + row`.
  - **Sharing**: no backend. The whole state is serialized (slot sets packed as `"3-10,15"`, then base64url) into the URL hash `#p=…`, which is updated on every save. People pass the link on. `localStorage` key `tf-poll` keeps a local copy, and a link in the hash wins over it.
  - Only the last entry can be edited or removed, because later people chose based on it. Painting works by pointer drag (`pointerdown`/`pointermove` + `elementFromPoint`); clicking a day or time header toggles that column or row. Two-click confirms via `state.confirm`.
- `urlaub.html`: Compares holiday destinations (Ostsee, Mallorca, Gardasee, Türkische Riviera, Tirol). Same single-file pattern as the vocabulary trainer:
  - **Data**: `DESTINATIONS` (built-in places) and `ASPECTS` (rated categories) at the top of the script. `SCENES` holds one inline-SVG illustration per `scene` key. Custom places pick one of the generic scenes `strand`, `berge`, `see`, `stadt`.
  - **State/persistence**: `localStorage` keys `ur-users`, `ur-current`, `ur-ratings` (`ratings[userId][destId][aspectId]` = 1–5) and `ur-custom` (places added through the form). Ranking = mean of the per-aspect averages over all people.
  - Dynamic parts render into `#users`, `#ranking`, `#cards`, `#compare`. The two forms are static HTML, so typed input survives re-renders. Deleting uses a two-click confirm (`state.confirm`), not `confirm()`.
- `vokabeln.html`: English vocabulary trainer, a single-file app:
  - **Data**: the `DECKS` array at the top of the script. Card fields: `de`, `gb` (British/Oxford, the default), `us` (only set when it differs from `gb`), `ipaGB`/`ipaUS`, `ex`, `note`, `means` (slang meaning). A deck flag `slang: true` turns off the GB/US switch. `voice` sets the speech language for that deck, e.g. for a dialect deck. To add vocabulary, you usually only edit this array.
  - **State**: one `state` object. `render()` rebuilds the UI from it with `innerHTML`; escape user-visible strings with `esc()`. Event handling is delegated: one `click` listener and one `keydown` listener on `document` dispatch on `data-*` attributes (`data-deck`, `data-v`, `data-d`, `data-m`, `data-act`, `data-opt`, `data-say`).
  - **Persistence**: `localStorage` through the `store` helper. `vt-prefs` holds deck, variant, direction and mode. `vt-boxes` holds Leitner boxes 0–5 per card, keyed by `deckId|de`. Renaming a card's `de` text therefore resets its progress.
  - **Modes**: flashcards (flip with Space/Enter, grade with 1/2) and a quiz (pick from 4 options with keys 1–4). Speech uses the Web Speech API (`speechSynthesis`).
