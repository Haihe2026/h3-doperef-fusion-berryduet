# 草莓二重奏

![小鼠与小熊猫合作，把最后一颗草莓放在蛋糕正中](preview.gif)

[有声正片](demo.mp4) · [庆祝单帧](example.png) · [双语分镜和提示词](prompts.md)

下载 [index.html](index.html) 原文件，用浏览器离线打开。点 **Kitchen**、**Sound**、**Play**。点画面暂停，拖动时间条看交接，**Save PNG** 保存当前画面。**Ta-da!** 跳到庆祝一幕。

## 拆出三张参考图

随时按下三个编号按钮，分别导出 1280 × 720 图片。第一张是绿条围裙的小熊猫，第二张是红格围裙的小鼠，第三张是无角色的厨房和中心留空的蛋糕。两张角色图为浅底半身设定。复用时保留编号，重点看 3.33 秒交接和 6.25 秒落果。

把[开场](before.png)和[欢呼](after.png)放进 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=berryduet&utm_campaign=before-after-studio&utm_content=before-after-studio)，选 **Side by side**，展开 **Adjust individual images** 并完整容纳两图，保存 1920 × 1080 PNG。主站只做静态排版，动画和参考图导出在本地完成。

## 研究来源

[siraxe 发布的 H3 DopeRef Fusion 试验适配器](https://huggingface.co/siraxe/h3_doperef_fusion)探索将多张图中的角色与环境融合。作者注明训练基础为 [CCP6/DopeRef](https://huggingface.co/CCP6/DopeRef)。若自行使用模型，请先核对上游许可和输入方式。

本片为十秒原创 Canvas 动画，每秒 24 帧，配乐由 Web Audio 合成。已测试浏览器交互与导出，未运行适配器或测试模型的角色一致性，也未附带第三方权重和媒体。仓库原创文件采用 [MIT 许可](LICENSE)。
