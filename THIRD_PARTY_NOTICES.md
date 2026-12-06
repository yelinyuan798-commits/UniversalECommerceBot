# 第三方代码来源

## XianyuAutoAgent

XianyuAutoAgent 的版权声明为 `Copyright (C) 2025 shaxiu`。上游贡献者包括 cvcat。上游按 GNU 通用公共许可证第 3 版或任何后续版本发布，按该协议提供代码且不附带任何担保。[上游版权与授权声明](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/LICENSE#L633-L656) · [本仓库附带的许可证全文](LICENSE)

店小助于 2026 年 7 月 13 日引入下列代码。表中链接固定到本项目引入前的上游版本，方便对照。

| 本仓库文件 | 来源及本项目改动 |
| --- | --- |
| [core/agent.py](core/agent.py) | 沿用上游的旧版 AI 客服实现。[上游文件](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/XianyuAgent.py) |
| [core/context.py](core/context.py) | 在上游会话存储实现上扩展了本地数据处理。[上游文件](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/context_manager.py) |
| [utils/helpers.py](utils/helpers.py) | 沿用上游的闲鱼协议工具和 MessagePack 解码器。2026 年 11 月 3 日更新了 Cookie 解析和消息 ID 生成逻辑。[上游文件](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/utils/xianyu_utils.py) |
| [platforms/xianyu/api.py](platforms/xianyu/api.py) 与 [platforms/xianyu/bot.py](platforms/xianyu/bot.py) | 早期 API 封装沿用了上游代码，消息连接参考了上游协议实现。店小助于 2026 年 11 月 3 日重写了这两个模块。[上游 API](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/XianyuApis.py) · [上游消息连接](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/main.py) |

店小助通过安装脚本获取的第三方软件包各自适用其发布者提供的许可证。
