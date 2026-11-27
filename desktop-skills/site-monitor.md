---
name: site-monitor
description: 把企业微信群机器人接成网站和服务器的告警通道；包含完整部署手册，先确认用户的监测机器和企业微信群机器人 Webhook 地址。
---

# Site monitor deployment

The complete deployment guide is installed locally. Read `resources/INSTALL.md`, then `resources/部署手册.md`. Installation of this package does not mean monitoring is running. First collect the user's target machine, websites to monitor, and WeChat Work group robot Webhook URL. Keep the Webhook key in the user's own `.env`, never in chat or Git. Help with the deployment directly; do not ask the user to copy skill files or run installation commands themselves.
