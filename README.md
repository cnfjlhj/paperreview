# paperreview

[中文] | [English](README.en.md)

这是一个从 [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook) 里拆出来的独立 skill / CLI 小仓，聚焦一件事：
**把接近定稿的论文 PDF 提交到 `paperreview.ai`，并轮询拉回结果。**

它不是本地论文自审工作流本体；更适合做“已经基本改完，再拉一个外部第二意见”的那一步。

## 适用场景

- 论文已经接近定稿
- 你已经先做过本地 review
- 想再拿一个外部服务视角做补充判断
- 想避免手工网页上传，改用更可复现的 CLI 流程

## 仓库内容

- [`SKILL.md`](SKILL.md)：skill 入口说明
- [`scripts/submit_http.py`](scripts/submit_http.py)：提交 PDF 并拿 token
- [`scripts/watch_review.py`](scripts/watch_review.py)：轮询结果并保存 `.json` / `.md`

## 快速开始

先做 dry-run：

```bash
python scripts/submit_http.py --pdf "/path/to/paper.pdf" --dry-run
```

真正提交：

```bash
python scripts/submit_http.py --pdf "/path/to/paper.pdf" --venue ICLR --email "you@example.com" --submit
```

轮询结果：

```bash
python scripts/watch_review.py --pdf "/path/to/paper.pdf"
```

## 注意事项

- `--submit` 是真实外部副作用，不可逆，默认应先 `--dry-run`
- 公共版本不内置个人邮箱，提交时请显式传 `--email`
- 这个仓高度依赖 `paperreview.ai` 当前公开接口的可用性
- 它不能替代本地论文自审，只更适合作为后续外部二审桥接

## 关联主仓

- 主仓首页：<https://github.com/cnfjlhj/ai-collab-playbook>
- 更完整的本地自审 workflow：<https://github.com/cnfjlhj/paper-review-pipeline>
