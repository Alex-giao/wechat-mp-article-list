# WeChat MP Article List

Hermes skill for extracting article lists from the official WeChat Official Account backend after the user manually logs in.

The workflow uses the official backend UI/network responses instead of third-party crawlers, keeps login manual, and includes rate-limit handling guidance.

## Included

- `SKILL.md` — workflow and operating rules.
- `references/backend-workflow.md` — verified UI route, request/response shapes, parsing notes, and rate-limit strategy.
- `agents/` — optional interface metadata.

## Safety

No credentials, cookies, tokens, account sessions, or live extracted article exports are included. Keep QR/login approval manual and do not attempt to bypass WeChat controls.

## License

MIT
