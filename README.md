```
┌─────┬───────────────────────────────┬─────────────────────────────────────────────────────────────────────┐
│  #  │           Use case            │                               Example                               │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 1   │ Intent / topic classification │ "Is this message about cards, loans or transfers?"                  │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 2   │ Routing                       │ Send a request to the right team, model or tool                     │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 3   │ LLM firewall                  │ Block prompt injection and jailbreaks before the main LLM sees them │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 4   │ Escalation detection          │ Fraud report or angry customer → straight to a human                │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 5   │ Off-topic filter              │ Non-banking question → canned reply, no LLM cost                    │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 6   │ Sentiment / frustration score │ 0–1 score to prioritize the queue                                   │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 7   │ Document type classification  │ Cheque vs. ID vs. bank statement (from OCR text)                    │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 8   │ Compliance flags              │ "Does this message request something risky or not allowed?"         │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 9   │ Content moderation            │ Toxic, abusive or spam messages                                     │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 10  │ Yes/no checks                 │ "Does this complaint mention a transaction?"                        │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 11  │ Triage / priority             │ Low, medium or high urgency on tickets and emails                   │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 12  │ Escalation gate for System 2  │ Confident → answer directly; unsure → call a big LLM or a human     │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 13  │ Agent step decisions          │ Pick the next tool or action inside an agent loop                   │
├─────┼───────────────────────────────┼─────────────────────────────────────────────────────────────────────┤
│ 14  │ Data labeling at scale        │ Tag millions of records overnight                                   │
└─────┴───────────────────────────────┴─────────────────────────────────────────────────────────────────────┘
```
