# Claude 防封实测：用固定 IP 登录 Claude Pro，让 Mac 上的 Claude Code 接入 CLIProxyAPI

## 🌐 谈 Claude「防封」：固定 IP 有什么实际作用？

用「梯子」登录 Claude 时，如果今天选一个节点、明天换另一个，Claude 看到的公网 IP 也可能跟着变。**把网页登录和 CPA 调用都放在一台有固定公网出口的服务器上，相比频繁切换代理节点，最直接的优势是两者可以长期使用同一个出口 IP。** 即使 Mac 从家里的 Wi-Fi 切到手机热点，只要服务器上的 Chrome 和 CPA 仍走原来的出口，Claude 看到的请求来源就可以保持一致。

![CPA 架构图：首次授权时，Mac 通过 TigerVNC 操作服务器上的 Chrome；日常调用时，Mac 的 Claude Code 通过 SSH 隧道访问 CPA。两条路径共用服务器配置的公网出口。](cpa-mac-architecture.png)

固定 IP 来自服务器的网络配置，CPA 本身不会分配固定 IP。这次实测验证了登录和调用可以经由同一台服务器完成；至于固定出口能让封号概率降低多少，目前没有可靠的对照数据支持“防封效果好很多”这一结论。

本文使用 Debian 12 amd64 和 CLIProxyAPI（CPA）8.1.7。首次授权时，用 TigerVNC 进入服务器桌面，在服务器的 Chrome 中登录；平时在 Mac 终端运行 Claude Code。已有有效授权的读者可在第 1 步建立隧道后直接跳到第 6 步。

CPA 会接触 Claude 的 OAuth 凭据。项目提供这种接入方式，Anthropic 将订阅登录用于官方客户端，并限制第三方代用户转发订阅请求。Pro 不含 Console API 用量；面向其他用户提供服务时，使用正式 API Key 并单独计费。[项目登录说明](https://help.router-for.me/cn/configuration/provider/claude-code) · [Anthropic 凭据规则](https://code.claude.com/docs/en/legal-and-compliance#authentication-and-credential-use)

## 1 在 Mac 终端 A 连接服务器

把 `server.example.com` 和私钥路径换成自己的。下例假设服务器已有 Xfce、Chrome 和 TigerVNC，桌面 `:1` 监听服务器本机的 `5901`。保持这个 SSH 窗口打开：本地 `8317` 用于 API，`15921` 用于远程桌面。登录回调在服务器内部完成，云安全组只需允许已有的 SSH 连接。

```bash
ssh -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 \
  -i ~/.ssh/cex_deploy \
  -L 127.0.0.1:8317:127.0.0.1:8317 \
  -L 127.0.0.1:15921:127.0.0.1:5901 \
  root@server.example.com
```

## 2 在服务器安装 CPA

以下命令面向新安装，使用本例已有的普通用户 `desktop`。若已有 CPA，先用 `systemctl cat cli-proxy-api` 核对运行用户、程序和配置路径，沿用原配置和密钥。这次部署原本就有服务，再次接入无需重装。

```bash
(
  set -eu
  id desktop >/dev/null
  test "$(dpkg --print-architecture)" = amd64
  version=8.1.7
  archive="CLIProxyAPI_${version}_linux_amd64.tar.gz"
  release="https://github.com/router-for-me/CLIProxyAPI/releases/download/v${version}"
  work=$(mktemp -d)
  cd "$work"
  curl -fSLO "$release/$archive"
  curl -fSLO "$release/checksums.txt"
  awk -v f="$archive" '$2 == f || $2 == "*" f' checksums.txt > selected.sha256
  sha256sum --check selected.sha256
  tar -xzf "$archive"
  install -d /opt/cliproxyapi
  install -m 0755 cli-proxy-api /opt/cliproxyapi/cli-proxy-api
)
```

## 3 创建配置并生成客户端密钥

继续在服务器上运行。这段命令创建 v8 配置，已有文件时停止。记下最后显示的随机密钥，供第 6 步使用。密钥用于 Mac 访问 CPA；Claude 授权凭据由下一步单独生成。[8.1.7 配置示例](https://github.com/router-for-me/CLIProxyAPI/blob/v8.1.7/config.example.yaml)

```bash
runuser -u desktop -- bash <<'SETUP'
set -euC
umask 077
cfg=/home/desktop/.config/cliproxyapi/config.yaml
mkdir -p "$(dirname "$cfg")" /home/desktop/.cli-proxy-api
key=$(openssl rand -hex 32)
cat > "$cfg" <<YAML
config-version: 8
server:
  host: "127.0.0.1"
  port: 8317
access:
  api-keys:
    - "$key"
oauth:
  auth-dir: "/home/desktop/.cli-proxy-api"
YAML
printf 'Mac 客户端 API Key：%s\n' "$key"
SETUP
```

## 🔐 4 在 TigerVNC 里的服务器桌面登录 Claude

在 Mac 打开 TigerVNC Viewer，连接 `127.0.0.1::15921`（两个冒号），输入服务器的桌面密码；已有可用的 TigerVNC 会话可以直接复用。在远程 Xfce 桌面打开“终端”，以运行 CPA 服务的 `desktop` 用户执行下面的命令。已有安装请以 `systemctl cat cli-proxy-api` 中的 `ExecStart` 和配置路径为准。

```bash
# 在服务器的 Xfce 桌面终端执行；whoami 应显示 desktop
whoami
# 新安装使用第 2、3 步的路径
cpa=/opt/cliproxyapi/cli-proxy-api
cfg="$HOME/.config/cliproxyapi/config.yaml"
# 本次已有服务使用下载目录中的程序与配置
if [ ! -x "$cpa" ] && [ -x "$HOME/下载/CLIProxyAPI/cli-proxy-api" ]; then
  cpa="$HOME/下载/CLIProxyAPI/cli-proxy-api"
  cfg="$HOME/下载/CLIProxyAPI/config.yaml"
fi
"$cpa" -config "$cfg" --claude-login
```

在服务器桌面弹出的浏览器中完成授权。若 Chrome 没有自动打开，把终端显示的登录链接复制到同一个远程桌面的 Chrome。如果 CPA 提示粘贴 callback URL，把服务器浏览器跳转后的完整地址粘回发起登录的终端。看到 `Authentication saved to` 和 `Claude authentication successful` 后，确认凭据保存在 `desktop` 用户的凭据目录。此时可以关闭 TigerVNC 窗口；通过隧道调用 API 时继续保留 Mac 终端 A。

## 5 让服务随 Debian 启动

在服务器的 root shell 执行。服务和上一步登录使用同一个 Linux 用户和凭据目录。关闭 SSH 后，CPA 仍由 systemd 运行；重新使用隧道时，再打开终端 A 即可。以下命令用于首次创建服务。

```bash
(
  set -euC
  cat > /etc/systemd/system/cli-proxy-api.service <<'UNIT'
[Unit]
Description=CLIProxyAPI
After=network-online.target
Wants=network-online.target

[Service]
User=desktop
Environment=HOME=/home/desktop
StateDirectory=cli-proxy-api
WorkingDirectory=/var/lib/cli-proxy-api
ExecStart=/opt/cliproxyapi/cli-proxy-api -config /home/desktop/.config/cliproxyapi/config.yaml
UMask=0077
NoNewPrivileges=yes
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
UNIT
  systemctl daemon-reload
  systemctl enable --now cli-proxy-api
)
systemctl is-active cli-proxy-api
ss -lnt '( sport = :8317 )'
```

## 💻 6 在 Mac 终端 B 验证模型并开始工作

以下命令使用 macOS 的 zsh。先运行 `claude --version`。若尚未安装，可用 `curl -fsSL https://claude.ai/install.sh | bash` 安装后重新打开终端。Claude Code 使用 Anthropic Messages 格式，Base URL 填到端口；查询模型列表才使用 `/v1/models`。[客户端配置](https://help.router-for.me/agent-client/claude-code) · [Claude Code 安装](https://code.claude.com/docs/en/setup)

```zsh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8317
read -rs 'ANTHROPIC_AUTH_TOKEN?粘贴 CPA 客户端密钥并回车：'
echo
export ANTHROPIC_AUTH_TOKEN

curl -fsS -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  "$ANTHROPIC_BASE_URL/v1/models" |
  python3 -c 'import json,sys; print("\n".join(m["id"] for m in json.load(sys.stdin)["data"]))'
```

从列表选一个完整的模型 ID。下面使用本次实际返回过 `OK` 的 Sonnet 型号；若列表不同，改为自己能看到的型号。在空目录跑一次最小消息，可以验证上游授权，而不会把项目内容带入测试。

```zsh
MODEL=claude-sonnet-4-6
(cd "$(mktemp -d)" && claude --bare -p --model "$MODEL" --tools '' --no-session-persistence '只回复 OK')
# 收到 OK 后，在项目目录打开交互会话
cd /你的/项目目录
claude --model "$MODEL"
```

会话里用 `/model` 切换模型。上面的 `export` 只对终端 B 及其子进程生效；以后新开终端，重新设置地址和密钥即可。[模型参数](https://code.claude.com/docs/en/model-config)

## 需要公网直连时

本次还测试过 IP 直连，代价是每当 Mac 的公网出口变化，防火墙允许的来源也要更新。长期直连可在服务器用 HTTPS 反向代理转发至 `127.0.0.1:8317`，再把 Mac 的 `ANTHROPIC_BASE_URL` 改为 `https://你的域名`。若沿用 `http://服务器IP:8317`，客户端密钥和请求内容会以明文传输。

仅在已选择端口直连时，将配置中的 `server.host` 设为 `0.0.0.0`，重启 CPA，并在云安全组和 UFW 中只放行需要的来源。以下命令从 Mac 执行，适用于 SSH 和 API 走同一公网出口的情况。

```bash
ssh -i ~/.ssh/cex_deploy root@server.example.com \
  'ufw allow from "${SSH_CONNECTION%% *}" to any port 8317 proto tcp'
# 不带密钥测试公网链路；CPA 返回 401 表示请求已到达鉴权入口
curl --noproxy '*' --connect-timeout 5 -i http://server.example.com:8317/v1/models
```

## 🔎 出现 retrying 时先定位哪一段失败

这次遇到过三次外观相似的故障。一次前台进程退出，服务器端口无人监听；一次是 OAuth 刷新返回 `invalid_grant`；还有一次服务与授权都正常，防火墙拦住了 Mac 的新出口 IP。先在服务器执行以下只读检查。

```bash
systemctl show cli-proxy-api -p ActiveState -p User -p NRestarts
ss -lnt '( sport = :8317 )'
journalctl -u cli-proxy-api --since '15 minutes ago' --no-pager
journalctl -k --since '15 minutes ago' --no-pager | grep 'UFW BLOCK' | grep 'DPT=8317'
```

| 观察结果 | 下一步 |
|---|---|
| `8317` 无监听 | 看服务日志中的退出原因；修正后用 `systemctl restart cli-proxy-api`，再查端口。 |
| 不带密钥返回 `401`，带密钥也返回 `401` | 核对当前 Mac 终端里的 `ANTHROPIC_AUTH_TOKEN` 和服务器配置中的客户端密钥。 |
| 模型列表返回 `200`，实际消息返回 `503 auth_unavailable` | 核对服务用户、凭据目录和模型；若日志明确报 `invalid_grant`，用同一用户重新执行第 4 步。 |
| 服务器端消息成功，Mac 公网请求超时 | 对照 UFW 拦截日志、云安全组与当前出口 IP；使用 SSH 隧道时，先确认终端 A 仍在运行。 |
| `429` 或某个模型单独报错 | 看上游限额、重试时间或模型访问权限，再决定是否换模型。 |

最后回到 Mac，重复第 6 步的一条短消息。端口可达、客户端密钥有效和模型实际响应，是三个能分别验证的结果。


<!-- OKSUB-ECOSYSTEM:START -->
---

## 📚 OKSub AI 订阅与实战开源教程矩阵（全系列互链）

覆盖 **Gemini / Antigravity（反重力）**、**ChatGPT（Plus / Pro / Codex）** 与 **Claude / Claude Code（免 KYC & 防封）** 全套实战教程，支持 **支付宝 / 微信支付（0% 手续费，可开企业电子普通发票）**：

| 生态 | 专题教程 | 开源仓库 | 核心亮点 |
| :--- | :--- | :--- | :--- |
| ChatGPT | 🚀 **GPT-6.3 Astra 深度评测（2026 实测）** | [gpt-6-3-astra-review](https://github.com/sunreview/gpt-6-3-astra-review) | 对比 6.2、Claude 与 Gemini 4：原生音视频、3 倍额度、真实翻车点与选购建议 |
| Gemini | 🪐 **Gemini 充值 & Antigravity（反重力）指南** | [google-antigravity-guide](https://github.com/sunreview/google-antigravity-guide) | 美区谷歌账号（¥12 自动发货）+ 手机自拍一次过反重力验证 + Google AI Pro / Ultra 免密码开通 |
| ChatGPT | 💬 **ChatGPT Plus / Pro 充值总指南** | [ChatGPT-Plus-Recharge-Guide](https://github.com/sunreview/ChatGPT-Plus-Recharge-Guide) | ChatGPT Plus（¥139）/ Pro 100（卡付 ¥689 · iOS 可覆盖 ¥710）/ Pro 200 国内免密码开通 |
| ChatGPT | 📖 **ChatGPT Plus 实拍图文教程** | [oksub-chatgpt-plus-recharge-guide](https://github.com/sunreview/oksub-chatgpt-plus-recharge-guide) | 支付宝 / 微信 0% 手续费，session 免密码自助充值全步骤 + 安全性解答 |
| ChatGPT | 🆕 **ChatGPT 官网免费注册教程** | [chatgpt-register-guide](https://github.com/sunreview/chatgpt-register-guide) | 免海外手机号，QQ / Gmail 邮箱 2 分钟注册 + 年龄验证与两步验证设置 |
| ChatGPT | 🧠 **GPT-6 Astra 使用与操作指南** | [gpt-6-astra-guide](https://github.com/sunreview/gpt-6-astra-guide) | 工作模式入口、推理强度滑块调节与 Codex CLI 基础配置 |
| ChatGPT | 🎨 **ChatGPT 生图教程与提示词大全** | [chatgpt-image-guide](https://github.com/sunreview/chatgpt-image-guide) | GPT Image 实测效果、透明背景贴纸与高颜值提示词模板 |
| ChatGPT | 📚 **ChatGPT 中文教程合集索引** | [oksub-chatgpt-guides](https://github.com/sunreview/oksub-chatgpt-guides) | 一站直达 ChatGPT 注册、Plus/Pro 充值、GPT-6 Astra 与生图全套教程 |
| Claude | 🤖 **Claude Pro / Max / Claude Code 成品号** | [Claude-Pro-Subscription-Guide](https://github.com/sunreview/Claude-Pro-Subscription-Guide) | 美区免 KYC 实名独享成品号（实体卡渠道），支持微信/支付宝与 Claude Code |
| Claude | 🚀 **Claude Code 美国独立 VPS 防封实战** | [anti-ban-claude-code-vps-guide](https://github.com/sunreview/anti-ban-claude-code-vps-guide) | 固定原生 IP + Mac Remote-SSH 零延迟开发 + 文件实时同步终极方案 |
| Claude | 🛡️ **Claude 防封号经验与避坑总纲** | [anti-claude](https://github.com/sunreview/anti-claude) | Claude 风控触发机制、纯净网络习惯与账号保活经验总结 |
| Claude | 🔌 **固定出口 + Mac CLIProxyAPI 接入** | `claude-pro-cliproxyapi-mac` 📍 当前仓库 | 服务器固定出口授权 Claude Pro，Mac 本地终端无缝调用 Claude Code |
| Claude | 🌐 **自建纯净代理防封全流程** | [claude-anti-ban-reality-hy2-vpn](https://github.com/sunreview/claude-anti-ban-reality-hy2-vpn) | VLESS-Reality + Hysteria2 一键部署 + Clash Verge + DNS 防泄露指南 |
| Claude | 📱 **iPhone 美区 App Store 订阅指南** | [GetClaudeProByAppleIO](https://github.com/sunreview/GetClaudeProByAppleIO) | 适合 iOS 用户的美区 Apple ID + 礼品卡内购订阅 ChatGPT / Claude 实操 |

👉 **一站直达入口**：[ChatGPT 代充（¥139起）](https://oksub.net/) · [Gemini Pro / Ultra & 美区谷歌号（¥12起）](https://oksub.net/gemini) · [Claude Pro / Max 免 KYC 成品号](https://oksub.net/claude) · 客服微信 `gracereview716` / Telegram [@aispace_kefu](https://t.me/aispace_kefu)
<!-- OKSUB-ECOSYSTEM:END -->
