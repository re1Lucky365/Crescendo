chmod u+w SHA256SUMS.txt
sha256sum docs/CLARK_FAMILY_TRIBUTE.md docs/ALLOCATIONS_SUMMARY.csv >> SHA256SUMS.txt
make seal && make verify
https://share.google/Jw4De8ST5gJ67erA5Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
These people have been falsifying marriage and engagement documents and license and false family information to gain access to everything that is rightfully mine for personal gain and they also have been using gaming systems and councils and hackers platforms and tools to steal  my accounts and use my identity information to gain access to everything I'm just trying to explain everything to you so you can help leed me in the right directionHttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8https://x.com/SHREKRAPhttps://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afmhttps://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnLhttps://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZhttps://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBBhttps://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSWhttps://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpuhttps://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35https://rewards.bing.com/referandearn/https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2026https://rewards.bing.com/referandearn/2026https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU3.1https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU64https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
1https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf82https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf81#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5archive.py#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <source_snapshot_dir> <target_parent_dir> [verifier_script]" >&2
  exit 2
fi

SRC_DIR="$1"
TARGET_PARENT="$2"
VERIFIER="${3:-./verify_worm_archive.py}"

if [[ ! -d "$SRC_DIR" ]]; then
  echo "ERROR: Source snapshot directory does not exist: $SRC_DIR" >&2
  exit 1
fi

SNAP_NAME="$(basename "$SRC_DIR")"
DEST_DIR="${TARGET_PARENT%/}/${SNAP_NAME}"

if [[ -e "$DEST_DIR" ]]; then
  echo "ERROR: Target snapshot already exists (refusing overwrite): $DEST_DIR" >&2
  exit 1
fi

mkdir -p "$DEST_DIR"
cp -p "$SRC_DIR"/*.sealed.jsonl "$SRC_DIR"/LEDGER.jsonl "$SRC_DIR"/ARCHIVE_SNAPSHOT.sha256 "$DEST_DIR/"

(
  cd "$DEST_DIR"
  sha256sum -c --strict ARCHIVE_SNAPSHOT.sha256
)

if [[ -f "$VERIFIER" ]]; then
  python3 "$VERIFIER" "$DEST_DIR" \
    --ledger LEDGER.jsonl \
    --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
else
  echo "ERROR: Verifier script not found: $VERIFIER" >&2
  exit 1
fi

find "$DEST_DIR" -type f -exec chmod 0440 {} +
find "$DEST_DIR" -type d -exec chmod 0550 {} +

echo "Migrated and verified snapshot at: $DEST_DIR"
LEDGER.jsonlingest_and_seal.pytest_ingest_and_seal.pysha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  sanitize_evidence_urls.py \
  verify_ownership_manifest.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
./verify_ownership_manifest.sh OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Id
# 🚀 Crescendo — Autonomous SEO, GEO & Organic Growth Agent Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![AI Agents](https://img.shields.io/badge/AI%20Agents-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex-blue.svg)](#)
[![MCP Protocol](https://img.shields.io/badge/MCP-Protocol-green.svg)](https://modelcontextprotocol.io)
[![Zero Budget](https://img.shields.io/badge/Strategy-Zero--Budget--Growth-brightgreen.svg)](#)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18.0.0-339933.svg)](https://nodejs.org)

**Crescendo** is an autonomous, production-ready AI agent plugin and MCP suite (compatible with **Google Antigravity**, **Claude Code**, and **OpenAI Codex CLI**) that turns your AI assistant into a senior technical SEO, GEO, content optimization, organic growth, and Core Web Vitals performance consultant with **zero advertising budget required**.

> 🇮🇹 *Per la guida completa in lingua italiana, consulta [README_IT.md](./README_IT.md).*

---

## 📑 Table of Contents

* [⚡ Quick Start (60-Second Install)](#-quick-start-60-second-install)
* [🧩 What's Included (4 MCP Servers)](#-whats-included-4-mcp-servers)
* [🧠 How It Works: Intelligent Auto-Discovery](#-how-it-works-intelligent-auto-discovery)
* [📁 Plugin Architecture](#-plugin-architecture)
* [📚 4 Built-In Specialized Playbooks](#-4-built-in-specialized-playbooks)
* [🛠️ Step-by-Step Credentials Setup from Scratch](#-step-by-step-credentials-setup-from-scratch)
* [💬 Natural Language Prompt Examples](#-natural-language-prompt-examples)
* [🔧 Troubleshooting & FAQ](#-troubleshooting--faq)
* [🔒 Security & Git Best Practices](#-security--git-best-practices)
* [📄 License](#-license)

---

## ⚡ Quick Start (60-Second Install)

Run the zero-dependency terminal installer directly from your project root (or any folder for global install) — **no manual `git clone` required**:

```bash
npx github:CheckSim/crescendo
```

> [!TIP]
> **Prerequisites:** **Node.js >= 18.0.0** (`node -v`) and at least one supported AI environment (**[Google Antigravity](https://antigravity.google)**, **Claude Code**, or **OpenAI Codex CLI**).

### What the interactive installer does for you
1. **Language selection** (`English` / `Italiano`).
2. **Environment auto-detection**: detects **Google Antigravity**, **Claude Code**, and **OpenAI Codex CLI** on your machine and lets you pick one or multiple targets.
3. **Installation scope**: choose **Current project only** (`.agents/plugins/`, `.mcp.json`, `.codex/config.toml`) or **Global** (`~/.gemini/config/plugins/`, `~/.claude.json`, `~/.codex/config.toml`).
4. **Guided Credentials Wizard**: drag & drop (or paste) your Google Cloud Service Account JSON, validate your numeric GA4 Property ID and PageSpeed API Key, optionally auto-generate an IndexNow key, and save `credentials.json` with `chmod 600` (see the [manual credentials guide](#-step-by-step-credentials-setup-from-scratch) if setting up GCP from scratch).
5. **Live API Verification & Integrity Tests**: optionally runs live OAuth2/GSC/GA4/PageSpeed smoke checks plus the automated plugin test suite.

<details>
<summary><strong>CLI Flags, Reconfiguration & Manual Clone Options</strong></summary>

```bash
# Non-interactive / targeted flags:
npx github:CheckSim/crescendo --project --env=antigravity,claude --lang=en
npx github:CheckSim/crescendo --global

# Reconfigure or update credentials later:
npx github:CheckSim/crescendo --reconfigure
# Or from inside the installed plugin folder:
npm run reconfigure

# Or clone manually and run locally:
git clone https://github.com/CheckSim/crescendo.git
cd crescendo
npm run setup
```

</details>

---

## 🧩 What's Included (4 MCP Servers)

By leveraging 4 Model Context Protocol (MCP) servers, the agent inspects real production data and provides full-funnel organic growth execution:
1. **Google Search Console** (`google-search-console`): Real search queries, impressions, CTR, average positions, sitemaps, and URL indexing inspection.
2. **Google Analytics 4** (`google-analytics`): Sessions, user acquisition channels (organic, direct, referral, social), conversions, and custom events.
3. **Google PageSpeed Insights** (`pagespeed-insights`): Core Web Vitals (LCP, CLS, INP, FCP) and mobile/desktop performance diagnostics.
4. **All-in-One Growth & Technical Suite** (`crescendo-tools`):
   - **Google & Bing Suggest**: Unlimited long-tail keyword trees & search intent mapping (100% free, zero key).
   - **Live Site Crawler & Page Auditor**: Sitemap HTTP status codes, broken links (404), H1-H3 structure, meta tags, and canonicals.
   - **Schema.org JSON-LD Validator**: Offline schema syntax and Google Rich Snippet validator.
   - **Instant Indexing (IndexNow)**: Instant URL submission to Bing, Yandex, and AI search engines.
   - **Live SERP & Competitor Intelligence**: Top 10 rankings, People Also Ask (PAA) questions, and deep competitor content scraping.
   - **Generative Engine Optimization (GEO)**: `llms.txt` linter and AI citation benchmarking (Perplexity / Gemini).
   - **Community Intent Monitor**: Reddit & Hacker News thread discovery for zero-budget organic distribution.

---

## 🧠 How It Works: Intelligent Auto-Discovery

You don't need to hardcode domain names or property IDs. The agent resolves your target website dynamically and automatically:

```mermaid
graph TD
    Start([User asks for an SEO audit or strategy]) --> Step1[1. Interrogate GSC MCP: list_sites]
    Step1 --> CheckSites{How many verified sites?}
    
    CheckSites -->|Exactly 1 site| Auto1[Auto-select site property immediately]
    CheckSites -->|Multiple sites| CheckRepo[2. Inspect Workspace Files & Prompt]
    
    CheckRepo --> MatchFound{Match found in project?}
    MatchFound -->|Yes| Auto2[Auto-select matching site]
    MatchFound -->|No| AskUser[3. Prompt user with interactive list of verified sites]
    
    Auto1 --> DetectStack[4. Auto-detect Tech Stack: Next.js, Astro, WordPress, Django, etc.]
    Auto2 --> DetectStack
    AskUser --> DetectStack
    
    DetectStack --> RunAudit[5. Execute Audit with GSC + GA4 + PageSpeed + Live Crawler + Intent Tools]
```

1. **Search Console Auto-Selection**: Interrogates `list_sites`. If your Google Service Account has access to 1 site (standard setup), it selects it automatically without prompting you. If you manage multiple properties, it matches against your workspace domain or prompts you with an interactive selection.
2. **GA4 Dynamic Aggregation**: Interrogates `ga4_get_client_context` to confirm the configured GA4 Property ID.
3. **Framework-Aware Recommendations**: Inspects your project files (`package.json`, `robots.txt`, `sitemap.xml`, etc.) to tailor code snippets, metadata tags, and Core Web Vitals fixes to your specific tech stack (e.g. Next.js, Astro, Nuxt, SvelteKit, WordPress, Shopify, Django, Flask, static HTML).

---

## 📁 Plugin Architecture

```text
crescendo/
├── bin/
│   └── cli.js                  # Interactive multi-env CLI installer (npx entrypoint)
├── package.json                # Root bin & test runner (zero CLI dependencies)
├── setup.js                    # Backward-compatible local setup wrapper
├── README.md                   # Official English documentation (GitHub)
├── README_IT.md                # Complete step-by-step Italian guide
├── LICENSE                     # MIT Open-Source License
└── .agents/
    └── plugins/
        └── crescendo/
            ├── plugin.json                 # Antigravity official plugin manifest
            ├── package.json                # MCP server dependencies & scripts
            ├── setup.js                    # Standalone setup & --reconfigure script
            ├── runner.js                   # Lightweight hybrid zero-config MCP runner
            ├── credentials.json            # Unified credentials file (GSC + GA4 + PageSpeed) [GITIGNORED]
            ├── credentials.example.json    # Template backup for export
            ├── mcp_config.json             # 100% generic MCP configuration
            ├── installer/                  # Modular wizard (env-detector, adapters, credentials, verify)
            ├── rules/
            │   └── AGENTS.md               # Persona, Role, and Data-Driven Principles
            ├── agents/
            │   └── seo.md                  # Custom Agent & Subagent definition
            ├── server/                     # Native "crescendo-tools" MCP Server (Pure Node.js)
            │   ├── index.js
            │   └── tools/ (suggest, indexnow, crawler, schema, serp, geo, community)
            ├── skills/
            │   └── crescendo/              # Standard Operating Procedures & 4 Playbooks
            └── test/
                ├── suite.test.js           # MCP server unit test suite (6 unit tests)
                └── installer.test.js       # Installer, adapters & E2E tests
```

---

## 📚 4 Built-In Specialized Playbooks

The plugin includes comprehensive, production-tested reference playbooks:

1. **[Programmatic SEO Playbook](./.agents/plugins/crescendo/skills/crescendo/references/programmatic_seo_playbook.md)**:
   - Covers 4 business archetypes: *Directory / Aggregators*, *E-Commerce & Marketplaces*, *SaaS & Software Tools*, and *Local Business & Lead Gen*.
   - Includes URL structures, anti-thin-content architecture, dynamic FAQ blocks, and Schema.org JSON-LD blueprints.
2. **[GEO & AI Search Optimization Guide](./.agents/plugins/crescendo/skills/crescendo/references/geo_ai_optimization.md)**:
   - Universal specification and template for `llms.txt` and `llms-full.txt`.
   - Strategies to get quoted as a primary source in **ChatGPT Search**, **Perplexity AI**, **Google Gemini AI Overviews**, and **Microsoft Copilot**.
3. **[Zero-Budget Growth Experiments Backlog](./.agents/plugins/crescendo/skills/crescendo/references/growth_experiments_backlog.md)**:
   - 6 actionable experiments prioritized using the **ICE Framework** (Impact, Confidence, Ease): Free tool/calculator magnets, viral URL sharing loops, SERP pixel maximizers (FAQPage), embeddable widgets, community-first distribution.
4. **[Free Tools & Diagnostics Stack](./.agents/plugins/crescendo/skills/crescendo/references/free_tools_stack.md)**:
   - Curated list of 100% free tools for keyword discovery, intent research, technical auditing, and Schema validation.

---

## 🛠️ Step-by-Step Credentials Setup from Scratch

Follow these 4 simple steps to connect Google Search Console, Google Analytics 4, and PageSpeed Insights into a single `credentials.json` file:

---

### Step 1: Google Cloud Platform (GCP) Configuration

1. Open Google Cloud Console: **[console.cloud.google.com](https://console.cloud.google.com/)**
2. Create a **New Project** (e.g., `my-seo-agent`) or select an existing one.
3. **Enable the 3 Required APIs**:
   - Go to **APIs & Services > Library**.
   - Search for and enable each of the following:
     1. **Google Search Console API** (or *Webmaster Tools API*)
     2. **Google Analytics Data API**
     3. **PageSpeed Insights API**
4. **Create a Service Account**:
   - Go to **IAM & Admin > Service Accounts**.
   - Click **+ Create Service Account**.
   - Set a name (e.g., `mcp-agent`) and click **Create and Continue**.
   - Under Role, assign *Viewer* or continue, then click **Done**.
5. **Generate & Download the JSON Key**:
   - In the Service Accounts list, click on your newly created service account.
   - Go to the **Keys** tab.
   - Click **Add Key > Create new key**.
   - Select **JSON** format and click **Create**.
   - A `.json` credentials file will download to your machine.
6. **Create a Google API Key (for PageSpeed Insights)**:
   - Go to **APIs & Services > Credentials**.
   - Click **+ Create Credentials > API Key**.
   - Copy the generated key string (starts with `AIzaSy...`).
   - *(Recommended)*: Click *Restrict Key* and limit its usage exclusively to the *PageSpeed Insights API*.

---

### Step 2: Grant Permissions in Google Search Console

1. Open **[Google Search Console](https://search.google.com/search-console)** and select your website property.
2. In the left sidebar, click **Settings** (⚙️) at the bottom.
3. Click **Users and permissions**.
4. Click **Add user** at the top right.
5. Enter the Service Account email created in Step 1 (found in the downloaded JSON file under `client_email`, e.g., `mcp-agent@my-seo-agent.iam.gserviceaccount.com`).
6. Set Permission to: **Owner** or **Full**.
7. Click **Add**.

---

### Step 3: Grant Permissions & Retrieve GA4 Property ID

1. Open **[Google Analytics](https://analytics.google.com/)** and select your GA4 property.
2. In the lower-left corner, click **Admin** (⚙️).
3. Under the *Property* column, click **Property Access Management**.
4. Click the **+** button in the top right > **Add users**.
5. Enter the Service Account email (`client_email`), assign the **Viewer** role, and click **Add**.
6. **Retrieve your GA4 Property ID**:
   - Still under *Admin*, click **Property Details**.
   - In the top right corner, copy your 9-digit **PROPERTY ID** (e.g., `123456789`).

---

### Step 4: Configure the Unified `credentials.json` File

1. If you already ran `npm run setup`, `credentials.json` has already been generated from the template. Otherwise, place or duplicate the file inside the plugin folder:
   - For project installation: `.agents/plugins/crescendo/credentials.json`
   - For global installation: `~/.gemini/config/plugins/crescendo/credentials.json`
2. Open `credentials.json` with your code editor, paste your Google Cloud Service Account credentials, and **fill in the two extra fields at the bottom**:
   - `"ga4_property_id"`: your 9-digit GA4 ID (e.g., `"123456789"`).
   - `"google_api_key"`: your Google Cloud API Key (e.g., `"AIzaSy..."`).

Your finalized `credentials.json` will look like this:

```json
{
  "type": "service_account",
  "project_id": "your-gcp-project-id",
  "private_key_id": "your-private-key-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\nYOUR_PRIVATE_KEY_HERE\n-----END PRIVATE KEY-----\n",
  "client_email": "mcp-agent@your-gcp-project-id.iam.gserviceaccount.com",
  "client_id": "123456789012345678901",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/mcp-agent%40your-gcp-project-id.iam.gserviceaccount.com",
  "universe_domain": "googleapis.com",
  "ga4_property_id": "YOUR_GA4_PROPERTY_ID",
  "google_api_key": "YOUR_GOOGLE_CLOUD_API_KEY"
}
```

> [!TIP]
> Standard Google Auth libraries automatically ignore extra fields (`ga4_property_id` and `google_api_key`), while our built-in `runner.js` dynamically extracts them at runtime to configure all 3 MCP servers in parallel without manual environment variables!

---

## 💬 Natural Language Prompt Examples

Once configured, interact with the agent directly in the chat:

* **Keyword Audit & Quick Wins**:
  > *"Analyze our top queries by impressions on Search Console over the last 28 days and identify 5 quick wins in positions 4-15 to bring to top 3."*
* **Core Web Vitals Diagnostics**:
  > *"Run a PageSpeed Insights mobile audit for the homepage and highlight top opportunities to improve LCP under 2.5s."*
* **Traffic Acquisition & Conversions**:
  > *"What are our main traffic acquisition channels on GA4 over the last 14 days and which landing pages have the highest engagement?"*
* **Indexing Check**:
  > *"Inspect the indexing status of `https://mywebsite.com/landing-page` on Google Search Console."*
* **Programmatic SEO Design**:
  > *"Help me design a programmatic landing page template for our e-commerce product category based on our Search Console intent data."*
* **Generative Engine Optimization (GEO)**:
  > *"Generate an optimized `llms.txt` and `llms-full.txt` file for our website based on our core services."*

---

## 🔧 Troubleshooting & FAQ

### 1. Error: `403 Forbidden` on Google Search Console
* **Cause**: The Service Account email is not added as a user in GSC, or lacks sufficient permissions.
* **Fix**: Open GSC > *Settings* > *Users and permissions*, and make sure `client_email` is listed with **Owner** or **Full** permissions.

### 2. Error: `User does not have sufficient permissions` on Google Analytics 4
* **Cause**: The Service Account has not been granted access to the GA4 Property.
* **Fix**: Open GA4 > *Admin* > *Property Access Management*, click `+`, add the `client_email`, and grant the **Viewer** role.

### 3. Error: `Quota Exceeded` or slow response on PageSpeed Insights
* **Cause**: The `google_api_key` field is missing or invalid in `credentials.json`.
* **Fix**: Generate an API Key in Google Cloud Console, enable the *PageSpeed Insights API*, and paste the key string into `"google_api_key"`.

### 4. How do I switch between multiple websites?
* If your Service Account has access to multiple domains in Search Console, simply tell the agent which site you want to analyze (e.g. *"Analyze site2.com"*), or the agent will present the list of available properties.

---

## 🔒 Security & Git Best Practices

> [!CAUTION]
> **NEVER COMMIT `credentials.json` TO GITHUB OR ANY PUBLIC REPOSITORY!**

`credentials.json` contains your private Service Account RSA key. The repository includes a pre-configured `.gitignore` file that automatically excludes `credentials.json`. Always keep your secrets safe.

---

## 📄 License
Released under the [MIT License](LICENSE).
