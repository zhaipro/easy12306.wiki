### 图片识别

#### 第一步，获取训练集

来源：https://www.kaggle.com/libowei/12306-captcha-image

将其转换为`images.npz`文件。
```
~$ ll -h images.npz
... 148M ... images.npz
~$ python -c "import numpy as np;t=np.load('images.npz');print(t['images'].shape);print(t['labels'].shape)"
(11794, 66, 66)
(11794,)
```

#### 第二步，深度学习

让卷积神经网络从`images.npz`中学习：
学习中，嗨嗨…

数据的下载地址：

1. https://drive.google.com/drive/folders/1GDCQyaHr36c7y1H-19pOKjc_EdAI1wn0
