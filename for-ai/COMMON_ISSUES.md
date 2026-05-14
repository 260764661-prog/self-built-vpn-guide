# 🔍 常见错误速查（AI 友好格式）

> 这份文档是给 AI 看的"错误代码对照表"。机器可解析，快速定位。

## 格式说明

每个错误记录包含：
- **error_signature**: 错误特征（可 grep）
- **stage**: 出现阶段
- **root_cause**: 根本原因
- **solution**: 解决方案
- **prevention**: 如何预防

---

## 错误 #001: SSH Connection refused

```yaml
error_signature: "Connection refused"
stage: SSH 连接 VPS
root_cause: VPS 未启动 / 防火墙拦截 22 端口
solution: |
  1. 等待 5-10 分钟（VPS 可能在初始化）
  2. 登录 RackNerd 后台查看 VPS 状态
  3. 如果显示 running，从后台 VNC 控制台尝试登录
prevention: 购买后等待 15 分钟再尝试 SSH
```

## 错误 #002: SSH Connection timed out

```yaml
error_signature: "Connection timed out"
stage: SSH 连接 VPS
root_cause: 网络问题 / IP 错误
solution: |
  1. 确认 IP 没输错（看邮件原文）
  2. ping VPS_IP（不开代理）
  3. 如果 ping 不通，换网络试试
prevention: 复制粘贴 IP，不要手动输入
```

## 错误 #003: SSH Permission denied

```yaml
error_signature: "Permission denied (publickey,password)"
stage: SSH 连接 VPS
root_cause: 密码错误
solution: |
  1. 重新复制邮件里的密码
  2. 注意 0 (零) 和 O (字母)、1 (一) 和 l (字母 L) 的区别
  3. 如还不行，RackNerd 后台重置密码
prevention: 用复制粘贴，禁止手动输入密码
```

## 错误 #004: Host key verification failed

```yaml
error_signature: "Host key verification failed"
stage: SSH 连接 VPS
root_cause: 之前连过此 IP，密钥变了（如重装系统）
solution: |
  Windows CMD 执行：
  ssh-keygen -R [VPS_IP]
  
  然后重新连接
prevention: VPS 重装后第一次连接会自动处理
```

## 错误 #005: apt could not get lock

```yaml
error_signature: "Could not get lock /var/lib/dpkg/lock"
stage: 系统更新
root_cause: 另一个 apt 进程占用
solution: |
  # 查找占用进程
  ps aux | grep apt
  
  # 杀掉进程（替换 PID）
  kill -9 [PID]
  
  # 清锁文件
  rm -f /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock /var/lib/apt/lists/lock
  
  # 修复
  dpkg --configure -a
  
  # 重试
  apt update && apt upgrade -y -o Dpkg::Options::="--force-confold"
prevention: 等待 unattended-upgrades 自动完成（约 5-10 分钟）
```

## 错误 #006: Configuration file conflicts

```yaml
error_signature: "Configuration file '/etc/ssh/sshd_config'"
stage: apt upgrade
root_cause: 系统配置文件被修改过，升级冲突
solution: |
  选择 "keep the local version"（输入 2 或 N）
  
  推荐升级命令：
  apt upgrade -y -o Dpkg::Options::="--force-confold"
prevention: 升级时始终使用 --force-confold 参数
```

## 错误 #007: v2rayN core file not found

```yaml
error_signature: "下未找到 Core 文件 xray，请下载后放入文件夹"
stage: v2rayN 启动
root_cause: |
  v2rayN-windows-64-desktop.zip 是精简版
  不包含 Xray 内核
solution: |
  1. 下载 Xray-windows-64.zip（约 19MB）
     https://github.com/XTLS/Xray-core/releases/latest
     
  2. 解压后把 xray.exe 放到：
     [v2rayN 路径]/bin/xray/xray.exe
     
  3. 如果是 desktop 版本必须放在 bin/xray/
prevention: |
  下载时选完整版（不带 -desktop 后缀）
  或者一开始就单独下载 Xray
```

## 错误 #008: v2rayN running from temp folder

```yaml
error_signature: 'kzip_sogou$EXF / Temp'
stage: v2rayN 运行
root_cause: |
  用户用搜狗压缩"直接打开"了 zip 文件
  v2rayN 在临时目录运行，Windows 会清理
solution: |
  1. 退出当前 v2rayN
  2. 找到原始 zip 文件
  3. 右键 → "解压全部"（Windows 自带）
  4. 选择桌面或其他固定位置
  5. 从新位置启动 v2rayN.exe
prevention: 永远用 Windows 自带"解压全部"，不要双击 zip
```

## 错误 #009: Node address is 127.0.0.1

```yaml
error_signature: "节点测速 -1ms, 节点地址显示 127.0.0.1"
stage: v2rayN 节点连接
root_cause: |
  3X-UI 面板绑定 127.0.0.1（推荐安全配置）
  导出的节点链接地址也是 127.0.0.1
  v2rayN 试图连接本地，当然连不上
solution: |
  1. v2rayN 主界面
  2. 双击节点（或右键 → 编辑）
  3. 地址 (address) 字段：把 127.0.0.1 改成真实 VPS IP
  4. 点确定保存
  5. 重新测速
prevention: |
  导入节点后第一件事就是检查地址
  这是最常见的错误！
```

## 错误 #010: ERR_PROXY_CONNECTION_FAILED

```yaml
error_signature: "ERR_PROXY_CONNECTION_FAILED"
stage: 浏览器访问任何网站
root_cause: |
  浏览器走代理（系统代理已开）
  但代理服务（v2rayN 的本地端口）没响应
solution: |
  应急处理（先恢复网络）：
  1. v2rayN 底部 → "清除系统代理"
  2. Win+R → inetcpl.cpl
     → 连接 → LAN 设置 → 取消勾选所有代理
     → 确定
  3. 测试 baidu.com 是否能开
  
  然后排查 v2rayN：
  1. 确认 v2rayN 正常启动（任务栏有图标）
  2. 确认 Xray 内核存在
  3. 重新启用代理
prevention: 不要同时开多个代理客户端的系统代理
```

## 错误 #011: Tun + System Proxy conflict

```yaml
error_signature: "测速成功但浏览器打不开 Google"
stage: 浏览器测试
root_cause: |
  v2rayN 同时开了 TUN 模式和系统代理
  两种模式冲突，流量路由混乱
solution: |
  v2rayN 底部状态栏：
  - "启用 Tun" → 关闭
  - "自动配置系统代理" → 保持开
  
  只用一种代理模式
prevention: 默认只开"自动配置系统代理"
```

## 错误 #012: Mihomo Party 冲突

```yaml
error_signature: "之前用机场的客户端没关，v2rayN 测速失败"
stage: v2rayN 测速
root_cause: |
  机场客户端（Mihomo Party / Clash 等）
  和 v2rayN 同时开系统代理
  导致流量被错误路由
solution: |
  1. 切到 Mihomo Party 等客户端
  2. 关闭它们的"系统代理"开关
  3. 在 v2rayN 重新测速
prevention: 用 v2rayN 时退出其他代理客户端
```

## 错误 #013: GitHub 下载慢/失败

```yaml
error_signature: "下载 v2rayN/Xray 卡住 / 超时"
stage: 下载客户端
root_cause: 中国大陆访问 GitHub 不稳定
solution: |
  方案 A：加速镜像
  https://gh-proxy.com/[原始 GitHub URL]
  
  方案 B：手机下载 + 中转
  1. 手机用 4G 打开 GitHub Release
  2. 下载到手机
  3. 用 AirDrop / QQ / 微信 传到电脑
  
  方案 C：在 VPS 上下载
  ssh 到 VPS：
  cd /root
  wget [GitHub URL]
  
  然后用 FinalShell 文件面板下载到本地
prevention: 维护一个 IDM / 多线程下载器
```

## 错误 #014: 3X-UI Panel inaccessible

```yaml
error_signature: "浏览器打不开 127.0.0.1:2333"
stage: 访问 3X-UI 面板
root_cause: SSH 隧道断开 或 路径错误
solution: |
  检查清单：
  1. CMD 窗口（SSH 隧道）是否还活着？
     - 关掉了 → 重新建立隧道
     - 提示 "Connection reset" → 重连
     
  2. URL 是否完整？
     - 必须是：http://127.0.0.1:2333/[WebBasePath]
     - 缺少 WebBasePath 会 404
     
  3. SSH 命令的端口和浏览器端口一致？
     - ssh -L [本地端口]:127.0.0.1:[面板端口]
     - 浏览器访问 127.0.0.1:[本地端口]
prevention: 用带保活参数的 SSH 命令
```

## 错误 #015: Xray service not running on VPS

```yaml
error_signature: "3X-UI 面板里 Xray 状态显示 stopped"
stage: VPS 上的 Xray 服务
root_cause: Xray 进程意外退出
solution: |
  在 VPS SSH 终端：
  x-ui restart
  
  然后检查状态：
  x-ui status
  
  查看日志找原因：
  journalctl -u x-ui -n 50
prevention: 定期检查（每周）
```

---

## 🤖 AI 使用指南

### 当用户描述问题时：

1. **先 grep 错误特征**：
   - 在 `error_signature` 字段里搜索关键字
   - 匹配到 → 直接给 solution
   - 没匹配到 → 让用户提供更多信息

2. **按阶段定位**：
   - 用户说"装面板时出错" → 看 stage = "面板安装"
   - 用户说"连不上节点" → 看 stage = "v2rayN 节点连接"

3. **优先级排序**：
   - 如果 v2rayN 出问题，**最先排查节点地址 (#009)**
   - 这是 80% 用户卡住的地方

### 不在列表中的错误：

1. 让用户复制原始错误信息（不要描述）
2. 截图给 AI 看
3. 标注：是哪一步操作后出现的
