# paperreview

[中文](README.md) | English

This is a standalone spin-out from [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook), focused on one job:
**submit a near-final paper PDF to `paperreview.ai` and poll for the returned review artifacts.**

This is not the main local paper-review workflow. It is better used as the external second-opinion step after a local review pass.

## When to Use It

- Your paper is already near final
- You have already done a local review pass
- You want an extra external signal before submission
- You want a repeatable CLI flow instead of manual web upload

## Repository Contents

- [`SKILL.md`](SKILL.md): the skill entry point
- [`scripts/submit_http.py`](scripts/submit_http.py): submit the PDF and get a token
- [`scripts/watch_review.py`](scripts/watch_review.py): poll and save `.json` / `.md` outputs

## Quick Start

Dry-run first:

```bash
python scripts/submit_http.py --pdf "/path/to/paper.pdf" --dry-run
```

Real submit:

```bash
python scripts/submit_http.py --pdf "/path/to/paper.pdf" --venue ICLR --email "you@example.com" --submit
```

Poll results:

```bash
python scripts/watch_review.py --pdf "/path/to/paper.pdf"
```

## Notes

- `--submit` is a real irreversible external side effect, so dry-run should come first
- The public version ships with no fixed email; pass `--email` explicitly for real submissions
- This repo depends heavily on the current public `paperreview.ai` interface
- It is not a replacement for local paper review; it is a bridge to an external second opinion

## Origin

- Main repo: <https://github.com/cnfjlhj/ai-collab-playbook>
- Local review companion repo: <https://github.com/cnfjlhj/paper-review-pipeline>
