# 可用节点（自动生成）

> 每次筛选后自动重写，最后更新：`2027-01-02 21:10:07+0800`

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
| 抓取链接 | 9807 |
| 去重后节点 | 7239 |
| TCP 预筛剔除 | 3109 |
| 真连接测试 | 7239 |
| 测试通过 | 1843 |
| **最终保留** | **1843** |
| 耗时 | 227.1 秒 |

> 解析阶段跳过：重复 2520、协议未启用 0、无法解析 48

## 协议分布

vmess 877 · ss 606 · vless 357 · trojan 3

## 国内方向探测（节点 → 中国，非中国 → 节点）

保留的 1843 个节点中，有 **1755** 个能经代理访问到国内目标站，**88** 个访问不到。

> 两个必须说清楚的点：
> 1. 这是「节点 → 中国」方向，**不能证明「中国能连到这个节点」**——后者才是你实际使用的方向，必须在国内机器上测才算数。
> 2. 这个延迟值被「测试机 → 节点」那段主导，**不反映节点离中国有多近**（实测香港节点比美国节点还高），所以不参与排序。只能当「能不能到」的参考。

## 节点明细（按延迟升序）

| # | 名称 | 协议 | 服务器 | 延迟 | 到国内目标 | 速度 |
|---|------|------|--------|------|------------|------|
| 1 | ConfigV2RayNG  | vmess | `129.146.77.248:39495` | 28 ms | 1367 ms | - |
| 2 | @meliproxyy | vless | `129.146.20.52:52709` | 38 ms | 945 ms | - |
| 3 | @ConfigV2RayNG | ss | `45.89.173.234:19999` | 39 ms | 896 ms | - |
| 4 | @ConfigV2RayNG | ss | `91.219.212.186:19999` | 42 ms | 953 ms | - |
| 5 | 🇺🇸US-158.173.4.9-0231 | ss | `158.173.4.9:19999` | 43 ms | 645 ms | - |
| 6 | 🇺🇸US-158.173.4.209-0200 | ss | `158.173.4.209:19999` | 43 ms | 670 ms | - |
| 7 | US 🇺🇸 / @Raydikalx / 8E2747 | vmess | `50.3.39.62:1270` | 44 ms | 728 ms | - |
| 8 | @ConfigV2RayNG | ss | `79.110.53.234:19999` | 45 ms | 不可达 | - |
| 9 | @ConfigV2RayNG | ss | `82.102.30.34:19999` | 46 ms | 891 ms | - |
| 10 | @ConfigV2RayNG | ss | `82.102.31.194:19999` | 50 ms | 790 ms | - |
| 11 | @vmesskhodam | ss | `173.244.56.6:443` | 54 ms | 755 ms | - |
| 12 | US 🇺🇸 / @jojo_config / 0E9EE6 | vless | `45.43.192.70:52014` | 55 ms | 664 ms | - |
| 13 | 🇺🇸US-🚀@VPNine1 | ss | `216.36.111.121:8388` | 55 ms | 655 ms | - |
| 14 | 🔵@chillguy_vpn | vless | `198.44.32.35:443` | 56 ms | 722 ms | - |
| 15 | ⚡ b2n.ir/v2ray-configs / 651 | vless | `198.84.90.186:443` | 56 ms | 720 ms | - |
| 16 | US 🇺🇸 / @jojo_config / 24E9A5 | vless | `45.43.192.34:52014` | 58 ms | 659 ms | - |
| 17 | US 🇺🇸 / @jojo_config / 5B1BBA | vless | `45.43.192.70:52014` | 59 ms | 673 ms | - |
| 18 | 🇺🇸 Join+Telegram:@Farah_VPN 🇺🇸 | vless | `45.43.206.79:52014` | 60 ms | 707 ms | - |
| 19 | US 🇺🇸 / @Raydikalx / 5EB706 | vmess | `45.43.192.89:1270` | 60 ms | 654 ms | - |
| 20 | US 🇺🇸 / @Raydikalx / EAAD89 | vmess | `45.43.192.51:11371` | 60 ms | 690 ms | - |
| 21 | US 🇺🇸 / @Raydikalx / 67D256 | vmess | `176.126.194.8:1270` | 61 ms | 671 ms | - |
| 22 | US 🇺🇸 / @Raydikalx / C64268 | vmess | `176.126.194.17:1270` | 61 ms | 683 ms | - |
| 23 | All Operators @MaSTeRSeRVeR1 | vless | `45.43.206.160:52014` | 63 ms | 693 ms | - |
| 24 | US 🇺🇸 / @Raydikalx / A934F1 | vmess | `45.43.192.42:11371` | 63 ms | 651 ms | - |
| 25 | US 🇺🇸 / @jojo_config / E41E8B | vless | `216.167.91.169:443` | 64 ms | 660 ms | - |
| 26 | @ConfigV2RayNG | vless | `216.167.91.169:443` | 64 ms | 660 ms | - |
| 27 | 🇺🇸US-173.244.56.9-5761 | ss | `173.244.56.9:443` | 64 ms | 726 ms | - |
| 28 | US 🇺🇸 / @Raydikalx / 4692B3 | vmess | `45.86.48.15:11371` | 64 ms | 715 ms | - |
| 29 | US 🇺🇸 / @Raydikalx / 9E333A | vmess | `176.126.194.42:11371` | 64 ms | 678 ms | - |
| 30 | US 🇺🇸 / @Raydikalx / 586F83 | vmess | `82.102.31.202:1270` | 64 ms | 670 ms | - |
| 31 | US 🇺🇸 / @Raydikalx / E519AC | vmess | `176.126.192.15:11371` | 65 ms | 679 ms | - |
| 32 | US 🇺🇸 / @Raydikalx / 7EAA74 | vmess | `50.3.39.42:11371` | 65 ms | 731 ms | - |
| 33 | US 🇺🇸 / @Raydikalx / 364319 | vmess | `45.86.48.15:11371` | 66 ms | 735 ms | - |
| 34 | 🇺🇸256748 / ⚡️Telegram = t.me/SOSkeyNET | vless | `38.244.31.207:32655` | 67 ms | 694 ms | - |
| 35 | US 🇺🇸 / @jojo_config / 5E7E72 | vless | `216.173.64.108:443` | 67 ms | 663 ms | - |
| 36 | US 🇺🇸 / @Raydikalx / 926585 | vmess | `50.3.39.17:1270` | 67 ms | 716 ms | - |
| 37 | US 🇺🇸 / @Raydikalx / 1DC068 | vmess | `185.242.5.122:1270` | 67 ms | 1095 ms | - |
| 38 | US 🇺🇸 / @jojo_config / FCC299 | vmess | `176.126.194.35:1270` | 68 ms | 681 ms | - |
| 39 | @ConfigV2RayNG | ss | `79.110.54.178:19999` | 68 ms | 664 ms | - |
| 40 | US 🇺🇸 / @Raydikalx / 86E988 | vmess | `45.43.206.78:11371` | 68 ms | 716 ms | - |
| 41 | US 🇺🇸 / @Raydikalx / 9BC02A | vmess | `45.43.192.24:11371` | 68 ms | 667 ms | - |
| 42 | US 🇺🇸 / @Raydikalx / 5BE876 | vmess | `45.86.48.6:11371` | 68 ms | 721 ms | - |
| 43 | US 🇺🇸 / @jojo_config / 16A86F | vmess | `45.43.192.44:1270` | 69 ms | 652 ms | - |
| 44 | US 🇺🇸 / @jojo_config / 97D738 | vmess | `45.43.192.60:11371` | 69 ms | 669 ms | - |
| 45 | US 🇺🇸 / @Raydikalx / 890220 | vmess | `176.126.194.24:11371` | 69 ms | 660 ms | - |
| 46 | @VPsave | vless | `144.34.152.97:443` | 70 ms | 741 ms | - |
| 47 | US 🇺🇸 / @Raydikalx / 202C52 | vmess | `45.43.206.71:1270` | 70 ms | 752 ms | - |
| 48 | US 🇺🇸 / @Raydikalx / 7A40FB | vmess | `45.43.206.15:11371` | 70 ms | 947 ms | - |
| 49 | US 🇺🇸 / @Raydikalx / BD68AB | vmess | `176.126.194.44:1270` | 70 ms | 681 ms | - |
| 50 | US 🇺🇸 / @Raydikalx / 024B65 | vmess | `45.43.206.33:11371` | 70 ms | 925 ms | - |

> 仅展示前 50 个，共 1843 个；完整列表见 `sub/nodes.txt`。
