# 🌳 AI 故障排查决策树

> 当用户遇到问题时，AI 按这个决策树排查，能快速定位。

## 🎯 主决策树：什么阶段出问题？

```
用户报告问题
    ↓
问：你在哪一步？
    ├─ 还没买 VPS → 跳到【阶段 A：购买】
    ├─ VPS 买了，连不上 → 跳到【阶段 B：SSH】
    ├─ SSH 连上了，装面板出错 → 跳到【阶段 C：面板安装】
    ├─ 面板装了，浏览器访问不了 → 跳到【阶段 D：面板访问】
    ├─ 面板能登录，配置节点出错 → 跳到【阶段 E：节点配置】
    ├─ 节点配了，v2rayN 出错 → 跳到【阶段 F：客户端】
    └─ 都做完了，翻不了墙 → 跳到【阶段 G：最终测试】
```

## 【阶段 A：购买 VPS】

```yaml
问题: PayPal 拒绝付款
原因:
  - 用机场 IP 付款（被风控）
  - PayPal 账号本身有问题
解决:
  - 关闭机场，用国内真实 IP 重试
  - 如还不行，换信用卡支付
```

```yaml
问题: 收不到 VPS 邮件
原因:
  - 邮箱过滤
  - 付款未完成
解决:
  - 检查垃圾邮件
  - 登录 RackNerd 后台查看订单状态
  - 等待 5-15 分钟
```

## 【阶段 B：SSH 连接】

```
问：FinalShell 报什么错？

├─ "Connection refused"
│   原因：VPS 还没启动 或 防火墙拦截
│   解决：等 5-10 分钟，登录 RackNerd 后台看 VPS 状态
│
├─ "Connection timed out"
│   原因：网络问题 或 IP 错误
│   解决：
│     1. 确认 IP 没输错（看邮件原文）
│     2. ping 这个 IP 试试
│     3. 换网络（关机场试国内 IP）
│
├─ "Permission denied"
│   原因：密码错误
│   解决：仔细复制邮件密码（不要手动输入，避免 0/O 混淆）
│
├─ "Host key verification failed"
│   原因：之前连过这个 IP，密钥变了
│   解决：在 CMD 执行 ssh-keygen -R [VPS_IP]
│
└─ 其他错误 → 让用户截图原文
```

## 【阶段 C：面板安装】

```
问：apt update / upgrade 报什么错？

├─ "Could not get lock"
│   原因：另一个 apt 进程在运行
│   解决：
│     ps aux | grep apt    # 找到 PID
│     kill -9 [PID]
│     rm -f /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock
│     dpkg --configure -a
│
├─ "configuration file ... conflicts"
│   原因：sshd_config 等被修改过
│   解决：选 "keep the local version"（数字 2）
│   后续命令加：-o Dpkg::Options::="--force-confold"
│
├─ 卡在 96% 不动
│   说明：可能在升级 SSH，连接会断
│   解决：等 5 分钟，重新 SSH 连接，再次执行 apt
│
└─ 其他 → 让用户截图原文
```

```
问：3X-UI 安装到一半失败？

├─ 下载脚本失败
│   原因：访问 GitHub 慢
│   解决：换镜像
│     bash <(curl -Ls https://gh-proxy.com/https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
│
├─ 安装完看不到信息
│   原因：滚动过快
│   解决：执行 x-ui setting -show 重新查看
│
└─ x-ui 命令不存在
    原因：安装失败
    解决：重新跑安装脚本
```

## 【阶段 D：面板访问】

```
问：浏览器打不开 127.0.0.1:2333？

├─ CMD 窗口是开着的吗？
│   ├─ 否 → 重开 SSH 隧道（关键！）
│   └─ 是 → 继续
│
├─ URL 路径对吗？
│   ├─ 否 → 必须是 127.0.0.1:2333/[WebBasePath]
│   └─ 是 → 继续
│
├─ SSH 隧道端口和 ssh 命令里的一致吗？
│   - ssh -L 2333:... 这里的 2333
│   - 浏览器 127.0.0.1:2333 这里也是 2333
│   - 必须一致！
│
└─ 还不行 → 重启 v2rayN/机场，关掉系统代理再访问
```

## 【阶段 E：节点配置】

```
问：3X-UI 里创建节点失败？

├─ "Get New Cert" 按钮无反应
│   解决：等 5-10 秒再点，或刷新页面
│
├─ 端口 443 被占用
│   原因：之前装过其他面板
│   解决：换 8443 或 2053（不影响）
│
└─ 配置项太多看不懂？
    最简配置（照抄即可）：
      Protocol: vless
      Port: 443
      Flow: xtls-rprx-vision
      Security: reality
      uTLS: firefox
      Target: www.apple.com:443
      SNI: www.apple.com
      Get New Cert: 点
      SpiderX: /
```

## 【阶段 F：v2rayN 客户端】

这是**最容易出问题的阶段**，要仔细排查。

```
问：v2rayN 测速显示 -1 ms？

排查顺序（按这个顺序问用户）：

1. v2rayN 是从哪里启动的？
   ├─ 路径里有 "kzip_sogou" / "Temp" → 【坑 1】临时文件夹
   │   解决：用 Windows "解压全部" 到桌面固定位置
   │
   └─ 在桌面固定文件夹 → 继续

2. v2rayN 日志里有 "未找到 Core 文件 xray" 吗？
   ├─ 有 → 【坑 2】Xray 内核缺失
   │   解决：下载 Xray-windows-64.zip，放到 v2rayN/bin/xray/
   │
   └─ 没有 → 继续

3. 节点地址是什么？
   ├─ 127.0.0.1 → 【坑 3】地址错误（最常见！）
   │   解决：双击节点编辑，地址改为真实 VPS IP
   │
   └─ 真实 VPS IP → 继续

4. 是否有其他代理客户端在运行？
   ├─ 有（Clash、Mihomo 等） → 关掉它们的系统代理
   └─ 没有 → 继续

5. 是不是以管理员身份运行的？
   ├─ 否 → 退出，右键 "以管理员身份运行"
   └─ 是 → 继续

6. 路由模式是什么？
   - 推荐：V4-绕过大陆
   - 或：V0-Global（最简单）
   
7. 重启 v2rayN 再测
```

```
问：v2rayN 启动报错？

├─ "无法启动核心 xray" 
│   → 检查 bin/xray/xray.exe 是否存在
│
├─ "端口被占用"
│   → 别的代理软件占了端口，关掉它们
│
└─ 其他 → 让用户截图日志
```

## 【阶段 G：最终测试】

```
问：v2rayN 测速成功了，但浏览器打不开 Google？

排查顺序：

1. 先测试国内网站（baidu.com）
   ├─ 能打开 → 网络正常，继续步骤 2
   └─ 也打不开 → 系统代理设置有问题
       解决：
         a) v2rayN 底部 → "清除系统代理"
         b) Win+R → inetcpl.cpl → 连接 → LAN 设置 → 取消代理
         c) 再开 v2rayN 的"自动配置系统代理"

2. 是否同时开了 TUN 和系统代理？
   ├─ 是 → 【坑 7】关闭其中一个（推荐只开"自动配置系统代理"）
   └─ 否 → 继续

3. 清浏览器 DNS 缓存
   - Chrome：chrome://net-internals/#dns → Clear host cache
   - CMD：ipconfig /flushdns

4. 关闭所有 Chrome 标签 → 重开 → 无痕模式访问

5. 检查 v2rayN 日志是否有 Google 流量
   - 看到 "accepted ... [tun -> proxy]" = 流量在转发，浏览器问题
   - 没有任何流量 = v2rayN 没生效，检查代理设置
```

## 🚨 应急处置

如果用户网络完全断了（最坏情况）：

```
1. v2rayN 底部：
   - "启用 Tun" → 关闭
   - "自动配置系统代理" → 改为"清除系统代理"

2. Win+R → inetcpl.cpl
   - 连接 → LAN 设置
   - 取消勾选所有代理选项
   - 确定

3. 测试：浏览器访问 baidu.com
   - 能打开 = 网络恢复了
   - 还不行 = 重启电脑

4. 网络恢复后再慢慢排查 v2rayN
```

## 💡 沟通技巧

每次排查时：

1. **先共情**："这个我之前也遇到过"
2. **不评判**：不说"你怎么连这都不会"
3. **拆步骤**：一次只让做一个动作
4. **要反馈**：每步都要"截图给我看"
5. **赞进度**：每个小成功都肯定
6. **保耐心**：用户可能搞了几个小时
