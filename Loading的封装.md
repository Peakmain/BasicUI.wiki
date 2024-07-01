#### 效果
![加载loading](https://github.com/Peakmain/BasicUI/assets/26482737/e648337b-9198-4d82-ba55-b823af0502bd)
#### 花束加载loading效果
两种方式：
1、大家在布局中使用
```
<com.peakmain.ui.loading.CircleLoadingView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"/>
```
2、直接在activity中使用show的方式显示和hide的方法隐藏
```
   CircleLoadingView loadingView=new CircleLoadingView(this);
        loadingView.show();
        loadingView.hide();
```
#### 仿58同城加载loading
```
 <com.peakmain.ui.loading.ShapeLoadingView
        android:id="@+id/shape_loading_view"
        android:onClick="click"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
```
默认也是全屏，如果想以loading显示，可以使用show方法
```
ShapeLoadingView shapeLoadingView = new ShapeLoadingView(this);
    shapeLoadingView.show();
```