# head-dump

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## Observation

A downloadable diagnostic snapshot exposed process data beyond what the application deliberately displayed.

## Reasoning

A heap snapshot records objects held in an application’s memory for debugging. Its exposure crossed the application’s usual response boundary by making process data available as a file.

## What to verify in a real application

Keep heap capture behind an operator-only workflow and store generated snapshots with restricted access and retention. Verify that ordinary clients can neither trigger captures nor retrieve saved dumps. Review API documentation alongside deployed routes so that diagnostic capabilities are accounted for in the same access review.
