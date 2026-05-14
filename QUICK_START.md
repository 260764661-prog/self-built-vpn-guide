# ⚡ 30 分钟快速上手指南

> 如果你只想最快搭好，看这份就够了。详细解释看 [docs/](./docs/)。

## 🎯 总览

```
你需要做的 5 件事：
1. 买 VPS（10 分钟）
2. 连接 VPS（5 分钟）
3. 装面板（10 分钟）
4. 配置节点（5 分钟）
5. 客户端连接（10 分钟）
```

## 📋 准备清单

- [ ] 一个 Gmail 邮箱
- [ ] PayPal 账号 或 国际信用卡
- [ ] Windows 电脑
- [ ] 一个手机（备用下载工具）
- [ ] 当前能翻墙（即使是 ¥25 机场也行）

## 🚀 步骤

### Step 1: 购买 VPS

1. 访问 [RackNerd 官网](https://www.racknerd.com/)
2. 选择套餐：**1GB KVM Special $21.99/年**
3. 关键选择：
   - 地区：**San Jose, CA**
   - 系统：**Debian 12 64 Bit**
4. PayPal 付款
5. **保存邮件里的 4 个信息**：VPS IP、SSH 端口、用户名、密码

### Step 2: 连接 VPS

1. 下载 [FinalShell](https://www.hostbuf.com/)
2. 安装 → 新建 SSH 连接
3. 填入邮件信息 → 连接
4. 看到 `root@xxx:~#` = 成功

### Step 3: 安装 3X-UI 面板

在终端执行：

```bash
# 更新系统
apt update && apt upgrade -y -o Dpkg::Options::="--force-confold"

# 安装 3X-UI
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

安装时的选择：
- 自定义端口？→ `n`
- 自定义用户名密码？→ `n`
- SSL 证书 → `4`（Skip SSL）
- 绑定 127.0.0.1？→ `y`

**⚠️ 立即保存安装完成后显示的 4 个信息**：
- 面板端口（5 位数）
- 面板用户名
- 面板密码
- WebBasePath

### Step 4: 通过 SSH 隧道访问面板

打开 Windows CMD（Win+R → cmd），执行：

```bash
ssh -L 2333:127.0.0.1:你的面板端口 -o ServerAliveInterval=30 -o ServerAliveCountMax=120 root@你的VPS_IP
```

**⚠️ 这个 CMD 窗口不能关！**

浏览器访问：`http://127.0.0.1:2333/你的WebBasePath`

### Step 5: 配置 VLESS+Reality 节点

3X-UI 面板 → 入站列表 → 添加入站：

| 字段 | 值 |
|------|-----|
| 协议 | **vless** |
| 端口 | 443 |
| Flow | **xtls-rprx-vision** ⭐ 必填 |
| Security | **reality** |
| uTLS | **firefox** ⭐ |
| Target | www.apple.com:443 |
| SNI | www.apple.com |
| 公钥/私钥 | 点 "Get New Cert" |

创建后，导出节点链接（vless://...）

### Step 6: 客户端 v2rayN

1. 下载 [v2rayN](https://github.com/2dust/v2rayN/releases/latest)（用 `v2rayN-windows-64-desktop.zip`）
2. **同时下载** [Xray 内核](https://github.com/XTLS/Xray-core/releases/latest)（`Xray-windows-64.zip`）
3. 解压 v2rayN 到桌面（**不要在压缩包里直接运行！**）
4. 把 `xray.exe` 放到 `v2rayN/bin/xray/` 文件夹
5. 右键 `v2rayN.exe` → 以管理员身份运行

### Step 7: 导入节点

1. v2rayN 中按 `Ctrl+V` 粘贴 vless 链接
2. **⚠️ 重要：双击节点编辑，确认地址是你的 VPS IP（不是 127.0.0.1）**
3. 右键 → 测试服务器真连接延迟
4. 看到延迟数字（如 176ms）= 成功！

### Step 8: 翻墙！

1. v2rayN 底部：开启"自动配置系统代理"
2. 浏览器访问 https://www.google.com
3. 能打开 = 🎉 完成！

## 🆘 出问题了？

| 现象 | 查看 |
|------|------|
| 测速 -1ms | [FAQ Q1](./docs/06-FAQ常见问题.md#q1) |
| 浏览器报 ERR_PROXY | [FAQ Q2](./docs/06-FAQ常见问题.md#q2) |
| Google 打不开 | [FAQ Q3](./docs/06-FAQ常见问题.md#q3) |
| 找不到 Xray Core | [坑点 1-2](./docs/04-坑点与避坑.md) |
| 节点地址是 127.0.0.1 | [坑点 3](./docs/04-坑点与避坑.md) |

## 💪 完成！

恭喜你！接下来：
1. 把所有密码、密钥保存到密码管理器
2. 看 [日常使用与维护](./docs/05-日常维护.md)
3. 看 [安全建议](./docs/05-日常维护.md#安全)
