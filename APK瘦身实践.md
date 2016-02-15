[转载：APK瘦身](http://www.jayfeng.com/2015/12/29/APK%E7%98%A6%E8%BA%AB%E5%AE%9E%E8%B7%B5/?utm_source=tuicool&utm_medium=referral)

1.tinypng 有损压缩
android打包本身会对png进行无损压缩，不信大家可以看看apk中的图片的大小实际上比你代码工程里的图片要小（针对没进行过无损压缩的那些png图）。
所以，纯粹的进行无损压缩并不会对apk的减小有任何效果，这是我特别想在这里强调的一个经验。
现在大家主流的比较喜欢用的tinypng其实是有损压缩：

https://tinypng.com/
[原文] TinyPNG uses smart lossy compression techniques to reduce the file size of your PNG files…
[翻译] TinyPNG使用智能有损压缩技术，来减少PNG文件的大小…

2.png换成jpeg

3.jpeg换成webp
如果png大图转成jpg还是很大，或者想压的更小，而尽量不降低画质，那么可以考虑一下webp。

android 4.0+才原生支持webp, 但是我们的app是兼容2.3+，所以4.0以下的设备将无法看到图片。

考虑到我们4.0以下的所有设备比例之和大约在0.44%，非常少
4.0以下的设备不会崩溃
我们选择不对4.0以下做webp兼容处理，不显示就不显示。否则，要引入webp相关so文件增大apk大小。

通过把下面四张大图换成webp，webp的quality参数按50配置(据说官方评测75是最佳值)，清晰度勉强可以接受，这个值大家具体按产品要求来定
注：一张大的图片缩小了近10倍

4.大图缩小
如果经过上面的步骤，依然存在大图的话，说明确实图有点大了，可能真的有点大了！
所以，要考虑的问题是，是否有必要保证如此的大小？能否缩小？

5.覆盖arr里的一些大图
一些aar库里面包含根本就没有用的图。最典型的是support-v4兼容库中包含一些“可能”用到的图片，实际上在你的app中不会用到。

6.删除在armable-v7包的so
armable-v7a的库会对图形渲染方面有很大的改进，因为我们主要是一些业务上动态库，所以删掉无大碍。

7.微信资源压缩打包

8.proguard深度混淆代码

9.深度清理代码和资源

10.proguard去符号表

11.provide关键字

12.表情包在线化

13.全版本兼容的着色方案

14.去除重复库

15.去除百度统计

16.使用更小的库

17.插件化

18.功能业务取舍

19.去除无用的语言包

