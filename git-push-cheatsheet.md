# Git 推送速查（这个环境的坑与做法）

> 记录在**当前执行环境**下向 GitHub 推送的实用要点。这个环境有几个反复踩的坑：外网出口时通时断、代理端口会变、token 认证不能写进配置。**每次推之前先看这份。**

---

## 一、这套操作的三次大坑（踩过的教训）

1. **外网出口会断**：本环境对 `github.com`、甚至 `baidu.com` 都经常返回 `000`（连不上）。通常是 VPN 没开 / 通道失效。**推不动时先怀疑网络，不是代码问题。**
2. **代理端口会变**：这台机器的本地代理端口 `17891` 和 `7890` 会随 VPN 状态切来切去。配置文件里写死一个端口，下次可能就失效。
3. **token 认证不能写进全局**：本机 `.gitconfig` 在外盘不可写（会报 `Permission denied`），`git config --global credential.helper` 配不了。系统默认的 `git-askpass.exe` 又会因 Windows 权限抛 `CreateFileMapping ... error 5`。**正确做法是单次命令注入 token，不落盘。**

---

## 二、标准推送流程（按顺序）

### 1. 提交（本地总是先提交，失败也不丢数据）
```powershell
git add -A
git commit -m "feat: 说明"
```

### 2. 找当前可用的代理端口
```powershell
$ports = 17891,7890,10809,7891,7897
foreach ($p in $ports) {
  $ok = Test-NetConnection -ComputerName 127.0.0.1 -Port $p -InformationLevel Quiet -WarningAction SilentlyContinue
  Write-Host "port $p : $ok"
}
# 也可看系统代理指向：
[System.Net.WebRequest]::GetSystemWebProxy().GetProxy('https://github.com') | Select-Object AbsoluteUri
```
取 `True` 的那个端口（**优先系统代理指向的端口**，通常是 `17891` 或 `7890`）。

### 3. 配置 git 代理到该端口
```powershell
git config http.proxy http://127.0.0.1:<端口>
git config https.proxy http://127.0.0.1:<端口>
```

### 4. 用 token 单次认证推送（关键）
不要用 `git push` 直接推（会触发失败的 askpass）。用一次性请求头注入认证：
```powershell
$user = "VisableLeo"
$token = "<你的 GitHub Personal Access Token>"
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${user}:${token}"))
git -c http.extraheader="AUTHORIZATION: basic $b64" push origin master 2>&1
```
> **安全**：token 只在本次命令内存里用，**不写入任何配置文件、不进 URL**。推送成功后即失效。若失败也无需清配置（没落盘）。

### 5. 验证
```powershell
git status -sb          # 显示 ## master...origin/master 且不带 [ahead] 即同步
git remote get-url origin   # 应为干净 URL，无 token
```

---

## 三、失败排查表

| 症状 | 原因 | 处理 |
|---|---|---|
| `Connection was reset` / `Recv failure` / 连百度都 `000` | 外网出口断（VPN没开/通道失效） | **开 VPN**，再探测端口重推 |
| `CreateFileMapping ... error 5` + `askpass` 报错 | Windows 权限阻断了 askpass | **改用第 4 步的单次 token 注入**，不要用交互认证 |
| `Authentication failed for 'https://github...'` | 认证没通过 | 确认 token 有效 + 第 4 步的 basic 头正确；token 掉了就重新要一个 |
| `remote: Repository not found` | 仓库名/可见性 | 确认仓库设为可访问（私有仓库+正确token） |
| Token 被我用在 URL 里后忘清 | 有泄漏风险 | 立刻 `git remote set-url origin https://github.com/VisableLeo/zhihu-creator.git` 清掉，并去 GitHub revoke 该 token |

---

## 四、Token 管理提醒

- 每次给 token 都用 **Personal Access Token（勾 `repo` 权限）**、或 **fine-grained token（限制到该仓库）**；
- 单次使用后建议到 GitHub 后台 **revoke** 或轮换，别长期留一个到处用的 token；
- 本环境每次认证都应是**一次性注入**，不要尝试写进持久配置（写不进去，且不安全）。

---

## 五、给「以后的我」一句话
> 推不动 → 先查网络出口（开 VPN）→ 再查代理端口（探测）→ 最后才怀疑认证（单次注入 token）。本地提交始终是安全的，GitHub 上是否有最新的那笔，认准 `git status -sb` 是不是没有 `[ahead]`。
