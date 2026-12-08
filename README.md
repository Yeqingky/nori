# nori.sh

一条命令重装为最小 Debian 13 (trixie).

- 快且小: 从执行命令到新 Debian 可 SSH 约 47 秒, 磁盘占用 257 MB (1 vCPU, 1 GB VPS); 新系统 5 秒内启动
- 可在运行中的 Debian 或 Alpine 上执行, 无需控制台: 内存中的救援系统完成安装, 新系统通过 kexec 启动
- 默认静态 IPv4/IPv6, 也可 DHCP, 由 systemd-networkd 管理
- 自动识别 UEFI (GPT) 或 BIOS (MBR)
- BBR + FQ 拥塞控制, NTP 时间同步, C.UTF-8 locale
- 内置常用工具: nano, vim, curl, wget, zip, unzip

## 用法

```bash
curl -LO https://raw.githubusercontent.com/Yeqingky/nori/main/nori.sh && sh nori.sh
```

选项: `--ssh-key KEY|URL` `--password PASS` `--net dhcp|static` (默认 static) `--tz ZONE` (默认: IP 所属时区, 否则 UTC) `--cn` (中国镜像). 两者都未提供时, nori 会询问密钥和 password. KEY 原样写入 `authorized_keys`; URL 只抓取一次 (超时 5 秒, 不重试), 响应中每个非空且非注释行都必须是有效公钥.

nori 先把机器切换到内存中的救援系统并从那里安装: 几秒后重新 ssh 登录, 用 `tail -f /var/log/nori.log` 观察进度. 登录与主机密钥保持不变.

支持 Debian, Alpine 或救援/实时系统.
