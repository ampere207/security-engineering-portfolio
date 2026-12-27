# Unminify

*CyLab Security Academy · picoCTF 2024 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## Observation

The delivered markup still held the challenge answer. Compact formatting only affected how easily a reader could spot it.

## Reasoning

Formatting changed how easy the sensitive text was to spot, while the browser received the same data.

## What to verify in a real application

Review the built page as well as the template that produced it. Minification reduces the size of shipped assets. It leaves information in any fields the build preserves. [HTML Standard · Parsing HTML documents](https://html.spec.whatwg.org/multipage/parsing.html)
