参考链接：

Unity性能优化内存篇  https://blog.uwa4d.com/archives/optimzation_memory_1.html
Unity的图片压缩格式详解  http://blog.csdn.net/puremilk684/article/details/51472010

## 纹理图片

* Mipmap功能：将UI图片的mipmap功能关闭，适当开启3D模型和场景纹理图片的Mipmap功能。因为Mipmap旨在有效降低渲染带宽的压力，提升游戏的渲染效率。但是，开启Mipmap会将纹理内存提升1.33倍。
* Read&Write选项：Unity引擎中，这个选项是默认关闭的，但是有时候会被开启，所以深度优化时可以检查该选项，并关闭。开启该选项将会使纹理内存增大一倍。
* 纹理尺寸不要过大。
* 纹理格式的话，如果是Android，推荐RGBA ETC2 4BITS，Quality 选择 Normal 就够了。如果是 iOS，推荐 RGBA 16BITS，Quality 选择 Best。当然，如果不带 Alpha 通道的图片，就不用选 RGBA 了，选择 RGB 就可以了。



