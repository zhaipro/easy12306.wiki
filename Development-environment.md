### 我的开发环境

1. 本机是2010年买来的笔记本，别看如此，它依旧觉得我的打字速度非常慢（好吧，我承认买不起新的）
1. 常规运行环境是国内某云端
1. 深度学习的运行环境是谷歌提供的`Colab`。[Google Colab Free GPU Tutorial](https://medium.com/deep-learning-turkey/google-colab-free-gpu-tutorial-e113627b9f5d)
1. [我的共享文件夹](https://drive.google.com/drive/folders/1GDCQyaHr36c7y1H-19pOKjc_EdAI1wn0)，我搞的很乱
1. 借用kaggle提供的训练环境：https://www.kaggle.com/zhaipro/12306-dataset

决不会关的一些网页：

1. https://keras.io/zh/
1. https://keras.io/zh/getting-started/faq/
1. http://www.ituring.com.cn/book/2599

### 数据集

1. 文字部分：`data.npy`
```
~$ ll -h data.npy
... 21M ... data.npy
~$ python3 -c "import numpy as np;print(np.load('data.npy').shape)"
(20133, 19, 57)
```

2. 百度字符识别：`texts.npz`
```
~$ ll -h texts.npz
... 12M ... texts.npz
~$ python3 -c "import numpy as np;t=np.load('texts.npz');print(t['texts'].shape);print(t['labels'].shape)"
(11164, 19, 57)
(11164,)
```

3. 统计学专家提供的训练集
```
~$ ll -h captcha.npz
... 149M ... captcha.npz
~$ python -c "import numpy as np;t=np.load('captcha.npz');print(t['images'].shape);print(t['labels'].shape)"
(11280, 67, 67, 3)
(11280, 80)
```