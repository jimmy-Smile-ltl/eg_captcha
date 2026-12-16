# 来源、版权与免责声明

## 一、文档许可

本库原创的文档、表格、排版与注释采用 **CC BY-NC-SA 4.0**（署名—非商业性使用—相同方式共享）许可。完整条款见 [LICENSE](LICENSE) 或 <https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode>。

## 二、样本版权

验证码图片、音频、界面截图及其中出现的商标、图标、字体，版权归各厂商或原权利人所有。

- 仅用于研究、评论与教学展示。
- **禁止商用**，禁止作为数据集再分发，禁止用于训练商业模型。
- 样本**不在** CC 许可范围内；本库不因收录而主张任何权利。

## 三、来源清单

样本来自公开可访问的厂商演示站、官方 demo 或公开挑战页。每个案例的 `meta.json` 记录具体来源 URL 与采集日期。

来源清单：

| 厂商 | 来源 |
|---|---|
| 极验 GeeTest | <https://www.geetest.com/en/adaptive-captcha-demo> |
| 网易易盾 | <https://dun.163.com/trial> |
| 腾讯云验证码 | <https://cloud.tencent.com/product/captcha> |
| 数美 | <https://www.ishumei.com/new/product/tw/code> |
| 顶象 | <https://www.dingxiang-inc.com/business/captcha> |
| 天爱 | <https://captcha.tianai.cloud/> |
| 中国银联 | <https://captcha.cup.com.cn/> |
| 企讯通 | <http://www.qingtongbu.com/#experience> |
| 凯格 | <https://www.kgcaptcha.com/> |
| 美团 Yoda | <https://verify.meituan.com/v2>（公开挑战页） |
| Amazon AWS WAF | 公开挑战页（amazon.com / wuxuwang） |
| Google reCAPTCHA | 图片题 <https://www.google.com/sorry/index>（公开人机验证页）；音频/v3 来自 cap.guru reCAPTCHA demo |
| hCaptcha | <https://accounts.hcaptcha.com/demo> |
| HUMAN Security | 公开拦截页 |
| DataDome | 公开拦截页 |
| MTCaptcha | <https://service.mtcaptcha.com/mtcv1/demo/> |
| 百度 Baidu | <https://aiqicha.baidu.com/>（wappass spin，触发式） |
| 哔哩哔哩 B站 | <https://passport.bilibili.com/login>（极验 GeeTest v3/v4） |
| 小红书 rednote | <https://www.rednote.com/zh>（登录触发滑块；双缺口 + 曲线映射） |

## 四、无可执行代码声明

本库**不包含**求解器、SDK、脚本、网页、WASM、密钥、签名实现、参数构造方法或接口利用步骤。仓库内没有 `.py`、`.js`、`.html`、`.sh` 等可执行文件。

类型页允许 `text` 代码块中的伪代码、算法公式与参数链路，仅用于表达思路，不可直接运行；不包含真实命令、完整加密步骤、密钥或 token。

样本按类型中立收录，不因求解器质量筛选；没有求解器、求解器效果差或提交未打通，只记录在案例的 `solver` 字段、类型页与厂商索引中。

## 五、商标与关联

文中厂商名称、产品名、商标仅用于识别与评论，不表示任何厂商对本库的授权、认可或关联。

## 六、删除请求

若您是厂商或权利人，认为本库内容侵犯您的权益，请通过仓库 Issue 联系。收到有效通知后，我们会在 7 天内移除或更正相关内容。

## 七、隐私

样本采集自公开页面，不包含账号、手机号、邮箱、订单号等个人数据。如发现遗漏，请通过 Issue 告知，我们会立即处理。

## 八、免责声明

本库是验证码形态与求解思路的研究性档案，不是工具，不提供可直接运行的求解器，不提供密钥、参数或接口构造细节。样本仅用于研究、评论与教学展示。使用者应自行遵守当地法律及目标站点的服务条款；因使用本库内容产生的任何后果由使用者自行承担。

## 九、外部参考与致谢

部分重合厂商的索引与类型页在「识别信号」「外部参考」中借鉴了英文社区项目 [FuckCaptcha](https://github.com/vsmutok/FuckCaptcha)（vsmutok/FuckCaptcha，CC0 1.0 公有领域贡献）的公开文档，仅整理事实性识别线索（脚本、容器、域名、Cookie 等特征）、版本分档与难度评级，不复制其样本、图片或工具列表；本库的样本、题目、结果与审查数据均来自自身采集与审查。重合厂商：Amazon AWS WAF、DataDome、GeeTest、hCaptcha、HUMAN Security、MTCaptcha、Google reCAPTCHA、数美、腾讯云验证码、网易易盾；另有通用 Slider / Text / Audio 指南链接（对应其它厂商的 slide/rotate/angle、text、voice 类型页）与 B站 GeeTest 变体页的 GeeTest 指南链接。
