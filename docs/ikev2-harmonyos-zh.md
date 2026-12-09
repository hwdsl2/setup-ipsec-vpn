# 华为 Mate X6 使用系统原生 IKEv2 VPN 的证书导入与认证排查

在 Mate X6（HarmonyOS 7.0.0.111，API 26）上，系统设置可以直接导入 hwdsl2 项目导出的原始 `.p12`，也可以用其中的密钥连接 IKEv2/IPSec RSA。实测服务端为 `hwdsl2/ipsec-vpn-server:debian`，Libreswan 5.4.1。安装和连接都由系统完成，无需额外应用。其他机型和系统版本可先尝试下面的手机设置，再根据握手结果决定是否需要调整服务端。[项目 IKEv2 中文指南](https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/docs/ikev2-howto-zh.md)

## 手机上怎样安装 CA 和客户端证书？

准备管理员提供的两个文件：当前 VPN 的公开 CA 证书（本次使用 PEM 编码的 `.crt`），以及分配给这台手机的客户端 `.p12`。后者含私钥，请通过可信渠道传到手机。

1. 进入 **设置 → 隐私和安全 → 高级 → 证书与凭据 → 从存储设备安装 → CA 证书**。确认系统提示，选择 CA 文件。安装后在 **CA 证书 → 用户** 查看详情，与管理员核对完整 SHA-256 指纹。重新部署的服务器可能生成名称相同、指纹不同的 CA。
2. 回到 **从存储设备安装**，这次选 **系统凭据**，再用系统文件选择器选中原始 `.p12`。密码框填导出这份文件时使用的口令。本次样本使用空口令，留空点“确认”后显示“安装成功”。
3. 打开 **凭据列表 → 系统**。本次导入后，客户端别名下显示 1 个用户密钥、2 张用户证书，同一别名也出现在 VPN 的用户证书选项里。如果从“文件管理”点开 `.p12` 没有安装入口，可以直接从上述设置菜单选文件。

## 原生 VPN 的字段怎么填？

进入 **设置 → 移动网络 → VPN → 添加 VPN**。下面用 `phone-demo` 举例，实际填写自己的证书身份和服务器地址。

| 字段 | 填写方法 |
| --- | --- |
| 名称 | 自定，用于识别这条连接 |
| 类型 | IKEv2/IPSec RSA |
| 服务器地址 | 使用管理员提供且与服务端证书匹配的地址，例如 `vpn.example.org` |
| IPSec 标识符 | 本次使用客户端证书的 DNS 型备用名称（DNS SAN）。若该值为 `phone-demo`，手机就填 `phone-demo` |
| IPSec 用户证书 | 选择刚导入的客户端系统凭据 |
| IPSec CA 证书 | 选择已核对指纹的 VPN CA |
| IPSec 服务器证书 | 选择“来自服务器” |

保存并连接。此 RSA 配置的连接弹窗允许用户名、密码留空。如果此时已连接，可直接验证流量。

## 已能选到用户证书，为什么还会认证失败？

本例中，服务端已经收到手机的 IKE_AUTH 请求。Pluto 解码后的载荷包含 `IDi,CERTREQ,AUTH`，却缺少 `CERT`。其中 `AUTH` 是手机的签名，`CERTREQ` 表示手机向服务端索取证书。前一轮交换中，服务端也向手机请求了由正确 CA 签发的证书。手机省略客户端证书的内部原因仍未知。

服务端管理员可以先运行以下只读命令，容器名按实际部署替换。

```sh
docker exec ipsec-vpn-server ipsec --version
docker exec ipsec-vpn-server certutil -L -d sql:/etc/ipsec.d
docker exec ipsec-vpn-server ipsec listpubkeys
docker exec ipsec-vpn-server ipsec trafficstatus
```

本例里，NSS 证书库保存了客户端证书，但 Pluto 的运行时公钥列表中找不到该客户端身份。手机又省略了 `CERT`，服务端因此找不到验签所需的公钥，返回 `AUTHENTICATION_FAILED`。单看这一条错误码无法判断是否遇到了同一问题，需要结合载荷和公钥列表。

## 管理员怎样验证预加载证书的办法？

本次保留原有 `ikev2-cp`，复制其完整连接段并为副本单独命名，保留原有 CA、RSA 认证、算法和地址池。在核对 NSS 中客户端叶证书的 SHA-256 与手机所用 P12 的叶证书一致后，只调整副本中的以下对端设置。以下为字段示意。

```ini
  right=<本次握手在容器侧观察到的对端 IP>
  rightid=@phone-demo
  rightcert=<已核对的客户端叶证书 NSS 别名>
```

`rightid` 的写法对应本次观测到的 FQDN 类型身份；手机字段中填写的值没有前导 `@`。`rightcert` 指向客户端叶证书。将完整的具名副本写入容器临时配置后，用 `ipsec addconn --checkconfig --config <临时配置路径>` 检查语法，再用 `ipsec addconn --config <临时配置路径> <副本连接名>` 加载。Pluto 的运行时公钥缓存由同一进程中的连接共享。

手机再次连接后，Pluto 日志出现 `authenticated peer using preloaded certificate`，随后出现 `established Child SA`。服务器用预加载证书中的 RSA 公钥验证了手机的签名，原始 P12 可以继续使用。临时连接只在当前 Pluto 进程中有效，重启后需重新加载。本例绑定的是当前网络下容器实际看到的对端地址，手机换网后可能变化。证书续签或更换时也应重新核对绑定关系。

## 怎样确认数据真的经过隧道？

连接成功后，在手机上访问一个经 VPN 才可达的内网目标，并比较访问前后 `ipsec trafficstatus` 中同一条 CHILD_SA 的 `inBytes` 和 `outBytes`。本次手机向容器内网地址发出 4 个 ICMP 请求，4 个均收到回复。复核时，手机隧道接口的发送字节数等于服务端的接收字节数，反方向也完全吻合。

验证范围为当前 Wi-Fi 下的 IPv4 隧道。蜂窝网络切换、长时间锁屏、重启恢复和公网 IPv6 仍待验证。向社区反馈复现结果时，提供机型、系统与 Libreswan 版本、握手失败阶段及脱敏的载荷名称即可。P12、私钥、密码和完整客户端配置应留在本地。
