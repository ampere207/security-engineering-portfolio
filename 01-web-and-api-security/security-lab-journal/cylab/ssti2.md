# SSTI2

*CyLab Security Academy · Web Exploitation · Solved*

SSTI2 showed how a text field can expose server-side functionality when an application renders the submitted value as template source. My submission caused the renderer to return the flag.

## Observation

The renderer evaluated user-controlled text despite input filtering and returned data outside its intended scope.

## Reasoning

A filter that checks the raw string can miss meaning the renderer assigns to it later. Seeing the flag in the response confirmed that the template had access to server-side data beyond the announcement it was supposed to display.

## What I learned

Load a fixed template, pass input as data, and expose only the objects needed to render the page. Test that template-like input is rendered literally and that the response contains only data the page is authorized to display. These checks address the evaluation boundary directly.
