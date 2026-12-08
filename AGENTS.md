# 🛰️ `github-issueops-agent` 异步工单守护引擎契约 (AGENTS.md)

> **位置**：`/home/android/agy-ops/github-issueops-agent/`（兼容软链 `/data/workspace/github-issueops-agent`）  
> **定位**：7×24h GitHub Issues 异步工单认领与自愈执行守护进程。

## 1. 运行架构与边界
- **守护托管**：由用户级 `systemd` 单元 `command-center-issueops.service` 托管运行（`src/main.py --daemon`）。
- **核心配置**：`config.json`（受 `.gitignore` 忽略，**严禁提交真实 Token**）；`config.example.json` 为提交模板。
- **工作区根路径**：`workspace_root` 指向 `/home/android/agy-ops`（旧路径 `/data/workspace` 保留软链兼容）。

## 2. 工程与验证命令
```bash
# 查看守护状态与最近日志
systemctl --user status command-center-issueops.service
journalctl --user -u command-center-issueops.service -n 50 --no-pager

# 运行单元测试
python3 -m unittest discover -s tests -p "test_*.py" -v
```
