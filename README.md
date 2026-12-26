# Connection Triage & Diagnostics

Independent AI-assisted support implementation for [TensorPass AI Connect issue #1545](https://github.com/tensorpass/aiconnect/issues/1545), using the genuine published SDK 0.1.27. This is not an official TensorPass feature.

## V2 — actual Android manual validation (recommended)

[Download the V2 Android Review ZIP](./TensorPass_Connection_Diagnostics_V2_Android_Review.zip) (open the file and choose **Download raw file**). SHA-256: `b44a36f6ca061dd42e77865db986ecaae0b15afbf18dbe5f7acfb0d52c0440d0`.

V2 provides an opt-in, document-local SDK diagnostic adapter. It wraps the ordinary user-initiated Android handover and separates permission, method result, observed page departure/return, local connection state and explicit cancellation self-report. It does not infer install decline, store visit or abandonment from missing connection or visibility events. No telemetry or persistent identifiers are added.

A consenting user manually tested V2 on an actual Android phone, supplied coarse diagnostic reports and described their actions. Observations included: SDK Android route and permission prompt before handover; denied permission after handover and observed return; two fresh-document checks with no retained events; granted permission after changing site settings, no wallet detected, and explicitly self-reported cancellation. Every report left installation NOT_INFERRED. The Play Store visit and decision not to install were user-reported, not inferred by the SDK. These are privacy-minimized manual device observations, not controlled instrumented Android automation. 21 offline tests passed. Installed-wallet local connection, sign-in/provider response and no-return on the phone were not tested.

Extract V2 and run `python -E -s -B server.py --port 8755` (Windows: `py -3 -E -s -B server.py --port 8755`); open http://127.0.0.1:8755/ on the same computer in a fresh browser profile. This safe local preview does not exercise Android handover. The separate authorized HTTPS Android integration example, complete integration instructions, sanitized device reports, test plan, source and upstream licenses are included. No account, API key or paid service is required for the local preview.

## V1 — desktop evidence and multilingual training demo

[Download V1 ZIP](./TensorPass_Connection_Triage_Demo.zip). SHA-256: `05e50840a4c05ce76558661fc6857ffb9c2e190ef276b8efb8e8491085441e92`.

Actual desktop Chrome 158.0.8127.88 test passed: real SDK reported desktop route, noWallet and unknown localAccess. English, Arabic (RTL), French, refresh and return to actual observation passed; zero page errors, attempted external page requests or WebSocket attempts. Four clearly labeled synthetic training scenarios; 13 Node tests passed. V1 did not test physical Android. Run V1 from its extracted folder using `python -E -s -B server.py --port 8754` and open http://127.0.0.1:8754/.

**AI assistance:** OpenAI ChatGPT Dot assisted with research, implementation, testing and wording; the exact serving model name/version was not exposed. V2 Android observations were supplied by a consenting user. This is an independent demonstration for review, not an official issue submission or pull request. Upstream SDK licenses and notices are included in each archive.
