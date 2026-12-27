# WebDecode

*CyLab Security Academy · picoCTF 2024 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## Observation

Protected content was present in the page as encoded data. Encoding did not prevent the browser from receiving the underlying information.

## Reasoning

The attribute was a storage location in the document, and Base64 only changed the representation.

## What to verify in a real application

Review HTML attributes, inline scripts, and serialized page state for secrets before shipping. Only send protected values after completing authorization on the server. [RFC 4648 · Base64](https://www.rfc-editor.org/rfc/rfc4648#section-4)
