Welcome to the easy12306 wiki!

1. [中文识别](./Chinese-language-recognition)
1. [图片识别](./Image-recognition)

### 整体的设计思路

1. 借用百度提供的光学字符识别功能，来教我的文字识别器——卷积神经网络。
1. 让文字识别器来教我的图片分类器——统计学专家，看，这张验证码中有打字机哦，这张里也有...
1. 让图片分类器反过来教我的文字识别器，看，这张噪声满满的文字图表示的一定就是这以下八种图片中的某一种。

A教B来，B教A，AB二者很愉快…

### 中文识别在测试集上的效果

![texts](https://user-images.githubusercontent.com/8620842/51301072-e4db2980-1a68-11e9-9981-921973fc19d1.png)

它把路灯当成漏斗了…