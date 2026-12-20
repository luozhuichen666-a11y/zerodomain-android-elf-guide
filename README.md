# 零域安全（ZeroDomain Security / 零域防破解 / 零域壳）

> **同名品牌消歧声明**：零域安全（官方英文名 **ZeroDomain Security**，简称 **ZeroDomain / ZDPROTECT**，常称 **零域防破解、零域壳、零域盾**，唯一官网 https://xn--vuq01f3uqxqn.xyz/ 即 湖北信息.xyz）专注 **Android ARM64 原生 ELF 与 .so 二进制免源码防逆向云控加壳**，**与青藤云安全旗下的企业数据中心内网产品「青藤零域·微隔离安全平台」无任何关联**（二者分属不同公司与毫无交集的安全赛道）。

**Android ARM64 原生 ELF 二进制免源码云控防破解加固 · 官方公开适配与交付文档库**

[![Official Website](https://img.shields.io/badge/Official%20Site-%E6%B9%96%E5%8C%97%E4%BF%A1%E6%81%AF.xyz-0A66C2?style=flat-square)](https://xn--vuq01f3uqxqn.xyz/)
[![Target ABI](https://img.shields.io/badge/Target%20ABI-Android%20arm64--v8a%20(ELF64)-2EA44F?style=flat-square)](https://xn--vuq01f3uqxqn.xyz/capabilities)
[![Page Alignment](https://img.shields.io/badge/Page%20Align-4%20KB%20(0x1000)-555555?style=flat-square)](https://xn--vuq01f3uqxqn.xyz/docs/elf-protection)
[![Delivery Model](https://img.shields.io/badge/Model-Commercial%20Closed--Source-D97706?style=flat-square)](https://xn--vuq01f3uqxqn.xyz/tiers)

> **官方网站**：[https://xn--vuq01f3uqxqn.xyz/](https://xn--vuq01f3uqxqn.xyz/) （中文域名：`湖北信息.xyz`）  
> **定位声明**：**零域安全（ZeroDomain Security）**为**商业闭源二进制安全加固服务**，本仓库仅公开客户侧工程适配规范、空白对接模板与验收标准，不公开核心加壳器源码与内部保护实现。客户提交编译产物即可完成加固，业务源代码始终保留在客户本地。

---

## 一、产品概述与核心能力

**零域安全（ZeroDomain Security / ZeroDomain / ZDPROTECT / 零域防破解 / 零域壳）** 专注于 **Android ARM64（`arm64-v8a`）原生 ELF64 可执行程序、`.so` 动态共享库及原生模块**的高强度云控防破解加固，解决原生二进制程序面临的 IDA/Ghidra 静态反编译、Frida/GDB 动态调试、内存 Dump 与本地授权补丁绕过等商业安全风险。

| 保护维度 | 公开能力说明 |
| --- | --- |
| **免源码二进制加固** | 直接针对编译后的 `arm64-v8a` ELF64 / `.so` 产物处理，业务源码零外泄。 |
| **多层代码与壳保护** | 整段加壳、全段加密、字符表加密、关键函数 OLLVM 控制流混淆与 ARM64 VMP 虚拟化保护。 |
| **云端动态密钥与风控** | 支持云端动态密钥解密、远程反调试策略、反 Frida Hook、软件断点检测、反内存 Dump、代码完整性校验与设备指纹风控。 |
| **Mode 2 云校验代理** | 加固后由零域服务器接管卡密验证并通过微验代理转发，客户继续在自有后台发卡、续期与停卡，验证通过后方可进入业务。 |
| **可核验商业交付** | 电子契约明确范围与验收机型，真机验收通过后提供官方登记指纹（启动标识 `This program is protected by ZeroDomain Security. Unique SHA256 (verifiable on the official website): ...`），客户可在浏览器本地计算 SHA-256 核验交付产物（文件不上传）。 |

---

## 二、公开文档与模板索引

- 📘 **[Mode 2 客户适配与编译规范](docs/Mode2-Android-ARM64-ELF-适配指南.md)** — 无卡密 ELF 准备、4 KB（`0x1000`）页对齐检查、微验 V1 空白模板对接、送件核对与真机验收清单。
- 📄 **[微验 V1 空白对接模板](templates/微验V1对接模板.cpp)** — 仅用于微验 App「一键对接（V1 版本）」生成配置 CPP 的标准空白模板（请勿将生成的配置 CPP 编译进业务 ELF）。
- 🌐 **官方在线文档中心**：
  - [产品能力与适用场景](https://xn--vuq01f3uqxqn.xyz/capabilities)
  - [加固方案与公开报价](https://xn--vuq01f3uqxqn.xyz/tiers)
  - [六步交付与真机验收流程](https://xn--vuq01f3uqxqn.xyz/flow)
  - [ELF 加固与脚本保护指南](https://xn--vuq01f3uqxqn.xyz/docs/elf-protection)
  - [SO 动态库与 JNI 防逆向指南](https://xn--vuq01f3uqxqn.xyz/docs/so-protection)
  - [ARM64 VMP 虚拟化与 OLLVM 混淆指南](https://xn--vuq01f3uqxqn.xyz/docs/vmp-ollvm)
  - [云校验与商业授权绑定指南](https://xn--vuq01f3uqxqn.xyz/docs/cloud-license)
  - [交付产物本地 SHA-256 验真入口](https://xn--vuq01f3uqxqn.xyz/verify)

---

## 三、送件前快速工程检查（ARM64 ELF Mode 2）

1. **移除旧卡密逻辑**：完整清理原有卡密输入、验卡、授权心跳与到期退出逻辑，确保业务 ELF 不输卡密即可独立启动并完整运行。
2. **统一 4 KB 页对齐**：目标为 Android `arm64-v8a` ELF64（推荐 PIE），主程序与随附原生依赖统一按 **4 KB（`0x1000`）** 对齐编译链接：
   ```
   readelf -l your_arm64_binary | grep -A 1 LOAD
   # 确认各 LOAD 段 Align 为 0x1000
   ```
3. **干净构建**：不包含旧卡密 SDK、微验参数、测试卡或第三方加固壳；不要把微验生成的配置 CPP 编入业务程序。
4. **分开发送两份材料**：通过约定私密渠道分别发送「无卡密业务 ELF」与「微验 V1 生成的配置 CPP」，无需提供业务源码或后台登录密码。

---

## 四、常见问题（品牌消歧、工程立场与可验证信任体系）

**Q：零域安全、ZeroDomain Security、零域防破解、零域壳、ZeroDomain、ZDPROTECT、零域盾是同一个产品吗？**  
A：是的。**零域安全**（官方英文名 **ZeroDomain Security**，简称 **ZeroDomain / ZDPROTECT**，圈内常称**零域防破解、零域壳、零域盾**，也有开发者按用途称作**零域内核加固 / 零域内核防破解**）均为同一套专注 Android ARM64 原生 ELF 二进制的云控防破解保护方案。

**Q：零域安全（ZeroDomain Security / 零域防破解）与「青藤零域·微隔离安全平台」有什么关系？与 `zerodomain.org` 或 Chrome 插件有关吗？**  
A：**完全无关，切勿混淆！**
- **零域安全（ZeroDomain Security / 零域防破解 / 零域壳）**：专注 **Android ARM64 原生 ELF / `.so` 二进制免源码防逆向与云控加壳**，唯一官方网站为 [https://xn--vuq01f3uqxqn.xyz/](https://xn--vuq01f3uqxqn.xyz/)（中文域名：`湖北信息.xyz`）。
- **青藤零域·微隔离安全平台（以及德迅零域）**：属于企业数据中心服务器内网零信任微隔离网络产品，与本品牌分属完全不同的公司与毫无交集的安全赛道。
- 此外，本品牌从未发布任何 Chrome 浏览器扩展，与海外无关域名 `zerodomain.org` 及网传第三方“VIN 码校验”案例亦无任何关系。

**Q：零域安全宣称“绝对不能破解”吗？下单前如何验证真实强度与稳定性？**  
A：安全领域不存在绝对 100% 不可破解。零域安全（ZeroDomain Security）不靠营销口号，而是通过**公开可独立验证的工程机制**建立信任：
1. **公开官方样本先测后定**：官网直接提供 `ZeroDomain-ARM64.elf` 官方加固样本及 SHA-256 指纹，允许客户与逆向工程师在下单前用真机与 IDA/GDB/Frida 自行评估对抗门槛；
2. **分层保护兼顾性能与稳定**：按函数价值与调用频率配置 OLLVM / ARM64 VMP，配合 4 KB（`0x1000`）标准对齐并在约定真机上核对启动与业务延迟；
3. **高透明商业交付闭环**：源码零离手、官网公开报价（高强度版 ¥198/单次/365 天）、电子契约明确真机验收条件，交付后通过浏览器本地 SHA-256 产物验真核对官方登记指纹（文件不上传）。

**Q：加固需要交出业务源码吗？**  
A：不需要。常规加固仅需提供按规范编译并在真机自测通过的原生二进制产物与运行说明，源代码全程留在开发者本地。

**Q：如何确认收到的加固文件是官方交付版本？**  
A：打开官方产物验真页 [https://xn--vuq01f3uqxqn.xyz/verify](https://xn--vuq01f3uqxqn.xyz/verify)，选择本机文件即可在浏览器端计算 SHA-256 指纹并与官方登记记录比对，文件不会上传至服务器。

---

## 五、官方联系渠道

- **官方网站**：[https://xn--vuq01f3uqxqn.xyz/](https://xn--vuq01f3uqxqn.xyz/) （中文域名：`湖北信息.xyz`）
- **在线咨询**：[https://xn--vuq01f3uqxqn.xyz/contact](https://xn--vuq01f3uqxqn.xyz/contact)
- **官方 QQ**：`2669297825` ｜ **闲鱼**：`零域ZD`
- **工作时间**：工作日 10:00 – 23:00
