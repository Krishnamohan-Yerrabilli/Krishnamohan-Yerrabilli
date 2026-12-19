## Hey, I'm Krishnamohan

I spent 2022–2025 collecting cloud-native labels, visual diagrams, and community badges.
Recently I hit a blunt realization: I knew *why* Docker and Kubernetes existed, but had skipped the underlying Linux kernel mechanics and networking plumbing.

**Now I am rebuilding from first principles (`FROM scratch`):**

- **Processes & systemd:** units, `daemon-reload`, `Restart=on-failure`, `journalctl`, symlinks in `default.target.wants`
- **Disk & Inodes:** sparse files, hard links vs. symlinks, `df`/`du`, safe log truncation
- **Networking & Sockets:** `ip -br a`, `ss -tulnp`, `127.0.0.1` vs `0.0.0.0` binding, TCP handshakes via `curl -v`
- **Bash & Pipelines:** scripts, `cron`, `cut | sort | uniq -c`, `grep -v`, `tar`
- **Next:** Docker internals (namespaces, cgroups), CI/CD, Terraform/AWS core

I work a night shift in Bengaluru to fund this rebuild and document every lab—including errors, `203/EXEC`, and fixes—in public.

### Primary Lab Repository
👉 **[linux-from-scratch-labs](https://github.com/Krishnamohan-Yerrabilli/linux-from-scratch-labs)** — Days 01–09+ raw terminal proofs, troubleshooting logs, and mechanism notes.

### Background
- **AWS Community Builder (Containers)** — wrote visual sketchbooks on cloud-native/container concepts
- **Current:** RCM Operations (Medical Billing AR) in Bengaluru — survival job funding the DevOps transition
- **Long-term:** Systems/DevOps Engineer building real infrastructure from the ground up

---
All labs in this repo are rebuilt from first principles with raw terminal proofs and failure-to-fix logs.
