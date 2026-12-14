# 2026-12-10 git 同步脚本重生成（scripts/sync.sh）

## 结论

- `scripts/sync.sh` 全量重写，按 skill `git-fork-sync-script` §2 骨架落地：merge（默认）与 rebase 双模式、stash 按 SHA 定点还原、失败自动回滚、只在工作分支 `adrian` 上对齐、成功路径收尾刷新 CodeGraph。
- 旧脚本被替换的原因：旧版对工作分支做 squash 提交并裸 `git stash pop`——squash 重写历史违反 skill 红线「不丢提交、merge 模式原 SHA 不变」，裸 pop 会误吞用户既有 stash。
- `ensure_ignored` 在 skill 原版上做了一处必要偏离：`git check-ignore` 一律加 `--no-index`。本仓库实测裸版会每次运行往 `.gitignore` 重复追加 `.progress/`（坑 21 无限增长），且追加永远修不好它的 rc=1（见依据 2）。
- 脚本不擅自清理被跟踪内容：`docs/sourceReader/.progress/` 里的被跟踪文件只 warn，是否 `git rm --cached` 由用户决定（诊断≠授权改代码）。

## 依据

1. 远端拓扑（ls-remote / rev-parse 实证）：`origin=git@github.adrian9778:adrian9778/freellmapi`，`upstream=https://github.com/tashfeenahmed/freellmapi.git`；工作分支 `adrian`（11 个独有提交），`main` 落后 `upstream/main`。
2. `.progress` 误报根因：`docs/sourceReader/.progress/` 含被跟踪文件（由 adrian 提交 e3651493、d219d9d6 引入，upstream/main 与 main 均无）；`git check-ignore` 默认查索引，目录含被跟踪文件⇒恒 rc=1「未忽略」，与 `.gitignore` 规则无关。裸版 ensure_ignored 的「missing→追加」分支因此每次都触发，且追加后 rc 仍为 1。`git 2.56.0` 支持 `--no-index`，实测 `git check-ignore --no-index -v docs/sourceReader/.progress/` 匹配根 `.gitignore:30 .progress`。
3. 验证留痕：`bash -n` 通过；`--dry-run` rc=0 且仅打印 tracked 警告、不打印追加；`.gitignore` 行数保持 30 不变。
4. 二轮复核发现并修复第 1 条遗留的真 bug：skill 骨架原版的 `run bash -c 'printf "\n%s/\n" >> "$1"' _ .gitignore "$name"` 中格式串**未传参数**（`$2` 从未被引用），`%s` 展开为空，追加的是畸形孤立 `/` 而非 `testdir/`。已改为 `printf -v append_line "\n%s/" "$name"; printf '%s\n' "$append_line" >> .gitignore`，用 `od -c` 实测输出为 `\ntestdir/\n`。

## 影响与遗留

- 真实同步（含 `fetch upstream`、`reset main`、`push`）尚未执行——按铁律 #8 由用户手动跑 `bash scripts/sync.sh` 拍板。
- `docs/sourceReader/.progress/` 的被跟踪文件是 fork 侧历史提交带入的（upstream 无此内容），脚本每次运行会持续 warn；用户清理（`git rm -r --cached docs/sourceReader/.progress` + 提交）后警告消失。
- dry-run 下 `main 与上游比对` 显示跳过属预期：比对依赖 sync_main 的 fetch/reset，dry-run 不落盘。
- skill `git-fork-sync-script` 真源（`~/.dsh/skills/git-fork-sync-script/SKILL.md:303`）同一 printf bug 已同步修复，并按铁律 #1 当场同步 5 个镜像目录（`~/.workbuddy-ai`、`~/.qoder-cn`、`~/.qoder`、`~/.grok`、`~/.agents` 各 `skills/git-fork-sync-script/SKILL.md`），diff -q 全部一致。
