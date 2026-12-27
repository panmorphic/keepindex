# KeepIndex v1.4.2 Release Notes

KeepIndex v1.4.2 changes the license and fixes two faults.

## License

* **Panmorphic License 1.0**: KeepIndex is now source-available under the Panmorphic License 1.0, the Apache License 2.0 with additional conditions. It stays free for individuals, for organizations with fewer than 100 people and less than 1,000,000 US dollars in yearly revenue, and for noncommercial research and teaching. Releases up to v1.4.1 stay under Apache-2.0.

## Fixes

* **An empty answer is explained**: when the model sent nothing back, chat recorded a success and showed nothing. It now reports the problem. Ask and research name the model and say what to change.
* **The Docker image starts from any checkout**: files without read permission for everyone in your checkout could keep the image from starting. The build now sets the permissions itself.

## Upgrade

```bash
git pull
docker compose up -d --build
```

There is no database migration in v1.4.2, and you do not need to index your folders again.
