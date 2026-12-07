# app-builder-codex

Builds and keeps changing a small web app for someone who never sees code, and deploys it on dough.

## What it does

The app's project lives in dough's object store, not on GitHub. For each request the agent:

1. Gets the project (or starts an empty one for a new app).
2. Makes the change and checks the app builds and starts.
3. Writes a one-line, plain-language summary of the change.

dough then saves the change as a new version, builds and deploys the app, and replies with its live link.
If the app changed while the agent was working, the run fails and asks to try again.

## Run it (hosted)

```bash
curl -X POST https://api.try-dough.com/v1/tasks \
  -H "authorization: Bearer $DOUGH_TOKEN" \
  -d '{"agentRef":"app-builder-codex","prompt":"Add a page to log patient visits.","agentContext":{"project":{"appName":"my-app"}}}'
```

The app must already exist (`POST /v1/apps`) and you must be allowed to deploy it.
