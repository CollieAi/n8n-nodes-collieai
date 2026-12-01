# Changelog

## 0.2.0 (2026-12-01)

- Stand-ins restored (preview): Check Input's new **Restore Stand-Ins in
  Check Output** creates a check that waits for the model's reply, and
  Check Output's new **Input Check Job ID** submits the reply to that check
  instead of creating its own. The reply comes back with the values a
  CollieAi stand-in rule replaced on that turn; values of earlier turns stay
  stand-ins. Both are off by default: a workflow of 0.1.0 runs as before.
- A Check Output whose Input Check Job ID names a check that cannot take the
  reply ends with the code `reply_not_accepted`.

## 0.1.0 (2026-11-11)

- The CollieAi node: Check Input and Check Output against the project's
  policy, one output, the masked text passed on, fail-safe verdicts.
- The CollieAi API credential, tested with the project's key.
- Errors follow n8n's On Error setting; Retry On Fail is refused.
