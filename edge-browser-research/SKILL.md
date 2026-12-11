---
name: edge-browser-research
description: 操作经授权的本地 Microsoft Edge 研究会话，用于网站登录认证、学术数据库论文检索、任务窗口恢复以及可核验的论文下载。
---

# Edge 浏览器研究（Edge Browser Research）

使用用户授权的本地浏览器会话访问所请求的站点。将“建立连接”“机构访问权限”“下载完成”和“文档可读性”作为彼此独立的观察结果分别确认。

## 契约与输入

接受已授权的站点/入口、所请求的访问测试/检索/下载操作，以及任何既有的任务或会话记录。根据对应操作返回观察到的访问状态、候选列表、已检查页面证据或已核验文件。新请求不要求已有任务记录；文件格式校验与内容可读性仍属于独立观察项。

本工作流要求本地具备可用的 Microsoft Edge 与经授权的浏览器控制权限。只检查与当前任务相关的页面，保留无关窗口，并保留专用的认证配置文件（profile）。端口可达本身不等于授权。既有授权自动延续；仅在确实缺少访问权或权限时才向用户请求。

## 选择访问路径

- 复用已有任务状态，并依据共享的[存储约定](../research-browser/SKILL.md#工作目录约定)解析保留记录与下载位置。外部页面导航与检索遵循[共享预算](../research-browser/SKILL.md#共享外部调用预算)。只阅读适用的政策章节，并在后续轮次中延续同一任务。
- 检查当前可用的浏览器工具与本地运行时。优先复用可用的浏览器工具或已有的 Edge CDP 端点，再考虑建议安装 MCP 或新依赖。
- 本工作流不授权访问无关标签页、修改账号设置、更改代理配置、导出凭据或向第三方上传资料。密码、多因素认证（MFA）和验证码（CAPTCHA）均由用户在浏览器中亲自完成。认证核验通过后继续执行，不要重复索取相同授权。
- 远程网页读取服务不会继承本地浏览器 Cookie、校园网权限或 v2rayN 路由。在 Edge 中可成功访问，不代表命令行 HTTP 请求走的是同一网络路径。

## 区分浏览器配置文件与任务会话

下述全局配置文件用于跨项目保存浏览器偏好与登录状态。任务页面、检索进度和恢复指引则属于 `.agents-work/<task-id>/browser/session.json`，并登记在该任务的 `index.md` 中。绝不得将浏览器配置文件、Cookie、密码或 Chromium `Sessions/` 文件复制到任务目录中。同一配置文件下的不同窗口共享认证与存储，并不隔离账号。

在创建、恢复、保存检查点或关闭任务窗口前，先阅读[任务浏览器会话参考](references/task-sessions.md)。新任务在共享研究配置文件中打开一个新的空白窗口。继续既有任务时，先检查其是否已有打开的窗口，仅恢复该任务记录的安全页面。不要根据当前碰巧打开的标签页或上一次浏览器会话来推断活动任务。

## 连接 Edge

仅连接本机回环调试端点，且仅检查与任务相关的标签页。优先使用专用研究配置文件；启用调试即意味着拥有所连接浏览器的控制权。若用户已开启调试，先检查端点与相关页面，不要无故重启 Edge 或替换其配置文件。

使用独立于当前项目和工作目录的持久化专用研究配置文件：

- Windows：`%LOCALAPPDATA%\CodexBrowser\EdgeResearch`。从操作系统解析 `LocalApplicationData`，不要硬编码用户名。
- Linux：`${XDG_CONFIG_HOME:-$HOME/.config}/codex-browser/edge-research`。仅当 `XDG_CONFIG_HOME` 为绝对路径时才采用，否则使用 `$HOME/.config`。在运行浏览器的那台主机上解析路径，包括 Agent 运行在 WSL 或容器内的情况：Windows 下的 Edge 实例必须使用 Windows 配置文件路径，而非 Linux 路径。

按浏览器所属操作系统用户解析配置文件，而非沙箱或容器内的其他账户。如果无法确定浏览器所在主机或用户，应先诊断该不匹配问题，不要在 Agent 的主目录或工作区中另建配置文件。

选定目录存在时直接复用，仅在缺失时创建。切勿为新的研究会话使用项目本地的 `.agents-edge-session`、临时目录或用户的日常 Edge 配置文件。这些路径与具体操作系统和用户绑定，不要在 Windows 和 Linux 间共享同一活动配置文件，也不要假定凭据可在两者间迁移。

首先检查现有的回环 CDP 端点（通常为 `http://127.0.0.1:9222/json/version`）。如果它可用且已针对当前任务授权，则直接连接而无需重启 Edge 或迁移其活动配置文件，随后按上述会话规则选择或创建当前任务的窗口。复用浏览器进程并不意味着将其既有页面归属给当前任务。如果固定配置文件已被占用但没有可用调试端点，应诊断该实例；不要使用同一配置文件启动竞争实例，也不要删除配置文件锁。不要强行迁移既有的旧配置文件。

在控制现有端点前，应通过已知的授权启动信息或限定范围的本地进程元数据，核实其对应的浏览器实例与配置文件。仅凭端口可达或 `/json/version` 返回成功，不足以证明它正在使用预期配置文件。若复用了经明确授权的旧实例，应如实报告该例外，不得宣称使用了固定研究配置文件。不要附加到未知实例，也不要终止占用端口的进程；应诊断不匹配之处并保留授权实例。

如果调试端点不可用，向用户说明“能手动浏览的普通 Edge 窗口无法自动受控”。在用户授权范围内启动专用研究窗口，或在需要手动启动时提供下列对应命令。仍需按前述要求先检查端点，并确认可执行文件路径存在。

Windows（PowerShell）：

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

Linux（Bash，在用户的图形桌面会话中运行）：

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

在 Linux 上，手动认证需使用可用的图形会话。若无图形会话，应报告该限制或连接到已授权且可达的回环会话；不得静默切为无头模式（headless），也不得添加 `--no-sandbox`。

不要传入 `--restore-last-session`。建立本工作流时，请检查专用研究配置文件在 Edge 自身的启动设置；通过正常设置界面将其配置为打开新标签页，而非恢复上次会话。不要更改日常 Edge 配置文件，也不要直接编辑活动中的偏好或会话数据库。仅传入 `about:blank` 和 `--new-window` 并不能证明启动设置、策略或崩溃恢复不会重新打开旧页面。启动后应核实实际窗口；如旧页面重新出现，按任务会话参考处理。

专用配置文件不会继承用户日常 Edge 的登录状态。复用该配置文件可保留已保存的浏览器状态，但网站登录仍可能过期；需要时应核验访问状态，并由用户完成登录、MFA 或验证码。将配置文件保留在研究工件之外，绝不把其中的 Cookie 或凭据复制到 `.agents-work/`。需要时请用户在研究窗口中打开图书馆/数据库入口并完成认证。跨任务和浏览器重启均保留该配置文件，不要将其当作任务清理内容删除或重置。

用户可自行确认 `http://127.0.0.1:9222/json/version` 能打开，但 Agent 必须独立验证端点连通性；仅凭用户确认不足以证明当前工具能够连接。不要要求用户在对话中粘贴调试器的 WebSocket URL 或认证数据。

## 页面检查与检索

使用宿主暴露的浏览器工具或可用的本地 CDP 能力；本技能不自带封装好的浏览器辅助脚本。检查实际工具或协议 schema，并使用实时会话中的当前 target ID。

- 有原生浏览器工具时，优先用其进行导航、填表、提交检索和交互操作。否则在用户授权任务范围内使用本地 CDP 的 `Target.createTarget`、`Page.navigate` 和 `Runtime.evaluate`。对于会打开新标签页或触发下载的授权点击，设置 `userGesture: true`。应等待并观察实际结果状态，而不要假定 `.click()` 必然成功。
- 不要编造辅助子命令，也不要假设存在通用的检索或表单 API。使用实际可用的 CDP/浏览器能力，或准确指出缺失能力。
- 通过实际的图书馆入口导航，并保留由此产生的会话与代理主机。当授权页面走图书馆代理时，不要将其替换为未经代理的出版商直连地址。
- 在采用抽取文本前先检查元素可见性。验证码（CAPTCHA）文本在验证通过后仍可能残留在屏幕外的 DOM 中；仅凭 `innerText` 或非零元素矩形不能证明拦截仍处于激活状态。需检查其显示位置及页面实际拦截状态。
- 区分“机构访问权限”与“个人账号登录”。页面上出现机构名称或“Access provided by”等标识有助于识别会话，但实际文章阅读或下载权限仍需实测。即使辅助标签页随后跳转到登录页，下载本身仍可能已完成；报告失败前先检查已保存的文件。
- 避免记录签名链接、回调 URL（return URL）或不透明认证参数。使用稳定的公开文章 ID、DOI、标题或脱敏后的机构入口作为持久化出处。

## 下载与核验

触发下载前，先创建当前任务的 `downloads/` 目录，并通过可用的浏览器工具或受支持的 CDP 下载设置命令配置该目标路径。浏览器级设置需与其他任务窗口协调。点击时选择真正可点击的控件而非外层容器 `span`，重试前先观察导航或下载状态变化。

通过可用的下载事件/历史记录与实际落盘文件共同核验下载完成；若无法确认完成状态，应报告该限制。核实文件非空且符合预期格式，而非登录页或错误页；在任务索引中记录文件路径、大小或哈希以及脱敏来源。当知网（CNKI）或其他数据库提供多种全文格式时，优先下载 PDF；仅在无 PDF 时保留 CAJ/KDH。保留真实格式，并按需校验 PDF 或 CAJ/KDH 文件头签名；重命名扩展名既不能转换格式，也不能证明解析器支持。全程沿用同一任务 ID 与共享预算。

论文全文阅读遵循共享的[保留源文规则](../research-browser/SKILL.md#工作目录约定)。对于访问测试、元数据检索和纯下载请求，按对应观察结果如实报告，不得宣称已完成全文阅读。

- 若出版商直接打开 PDF 预览而非下载，检查预览页的 `iframe`/`embed` 源地址。使用常规下载控件，或在用户授权该文件的前提下执行同会话浏览器获取。写盘前校验响应内容；不得把认证 URL 发给远程读取服务，也不得静默导出浏览器 Cookie 交给独立 HTTP 客户端。
- 按数据库分别报告结果。单篇文章下载成功不代表该库下所有期刊、年份、学位论文或文件格式均有权限。下载校验通过也不代表文档可读性已获确认。

## 停止条件与输出

- 遵守共享的外部调用与费用预算。本地 DOM 检查不消耗外部尝试次数；页面导航与文件获取消耗次数。若登录页、预览、人机验证、取消或超时已解释了下载缺失，不要盲目重复点击。若下载仍在进行中，等待可观察的完成事件或执行有界等待，而非发起重复下载。
- 认证失败后，必须待会话状态更新并核验后才可重试。由用户完成人机验证；不得自动化破解验证码或绕过订阅限制。
- 按任务类型返回脱敏结果：发现候选（标题、稳定 URL/ID、相关性）；页面证据（URL、精确原文片段与锚点、观察到的访问与覆盖情况）；下载结果（保存路径、来源 ID/URL、完成状态、大小/哈希、格式检查）。不要编造 HTTP 状态码或抽取结果。用用户语言返回真实结果与剩余限制。
- 在经授权关闭窗口前，先为当前任务的安全页面与进度保存检查点。仅关闭经核实归属当前任务的 target/窗口，并保留持久化全局配置文件。不要把浏览器级 `Browser.close`、终止所有 Edge 进程或关闭其他任务窗口当作常规清理；此类操作必须有涵盖该范围的明确用户请求。

## 验证

针对修改后的自动化逻辑，使用与实际浏览器工具或 CDP 实现相匹配的检查进行验证；线上站点实测需具备对应任务授权与预算。单篇实测文章只验证了该会话、该文章与该格式，不能代表所有数据库权限或解析器能力。

如涉及任务会话变更，同时对照任务会话参考中的验收检查项。将“配置文件复用”“任务页面恢复”和“当前站点认证状态”作为三个独立结果分别报告；标签页恢复或本地存在 Cookie 数据库，并不代表当前登录仍然有效。
