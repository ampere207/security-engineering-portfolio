# Inspect HTML

*CyLab Security Academy · picoCTF 2022 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## Observation

The rendered page concealed the disclosure from view. The sensitive value was still present in the HTML sent to the browser.

## Reasoning

The browser suppresses comments in the rendered view, but the original bytes are still available to the recipient.

## What to verify in a real application

Check the final HTML response for comments and other client-visible data during release review. Keep internal notes and sensitive values in source files or systems that are never delivered to users. [HTML Standard · Comments](https://html.spec.whatwg.org/multipage/syntax.html#comments)
