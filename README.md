# CF-Relay - Cloudflare IP 智能中转加速系统

高性能 Cloudflare IP 转发系统，通过优质线路（CN2 GIA/9929）中转服务器加速 Cloudflare 在中国大陆的访问。采用主控端(Master)和被控端(Worker)分离架构，支持多节点智能调度。

## 功能特性

- **高性能转发**: HTTP/HTTPS 双端口支持，连接池复用，HTTP/2 多路复用
- **域名白名单**: 精确控制转发域名，防止流量盗用
- **真实 IP 透传**: X-Forwarded-For / X-Real-IP 头注入
- **智能调度**: 基于 CPU/内存/带宽的权重自动调度，华为云 DNS 加权轮询
- **SSL 证书**: Let's Encrypt 自动申请和续期
- **可视化管理**: Web 控制台，实时监控圆环图，超载告警
- **一键部署**: SSH 命令一键安装，支持 Debian/Ubuntu
- **BBR 优化**: 被控端自动开启 BBR 拥塞控制和网络优化
- **热配置**: 所有修改立即生效，无需重启

## 架构

```
用户 → 中转节点(Worker) → Cloudflare IP → 源站
              ↑
         主控端(Master) - 统一管理/调度
```

## 快速开始

### 1. 安装主控端 (Master)

在管理服务器上执行：

```bash
bash <(curl -sL https://raw.githubusercontent.com/cf-relay/cf-relay/main/scripts/install-master.sh)
```

安装完成后访问: `http://服务器IP:8080/`，默认账号 `admin`，密码 `admin123`

> ⚠️ 请立即登录后修改默认密码！

### 2. 生成安装令牌

登录主控面板 → 节点管理 → 生成 Token → 复制安装命令

### 3. 安装被控端 (Worker)

在中转服务器上执行：

```bash
bash <(curl -sL https://raw.githubusercontent.com/cf-relay/cf-relay/main/scripts/install-worker.sh) \
  --master http://主控IP:8080 --token YOUR_TOKEN
```

Worker 自动完成：检测硬件 → 带宽测速 → 启用 BBR → 注册主控 → 开放端口

### 4. 配置系统

设置域名白名单（可选）→ 添加 CF 优选 IP → 配置华为云 DNS（可选）

## 智能调度

权重算法: `带宽可用率×0.4 + CPU可用率×0.3 + 内存可用率×0.3`

通过华为云 DNS 加权轮询实现：配置一个 CNAME 调度域名 → 系统自动创建加权 A 记录 → 实时更新权重 → 其他域名 CNAME 到调度域名

## 服务管理

```bash
# Master
systemctl {start|stop|status|restart} cf-relay-master
journalctl -u cf-relay-master -f

# Worker
systemctl {start|stop|status|restart} cf-relay-worker
journalctl -u cf-relay-worker -f
```

## 卸载

```bash
bash /opt/cf-relay/src/scripts/uninstall.sh [master|worker|all]
```

## 系统要求

Debian 11/12 或 Ubuntu 20.04+，1核512MB+

## 许可证

MIT License
