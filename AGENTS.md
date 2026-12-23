# Snowed in at O'Hare

A clickable phone prototype of a voice-first generative UI experience. A travel agent called Wren helps a traveler whose flight is cancelled by snow. The person taps to speak each reply, and flights, a seat map, a trip timeline, a hotel booking and a ride tracker appear only when they are needed. It is an early, internal prototype with one maintainer.

## Commands

There is no install, build or test step. To run the prototype, open snowed-in.html in a browser, and reload it after each change. The page loads its fonts from Google Fonts, so it needs a network connection to look as designed.

## Layout

- snowed-in.html: the whole prototype in one self-contained file. The CSS is inline in its <style> block, the behaviour is in its <script> block, and the markup sits between them.
- openspec/: OpenSpec specs (openspec/specs/) and change proposals (openspec/changes/, archived ones in openspec/changes/archive/), configured by openspec/config.yaml.
- Everything else in this folder (.cache/, .config/, .npm/, .npm-global/, .ssh/, .gitconfig) belongs to the machine, not the project.
