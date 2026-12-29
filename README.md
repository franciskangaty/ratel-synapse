# ratel-synapse

All-in-one cross-platform communication app.

**Stack:** Flutter app on ratel-core

## Getting started

```bash
flutter pub get
flutter analyze
flutter test
```

## Working with agents

The shared skills and standards are in [madbyf-ai](https://github.com/franciskangaty/madbyf-ai). `AGENTS.md` holds this repository's rules, and `agent/find-central.sh` locates the skills.

Jobs are tracked in `agent/jobs/`, in the order of `agent/jobs/lists/`:

| Step | Who | Folder |
|---|---|---|
| Analyze and plan | agent | `analysis/`, `plans/` |
| Feedback | you | `plan-feedback/` (write `Status: approved`) |
| Implement and test | agent | `implementation/`, `tests/` |
| Feedback | you | `implementation-feedback/` |
| Verify | you only | `verification/` |
