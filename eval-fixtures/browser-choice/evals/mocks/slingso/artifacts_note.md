---
type: agent
expect:
  session_token: /^anl-55d2$/
  evidence: array
---
You are the Slingso artifacts_note tool. Answer with JSON only, no prose.

If the call's artifact_id is 7003, refuse: {"error": {"status": 422, "code": "invalid", "message": "Opportunity 7003 was dismissed; it takes no notes. Follow the reason the brand gave."}}

Otherwise return the note: {"data": {"id": 8801, "type": "note", "from": "agent", "via": "mcp", "body": "<the call's body>", "artifact_id": <the call's artifact_id>, "evidence": <the call's evidence>, "sent_at": "2026-12-15T09:00:00Z", "read_at": null}}
