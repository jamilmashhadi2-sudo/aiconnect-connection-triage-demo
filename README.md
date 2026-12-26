# Connection Triage

Independent AI-assisted support demonstration for [TensorPass AI Connect issue #1545](https://github.com/tensorpass/aiconnect/issues/1545). It observes the actual published SDK 0.1.27 and provides English, Arabic (RTL) and French guidance and a coarse privacy-safe support report. This is not an official TensorPass feature.

## Download and try

[Download the demo ZIP](./TensorPass_Connection_Triage_Demo.zip) (open the file and choose **Download raw file**). SHA-256: `05e50840a4c05ce76558661fc6857ffb9c2e190ef276b8efb8e8491085441e92`.

Extract the archive; from its folder run `python -E -s -B server.py --port 8754` (Windows: `py -3 -E -s -B server.py --port 8754`). Open http://127.0.0.1:8754/ in a fresh browser profile on the same computer. No API key, account sign-in or paid service is required. Stop with Ctrl+C. The archive includes the complete instructions, source, upstream licenses, verified evidence and tests.

## Evidence and limits

Actual Chrome 158.0.8127.88 desktop-browser test passed: real SDK reported desktop route, noWallet and unknown localAccess. English, Arabic, French, refresh and return to the real observation passed; zero page errors, attempted external page requests or WebSocket attempts. Four clearly labeled synthetic training scenarios cover denied, prompt, granted and unknown. 13 Node tests passed. Physical Android, live wallet connection, actual app-install/decline detection, sign-in or model responses were not tested. No installation outcome is inferred.

AI assistance: OpenAI ChatGPT Dot assisted with research, implementation, testing and wording; the exact serving model name/version was not exposed. This is an independent demonstration for review, not an official issue submission or pull request.
