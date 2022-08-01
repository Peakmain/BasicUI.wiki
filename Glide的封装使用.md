#### 使用
- 简单使用
```
 ImageLoader.getInstance().displayImage(this, data.get(0).getUrl(), mImageView);
```
- 占位图的使用
```
 ImageLoader.getInstance().displayImage(this, data.get(1).getUrl(), mImageView, R.mipmap.ic_default_portrait);
```
- 圆角图片
```
 ImageLoader.getInstance().displayImageRound(this, data.get(2).getUrl(), mImageView,50 ,0);
```
- 指定图片的大小
```
ImageLoader.getInstance().displayImage(this,data.get(4).getUrl(),mImageView,800,800,0);
```
- 切换图片加载库
```
ImageLoader.getInstance().exchangeImageLoader(切换的库)
```
- 设置user-agent
```
  ImageLoader.instance.userAgent("自定义UserAgent")
```