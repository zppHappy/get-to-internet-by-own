# 可用节点（自动生成）

> 每次筛选后自动重写，最后更新：`2026-12-26 08:59:15+0800`

## 订阅地址

```
https://raw.githubusercontent.com/zppHappy/get-to-internet-by-own/main/sub/base64.txt
```

国内直连 raw 经常不通，用 jsDelivr 镜像（约 12 小时缓存，加 `?t=时间戳` 可强制刷新）：

```
https://cdn.jsdelivr.net/gh/zppHappy/get-to-internet-by-own@main/sub/base64.txt
```

## 本次统计

| 项目 | 数量 |
|---|---|
| 抓取链接 | 4315 |
| 去重后节点 | 4228 |
| TCP 预筛剔除 | 1708 |
| 真连接测试 | 4228 |
| 测试通过 | 1011 |
| **最终保留** | **1011** |
| 耗时 | 163.5 秒 |

> 解析阶段跳过：重复 87、协议未启用 0、无法解析 0

## 协议分布

vmess 883 · vless 79 · ss 49

## 国内方向探测（节点 → 中国，非中国 → 节点）

保留的 1011 个节点中，有 **978** 个能经代理访问到国内目标站，**33** 个访问不到。

> 两个必须说清楚的点：
> 1. 这是「节点 → 中国」方向，**不能证明「中国能连到这个节点」**——后者才是你实际使用的方向，必须在国内机器上测才算数。
> 2. 这个延迟值被「测试机 → 节点」那段主导，**不反映节点离中国有多近**（实测香港节点比美国节点还高），所以不参与排序。只能当「能不能到」的参考。

## 节点明细（按延迟升序）

| # | 名称 | 协议 | 服务器 | 延迟 | 到国内目标 | 速度 |
|---|------|------|--------|------|------------|------|
| 1 | US 🇺🇸 / @Raydikalx / C41F6C | vmess | `173.232.201.62:1270` | 51 ms | 713 ms | - |
| 2 | US 🇺🇸 / @Raydikalx / D18BAE | vmess | `173.232.201.6:11371` | 55 ms | 735 ms | - |
| 3 | US 🇺🇸 / @Raydikalx / 2A8490 | vmess | `173.232.201.44:1270` | 58 ms | 752 ms | - |
| 4 | US 🇺🇸 / @Raydikalx / EB9D6F | vmess | `173.232.201.26:1270` | 60 ms | 741 ms | - |
| 5 | US 🇺🇸 / @Raydikalx / CE90F9 | vmess | `173.232.201.62:1270` | 62 ms | 701 ms | - |
| 6 | US 🇺🇸 / @Raydikalx / B6D4C8 | vmess | `173.232.201.15:11371` | 65 ms | 658 ms | - |
| 7 | US 🇺🇸 / @Raydikalx / 05307F | vmess | `45.86.50.6:11371` | 65 ms | 647 ms | - |
| 8 | US 🇺🇸 / @Raydikalx / 55FF7E | vmess | `15.204.106.100:1270` | 74 ms | 749 ms | - |
| 9 | ⚡ b2n.ir/v2ray-configs / 454 | vless | `15.204.97.216:23576` | 77 ms | 不可达 | - |
| 10 | US 🇺🇸 / @Raydikalx / 09060C | vmess | `15.204.108.134:1270` | 79 ms | 1815 ms | - |
| 11 | US 🇺🇸 / @Raydikalx / 1A7FD6 | vmess | `173.232.201.8:1270` | 83 ms | 652 ms | - |
| 12 | US 🇺🇸 / @Raydikalx / 7925BD | vmess | `15.204.106.167:1270` | 83 ms | 1306 ms | - |
| 13 | US 🇺🇸 / @Raydikalx / 94351B | vmess | `45.86.50.8:1270` | 85 ms | 657 ms | - |
| 14 | ⚡ b2n.ir/v2ray-configs / 453 | vless | `8.6.112.0:443` | 105 ms | 919 ms | - |
| 15 | ⚡ b2n.ir/v2ray-configs / 850 | vless | `32.190.223.207:443` | 116 ms | 903 ms | - |
| 16 | ⚡ b2n.ir/v2ray-configs / 76 | vless | `44.227.253.200:443` | 117 ms | 675 ms | - |
| 17 | US 🇺🇸 / @Raydikalx / 1A7445 | vmess | `38.244.32.211:31377` | 118 ms | 784 ms | - |
| 18 | US 🇺🇸 / @Raydikalx / 98C7C0 | vmess | `172.252.128.8:1270` | 131 ms | 712 ms | - |
| 19 | US 🇺🇸 / @Raydikalx / 18811D | vmess | `129.146.143.80:48111` | 131 ms | 1002 ms | - |
| 20 | US 🇺🇸 / @Raydikalx / 1698E0 | vmess | `172.252.128.17:1270` | 136 ms | 756 ms | - |
| 21 | US 🇺🇸 / @Raydikalx / 09A285 | vmess | `172.252.128.6:11371` | 138 ms | 766 ms | - |
| 22 | US 🇺🇸 / @Raydikalx / B9C130 | vmess | `45.86.49.17:1270` | 141 ms | 737 ms | - |
| 23 | US 🇺🇸 / @Raydikalx / 67AB7D | vmess | `172.252.128.26:1270` | 143 ms | 768 ms | - |
| 24 | US 🇺🇸 / @Raydikalx / 979FD0 | vmess | `172.252.128.15:11371` | 144 ms | 742 ms | - |
| 25 | US 🇺🇸 / @Raydikalx / 517BD7 | vmess | `45.86.49.6:11371` | 146 ms | 749 ms | - |
| 26 | US 🇺🇸 / @Raydikalx / 808BFD | vmess | `158.173.4.208:1270` | 148 ms | 786 ms | - |
| 27 | US 🇺🇸 / @Raydikalx / EC4D25 | vmess | `172.252.128.44:1270` | 149 ms | 732 ms | - |
| 28 | US 🇺🇸 / @Raydikalx / 237D3C | vmess | `79.110.54.186:1270` | 151 ms | 964 ms | - |
| 29 | US 🇺🇸 / @Raydikalx / 40FB6C | vmess | `38.244.32.211:57447` | 152 ms | 834 ms | - |
| 30 | US 🇺🇸 / @Raydikalx / A934F1 | vmess | `45.43.192.42:11371` | 152 ms | 783 ms | - |
| 31 | US 🇺🇸 / @Raydikalx / A97E30 | vmess | `45.43.206.15:11371` | 152 ms | 828 ms | - |
| 32 | US 🇺🇸 / @Raydikalx / 3B7C66 | vmess | `45.43.206.53:1270` | 153 ms | 1053 ms | - |
| 33 | US 🇺🇸 / @Raydikalx / A92B42 | vmess | `158.173.4.8:1270` | 153 ms | 777 ms | - |
| 34 | US 🇺🇸 / @Raydikalx / 450C4D | vmess | `45.43.206.26:1270` | 153 ms | 852 ms | - |
| 35 | US 🇺🇸 / @Raydikalx / 202C52 | vmess | `45.43.206.71:1270` | 154 ms | 818 ms | - |
| 36 | US 🇺🇸 / @Raydikalx / 1E81C9 | vmess | `23.157.40.16:1270` | 154 ms | 1279 ms | - |
| 37 | US 🇺🇸 / @Raydikalx / D0F1D3 | vmess | `45.43.206.42:11371` | 154 ms | 814 ms | - |
| 38 | US 🇺🇸 / @Raydikalx / F050D5 | vmess | `185.242.5.122:1270` | 155 ms | 1146 ms | - |
| 39 | US 🇺🇸 / @Raydikalx / 92FD32 | vmess | `45.43.206.33:11371` | 155 ms | 841 ms | - |
| 40 | US 🇺🇸 / @Raydikalx / A3B478 | vmess | `185.242.5.218:1270` | 155 ms | 1083 ms | - |
| 41 | GB 🇬🇧 / @Raydikalx / C9660B | vmess | `176.126.194.26:1270` | 156 ms | 767 ms | - |
| 42 | US 🇺🇸 / @Raydikalx / 09847D | vmess | `167.88.61.44:1270` | 156 ms | 不可达 | - |
| 43 | US 🇺🇸 / @Raydikalx / 86E988 | vmess | `45.43.206.78:11371` | 156 ms | 848 ms | - |
| 44 | US 🇺🇸 / @Raydikalx / 586F83 | vmess | `82.102.31.202:1270` | 156 ms | 957 ms | - |
| 45 | US 🇺🇸 / @Raydikalx / 8253BA | vmess | `45.43.206.150:11371` | 157 ms | 823 ms | - |
| 46 | GB 🇬🇧 / @Raydikalx / 641694 | vmess | `176.126.194.15:11371` | 157 ms | 766 ms | - |
| 47 | US 🇺🇸 / @Raydikalx / 433AF4 | vmess | `45.43.206.134:1270` | 157 ms | 811 ms | - |
| 48 | US 🇺🇸 / @Raydikalx / 9EC9B4 | vmess | `45.43.192.89:1270` | 157 ms | 770 ms | - |
| 49 | US 🇺🇸 / @Raydikalx / 20F29A | vmess | `45.86.49.17:1270` | 158 ms | 773 ms | - |
| 50 | US 🇺🇸 / @Raydikalx / 872500 | vmess | `45.43.192.26:1270` | 158 ms | 771 ms | - |

> 仅展示前 50 个，共 1011 个；完整列表见 `sub/nodes.txt`。
