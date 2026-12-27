# Dev Diaries

**Platform:** TryHackMe

**Status:** Solved

## Observation

I worked from passive records, archived pages, and version history. Together they showed that a deployed removal can leave earlier content discoverable.

## Reasoning

The diff and the older file both explain why the signature was absent from the latest version.

## Takeaway

An offline site can still leave a trail across certificate records, web archives, and source control. Git history can preserve attribution and file contents after the deployed page changes. When reviewing a removal, check the diff and both file revisions.
