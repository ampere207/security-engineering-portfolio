# SSTI1

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## Observation

The response evaluated submitted text instead of rendering it literally. That placed untrusted input on the template side of the rendering boundary.

## Reasoning

The difference in the rendered output reveals where interpretation happens and distinguishes the behavior from ordinary text reflection. The expression result demonstrated evaluation. The access to host data demonstrated the impact of that evaluation in this particular application.

## What to verify in a real application

Render a fixed template and pass user input through its data parameters. Test that input resembling template syntax renders as literal text. Review call sites that build templates dynamically, especially when rendering code has access to application objects or host resources. [PortSwigger · Server-side template injection](https://portswigger.net/kb/issues/00101080_server-side-template-injection)
