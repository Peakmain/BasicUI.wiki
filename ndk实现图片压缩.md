#### 效果
![图片压缩](https://github.com/Peakmain/BasicUI/assets/26482737/e772a8f8-7fbf-4cb2-8f38-e2bff792df2f)

#### 使用
因为我现在只编译了arm64-v8a、armeabi-v7a、x86三个的libjpeg的so，所以大家需要在app项目中添加
```
  ndk{
            abiFilters "armeabi-v7a","arm64-v8a","x86"
        }
```
使用方式有两种
- 1、用CompressUtils
```
CompressUtils compressUtils = new CompressUtils();
Bitmap bitmap=compressUtils .decodeFile(path);
compressUtils .compressImage(bitmap, mQuality, path);
```
第二个参数是指你要压缩图片的质量，path是你要压缩图片的路径，目前是你原图的路径

第一个方式比较粗暴，适合改变原图和单张图片的情况

- 2、ImageCompressUtils压缩多个图片,单个图片也支持
```
  //设置输出文件目录
                String directory = Environment.getExternalStorageDirectory() + "/peakmain";
                ImageCompressUtils.with(this)
                        .load(mImageLists)//设置加载图片集合
                        .ignoreCompress(100)//设置忽略的图片大小单位是kb
                        .setQuality(90)//设置压缩质量
                        .setOutFileDir(directory)//设置输出文件目录
                        .setCompressListener(new OnCompressListener() {
                            @Override
                            public void onStart() {
                                Log.e(BuildConfig.TAG,"开始压缩");
                            }

                            @Override
                            public void onSuccess(List<String> list) {
                                Log.e(BuildConfig.TAG,"压缩完成");
                            }

                            @Override
                            public void onError(Throwable e) {
                                Log.e(BuildConfig.TAG,"压缩错误"+e.getMessage());
                            }
                        }).startCompress();
```
>**这里需要注意几点**：1、ignoreCompress默认是100kb，2、setQuality默认不传的情况下是100，3、setOutFileDir设置的是你要保存的图片路径，这里指的是目录