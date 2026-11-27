# Successful Slack channel test — November 18, 2026

- Destination: `#vmatsenko-microservice_content`.
- App: `vmatsenko-microservice-content`.
- Test: one clearly labeled mock post through a dedicated n8n workflow.
- Result: Slack adapter returned `sent`; all seven executed nodes succeeded.
- Final state: `awaiting_human_approval`.
- Post ID: `1211d5ec-4c4f-46ff-ae09-eb36337ac766`.
- Message: https://vmatsenkogmai-o033119.slack.com/archives/C0CHF6EUL3D/p1795024548477999
- Evidence: `test-results/slack-channel-test.json` and `To_Submit/screenshots/07-slack-channel-test.png`.

The service was restarted to load the user's updated `.env`. Configuration was verified without printing the webhook: mock generation, Slack enabled, LinkedIn disabled. The dedicated n8n workflow calls `/slack` with `dry_run:false` to deliver to the test channel. The default content workflow retains local-preview behavior (`dry_run:true`). No approval or LinkedIn posting was performed.

`scripts/run-slack-channel-test.py --send` records an attempt marker before sending and refuses to repeat an existing attempt. Inspect Slack and that marker before explicitly scheduling another message. The n8n CLI uses broker port 5689 so the running editor's task broker on 5679 can remain available.
