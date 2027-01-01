# Changelog

## 1.5.4

- The prompt reads `sk> `, the name the program has now. Alt-s opens it as
  before, and every command and setting keeps its name.

## 1.5.3

- CI proves the plugin on Fedora and openSUSE Tumbleweed too: micro from
  dnf in a fedora:44 container and from zypper (the package is
  micro-editor) in a tumbleweed container, the same pty test as Ubuntu,
  Arch and Void.

## 1.5.2

- CI proves the plugin on Void Linux too: micro from xbps in a
  void-glibc-full container, the same pty test as Ubuntu and Arch.

## 1.5.1

- A summary-shaped rewrite is shown, not spliced: words without a ?
  ("summarize this") that come back at less than half of a text past
  600 characters land in the pane, the file untouched -- an answer
  wearing a rewrite's clothes must not destroy the text it answers
  about. The infobar teaches the grammar: a question starts with ?.

## 1.5.0

- The infobar's `spark: thinking` names the size -- `spark: thinking
  -- 6142 characters` -- the same fact the reader plugins' pulse
  shows; an editor stays non-blocking, so the line is still, not
  animated.

- CI runs the pty test on Arch too (micro from pacman, in a container).

## 1.4.0

- Its own home: the plugin moved out of the spark repository, where it
  shipped under `spark shell on` since spark v1.5. Install is a clone into
  `~/.config/micro/plug/spark` and one binding line; spark installs no
  editor and no plugin any more (spark v1.10).
- The pty test came along (`tests/micro_pty.py`), with its own CI on Ubuntu
  and macOS.

## 1.3.0 and before

Shipped inside spark: 1.0.0 with spark v1.5 (the prompt, complete, rewrite,
ask), 1.1.0 and 1.2.0 with v1.7 (the pane and its keys, `?? words`,
`--sel`, the thread), 1.3.0 with v1.7 (`ledger`, a Lua error is an infobar
line). spark's `CHANGELOG.md` has the detail.
