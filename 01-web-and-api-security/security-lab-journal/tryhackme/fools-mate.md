# Fool’s Mate

*TryHackMe · Web application security*

Fool’s Mate uses a mate-in-one chess puzzle to show what happens when a rule is enforced only in the browser. The chess position was straightforward. Figuring out where the app rejected the winning move was the interesting part.

## Observation

The browser displayed a warning without submitting the move. The backend result showed that chess legality and the application policy were enforced at different layers.

## Reasoning

The Network panel showed where the original attempt stopped, and the backend result showed that the same restriction was absent at the server.

## What I learned

- The Network panel helps distinguish a browser-side rejection from a server response. Checking it gave me a concrete place to start reading the code.
- Chess legality and application policy are separate checks. A move can be legal under the rules of chess while violating a rule the application intends to enforce.
- When a rule matters, enforce it on the server using the current server-side state. The browser can provide immediate feedback, and server-side tests should verify that a legal move which violates application policy leaves the board state unchanged.
