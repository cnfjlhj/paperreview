# paperreview

[中文](README.md) · English

Submit a near-final PDF to [paperreview.ai](https://paperreview.ai) from the command line. A second Python script saves the review beside that version of the paper as readable Markdown and raw JSON.

**Submitting sends the manuscript to a third party.** For a draft that needs to stay out of external review services, use the checklists in [paper-review-pipeline](https://github.com/cnfjlhj/paper-review-pipeline).

## Check the file locally

From the repository root, replace `paper.pdf` with your file path.

```bash
python -m pip install requests
python scripts/submit_http.py --pdf paper.pdf --dry-run
```

Look for `mode: dry-run (no network calls)`. The script checks the path and PDF header. It hasn't contacted the service or reviewed the paper's contents.

## Submit a paper you can share

The following command uploads the PDF and sends your email address and venue to the service. Replace the example email first. The script has no undo command.

```bash
python scripts/submit_http.py --pdf paper.pdf --venue ICLR --email "you@example.com" --submit
```

When the service returns a token, the [submission script](scripts/submit_http.py) saves it to `paper.pdf.paperreview.token.txt` by default. Keep that file to resume checking the review without another upload.

## Fetch the review

```bash
python scripts/watch_review.py --pdf paper.pdf
```

The [watcher](scripts/watch_review.py) polls every 10 minutes for up to 48 hours by default. Add `--once` for a single check. When you see `READY: saved`, open the timestamped `.md` file. The raw JSON includes the token, so keep it, the token file and submission logs out of version control.

Both scripts depend on the website's endpoints. After a timeout, check whether you already have a token before submitting again. See [SKILL.md](SKILL.md) for more options.

From [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook).
