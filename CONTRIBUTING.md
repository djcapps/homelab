# Checking changes

This repository documents a personal lab. Project pages describe the installed systems; the Kuma manifest and offline fixtures are explicitly labeled examples. No check in this repository deploys anything.

Use Python 3.12 or newer for development tooling. The two standalone audit tools support Python 3.11 or newer.

```sh
python -m venv .venv
# Activate the environment using your shell's normal command.
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m ruff check .
python -m ruff format --check .
python tools/check_repository.py
```

The tests cover missing and stale backups, unrecognized input, future timestamps, inconsistent guest identity, stale network assumptions, GPU role mismatches, and insufficient or invalid memory readings. The repository check validates relative links, YAML relationships, prose rules, common credential patterns, and image metadata. It is a guardrail, not a complete secret detector.

Validate the Kubernetes objects with [kubeconform](https://github.com/yannh/kubeconform):

```sh
kubeconform -strict -summary -kubernetes-version 1.36.0 kubernetes/uptime-kuma/kuma.yaml
```

Schema validation checks API shape. It cannot prove that the image starts, the storage provisioner works, or the proposed resource budget is adequate. The example has not been deployed.

Before publishing changes, run [Gitleaks](https://github.com/gitleaks/gitleaks) against both the files and Git history, then inspect the staged diff and each image. For recordings, review the complete selected segment, including moving labels and temporary tooltips. Pattern checks cannot recognize a family photograph, private document, or identifying screen content. OCR can help locate text but does not replace visual review.

Re-export derivatives without EXIF, GPS, XMP, embedded thumbnails, comments, or source container metadata. Remove audio unless it has been separately reviewed. Cover credentials and unrelated personal information before resizing and encoding; small text is not a privacy measure. Review public management endpoints before publishing. Ordinary lab labels, private LAN addresses, and readings can remain visible. Keep original captures and raw inventories outside this repository and record transformations privately. JPEGs can be up to 3,840 pixels on the long edge so readers can open a model close-up at full size. Keep PNGs and GIFs within 2,000 pixels. Stills have an 800 KB limit, GIFs 20 MB and MP4 clips 25 MB. Short excerpts keep the repository practical to clone.

```sh
gitleaks dir . --redact
gitleaks git . --redact
git diff --cached --check
git diff --cached
```

The history scan requires an initialized repository with commits. CI runs the offline Python, document, and configuration checks; it has no lab credentials. Publication review and deployment approval remain separate from those checks.
