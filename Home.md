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

### 如何？

![2](https://user-images.githubusercontent.com/8620842/51320752-d6f2cc00-1a9b-11e9-9d2d-7d1e25ddadc5.jpg)

```
~$ python3 main.py 2.jpg
41      # 要找的东西是41
0 0 41  # 第一行第一列就是41
0 1 39
0 2 73  # 上一节有提到，73就是蒸笼
0 3 73
1 0 33
1 1 41
1 2 31  # 最后的这两个是同一种东西
1 3 31
```
