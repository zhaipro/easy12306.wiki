### 借用百度提供的中文识别功能

百度文档中心：https://ai.baidu.com/docs#/OCR-API/e1bd77f3

切割验证码中的的文字部分，并灰度图后，将其保存到`data.npy`中。
```
~$ python -c "import numpy as np;print(np.load('data.npy').shape)"
(20133, 19, 57)
```

把出现次数多的名词排到前面，人工估计一共就只有80种名词。假设对单个文字图片的

未完待续...