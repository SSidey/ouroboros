# ouroboros
Ouroboros (Ouro) is an event-driven workflow conductor for moeb pipelines. It listens for release events, drives fix-signal → spec → run sessions autonomously by spawning Claude API sessions with [moeb's MCP toolset](https://github.com/SSidey/moebius), creates pull requests on candidate, and closes the loop on merge — reducing human involvement to a single PR review.
