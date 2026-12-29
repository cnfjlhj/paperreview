# paperreview

中文 · [English](README.en.md)

用两条 Python 命令把接近定稿的 PDF 交给 [paperreview.ai](https://paperreview.ai) 评阅，再把返回的意见存到论文旁边。下次打开稿子，就能找到同一版的 Markdown 评语和原始 JSON。

**这一步会把论文交给第三方。** 如果稿件不方便外传，或你只想自己查论证和引用，可以直接用 [paper-review-pipeline](https://github.com/cnfjlhj/paper-review-pipeline)。

## 先在本地检查

在仓库根目录运行，把 `paper.pdf` 换成自己的文件路径。

```bash
python -m pip install requests
python scripts/submit_http.py --pdf paper.pdf --dry-run
```

看到 `mode: dry-run (no network calls)`，说明脚本完成了路径和文件头等基本检查。它还没有联系评阅服务，也没有判断论文内容。

## 确定可以外传，再提交

以下命令会实际上传 PDF，并把你填写的邮箱和会议名称提交给服务。请先替换示例邮箱。脚本没有撤回功能。

```bash
python scripts/submit_http.py --pdf paper.pdf --venue ICLR --email "you@example.com" --submit
```

成功拿到 token 后，[提交脚本](scripts/submit_http.py) 默认把它写入 `paper.pdf.paperreview.token.txt`。保留这个文件就能接着查进度，无需重复上传。

## 取回评语

```bash
python scripts/watch_review.py --pdf paper.pdf
```

[查询脚本](scripts/watch_review.py) 默认每 10 分钟查一次，最多等 48 小时。加 `--once` 只查一次。看到 `READY: saved` 时，打开带时间戳的 `.md` 阅读评语。原始 `.json` 里也有 token，请和 token 文件、提交日志一起保密，别提交到 Git。

两个脚本都依赖网站接口。遇到超时，先确认是否已经收到 token，避免重复提交。更多选项见 [SKILL.md](SKILL.md)。

来自 [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook)。
