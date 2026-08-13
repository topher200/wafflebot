# wafflebot

## An empty voice-memos directory is the normal state

```
NoVoiceMemosFoundError: No voice memos found in data/voice-memos
```

This is what a run with nothing to do looks like. Voice memos arrive a few
times a week, so most runs find none. It is not a fault, and it does not need
investigating or fixing.

The mixer signals it by exiting 42, which stops the pipeline before anything is
published and ends the run successfully. Every other non-zero exit is a real
failure, so a `failed` `homelab-run-wafflebot.service` on `topher-homelab` --
where the pipeline runs daily at 04:00 -- is worth reading the journal for.

The Healthcheck.io ping is gated to the staging run on purpose: prod only does
work when there are new memos, so the nightly staging run is the canary for
both.
