# baba1059

已安装 [PPT Master](https://github.com/hugohe3/ppt-master)（v6.10.1，MIT 许可）作为 Claude Code 项目技能。

- 技能位置：`.claude/skills/ppt-master/`（在本仓库打开 Claude Code 即自动加载）
- 原始素材放在 `projects/` 下（该目录内容默认不提交）
- 安装依赖：`pip install -r requirements.txt`（需要 Python 3.10–3.14）
- 可选 AI 生图：复制 `.env.example` 为 `.env` 并填入密钥（`.env` 已被 git 忽略）

用法示例（在 Claude Code 对话中）：

```
请用 projects/q3-report/report.pdf 这份文件生成一份 PPT
```
