# Edge 启动与专用研究配置文件参考

仅当本地回环 CDP 调试端点（通常为 `http://127.0.0.1:9222/json/version`）不可用，需要启动或核验专用 Microsoft Edge 研究窗口时阅读本文件。

## 专用研究配置文件路径

使用独立于当前项目、工作目录及用户日常 Edge 的持久化专用研究配置文件（跨任务、跨浏览器重启保留，绝不作为任务清理删除）：

- **Windows**：`%LOCALAPPDATA%\CodexBrowser\EdgeResearch`（固定跨宿主专用目录名）。从操作系统解析 `LocalApplicationData`，禁止硬编码用户名。
- **Linux**：`${XDG_CONFIG_HOME:-$HOME/.config}/codex-browser/edge-research`。仅当 `XDG_CONFIG_HOME` 为绝对路径时采用，否则回退至 `$HOME/.config`。

**跨环境路径解析规则**：
- 必须在**运行浏览器的主机与操作系统用户**下解析路径。若 Agent 运行在 WSL 或容器中而 Edge 运行在 Windows 宿主机，必须使用 Windows 配置文件路径而非 Linux 路径。若无法确定浏览器所在主机或用户，先诊断不匹配问题，不得在 Agent 主目录或项目工作区另建配置。
- 目录存在时直接复用，仅缺失时创建；绝不为新会话使用项目内 `.agents-edge-session`、临时目录或用户日常 Edge 配置。不在 Windows 与 Linux 间共享同一活动配置目录，也不假设凭据可跨系统迁移。

## 启动命令

执行前先核实调试端点确实不可用，并确认 Edge 可执行文件存在。

### Windows（PowerShell）

```powershell
$edgePath = 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
if (-not (Test-Path -LiteralPath $edgePath)) {
    $edgePath = 'C:\Program Files\Microsoft\Edge\Application\msedge.exe'
}
if (-not (Test-Path -LiteralPath $edgePath)) {
    throw 'Edge executable not found; locate the installed application first.'
}
$edgeLocalData = [Environment]::GetFolderPath('LocalApplicationData')
if ([string]::IsNullOrWhiteSpace($edgeLocalData)) {
    throw 'LocalApplicationData could not be resolved; do not fall back to a project or temporary directory.'
}
$edgeProfilePath = Join-Path $edgeLocalData 'CodexBrowser\EdgeResearch'
if (-not (Test-Path -LiteralPath $edgeProfilePath)) {
    New-Item -ItemType Directory -Path $edgeProfilePath -Force | Out-Null
}
if (-not (Test-Path -LiteralPath $edgeProfilePath -PathType Container)) {
    throw 'The research profile path exists but is not a directory.'
}
& $edgePath --remote-debugging-port=9222 --remote-debugging-address=127.0.0.1 --user-data-dir="$edgeProfilePath" --new-window 'about:blank'
```

### Linux（Bash，于用户图形桌面会话中运行）

```bash
(
    set -eu
    edge_path=''
    for edge_candidate in microsoft-edge microsoft-edge-stable microsoft-edge-beta microsoft-edge-dev; do
        if command -v "$edge_candidate" >/dev/null 2>&1; then
            edge_path=$(command -v "$edge_candidate")
            break
        fi
    done
    if [ -z "$edge_path" ]; then
        printf '%s\n' 'Edge executable not found; locate the installed application first.' >&2
        exit 1
    fi
    case "${XDG_CONFIG_HOME:-}" in
        /*) edge_config_root=$XDG_CONFIG_HOME ;;
        *) edge_config_root="${HOME:?HOME must be set}/.config" ;;
    esac
    case "$edge_config_root" in
        /*) ;;
        *) printf '%s\n' 'The profile root must be an absolute path.' >&2; exit 1 ;;
    esac
    edge_profile_path="$edge_config_root/codex-browser/edge-research"
    if [ ! -d "$edge_profile_path" ]; then
        (umask 077; mkdir -p -- "$edge_profile_path")
    fi
    "$edge_path" --remote-debugging-port=9222 --remote-debugging-address=127.0.0.1 \
        --user-data-dir="$edge_profile_path" --new-window 'about:blank'
)
```

## 启动设置与平台限制

- **Linux 图形会话**：手动登录认证需要可用图形会话；若无图形会话，应报告限制或连接已授权且可达的回环会话，绝不静默切为无头模式（headless）或添加 `--no-sandbox`。
- **禁用自动恢复旧会话**：不得传入 `--restore-last-session`。首次配置该专用研究配置文件时，在 Edge 正常设置界面中将“启动时”设为“打开新标签页”而非“恢复上次会话”（不改日常配置，不直接编辑活动偏好或会话数据库）。仅传 `about:blank` 与 `--new-window` 不能证明策略或崩溃恢复不会重开旧页，启动后须核实实际窗口；如旧页面出现，按 [任务浏览器会话参考](task-sessions.md) 处理。
- **Shadow DOM 设置项核查**：核对 Edge 设置页选项文本与选中状态时，若嵌套 Shadow DOM 使普通 `innerText` 为空，改用无障碍树（accessibility tree）检查，不得凭空文本误判设置项不存在。
