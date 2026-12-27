# KeepIndex v1.4.3 Release Notes

KeepIndex v1.4.3 changes only the PanCode plugin.

## Fixes

* **PanCode reads the skill's trigger phrases**: they stood in a field PanCode ignores, so it showed a warning and did not use them. Phrases such as "search my notes" now start the KeepIndex skill.

## Upgrade

```bash
git pull
docker compose up -d --build
```

There is no database migration in v1.4.3, and you do not need to index your folders again.
