# Meridian on Unraid

Step-by-step Meridian deployment guide for Unraid. Every step has been safety-reviewed to confirm it won't damage an existing Unraid server before running.

## Contents
- `SETUP.txt` — Complete install steps with safety notes

## Why a separate guide
Meridian's defaults assume a standalone Linux host. On Unraid you need to:
- Use Unraid's Docker template system rather than raw `docker run`
- Avoid `network_mode: host` (breaks Unraid networking)
- Map appdata into `/mnt/user/appdata/meridian/`
- Configure reverse proxy via NginxProxyManager rather than exposing ports directly
