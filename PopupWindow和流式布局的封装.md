#### 效果
![popwindow+flowlayout的使用.jpg](https://github.com/Peakmain/BasicUI/blob/androidx/img-preview/popwindow+flowlayout的使用.jpg)&emsp;

#### 关于PopupWindow的封装
```
       new CustomPopupWindow.PopupWindowBuilder(this)
                .setView(R.layout.popup_window_view)//自定义view
                .enableBackgroundDark(true)
                .setAnimationStyle(R.style.PopupWindowAnimation)//设置动画
                .setBgDarkAlpha(0.7f)//设置背景透明
                .create();
```
#### 关于流式布局的使用
```
大家直接在布局中引用即可
<com.peakmain.ui.widget.FlowLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```
在activity中直接设置adapter即可
```
BaseFlowAdapter adapter=new BaseFlowAdapter() {
                @Override
                public int getCount() {
                    return mCount;//自己数据的实体类的大小
                }

                @Override
                public View getView(final int position, ViewGroup parent) {
                    return view;//自己的view
                }
            }
    mFlowLayout.setAdapter(adapter);
```
如果想刷新数据只需要调用自己封装的adapter的notifyDataChange方法即可
```
adapter.notifyDataChange();
```