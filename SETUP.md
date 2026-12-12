# Setup

Tested on n8n 2.50.9 (self-hosted). Core nodes only — no community nodes.

1. n8n → Workflows → **Import from File** → pick a JSON from `workflows/`.
2. Replace every `REPLACE_ME_` URL:
   - Email triage: alert webhook (Slack/WhatsApp/email relay) and log webhook (sheet/CRM). Add your VIP senders in the **Classify Urgency** code node.
   - Lead capture: CRM/sheet webhook and notification webhook.
3. Add authentication in n8n's credential store if your endpoints need it — never paste keys into code nodes.
4. Optional: replace the webhook trigger in the email workflow with a Gmail/IMAP trigger and map `from, subject, text, receivedAt, messageId`.
5. Tune scoring: rules and thresholds are at the top of the classify/score code nodes, each rule labelled with its points.
6. Publish the workflow, then test:

```bash
curl -X POST https://YOUR-N8N/webhook/corvix-email-triage \
  -H 'Content-Type: application/json' \
  -d '{"from":"ops@client.example","subject":"URGENT: site down!!","text":"Checkout is not working, payment failed. Need this fixed today.","messageId":"m1"}'

curl -X POST https://YOUR-N8N/webhook/corvix-lead-capture \
  -H 'Content-Type: application/json' \
  -d '{"name":"Sara Khan","email":"sara@acme.example","company":"Acme Ltd","budget":"$800","timeline":"this week","message":"Connect our lead form to our CRM with instant alerts."}'
```

Expected: urgent/incident with reasons and a 15-minute respond-by; hot lead stored and notified. Full captured output in `tests/n8n-runtime-test-output.txt`.

Notes: endpoints should honour the `X-Idempotency-Key` header to make retries duplicate-safe. Keep execution saving on so failed runs can be replayed.
