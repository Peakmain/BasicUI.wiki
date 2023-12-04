#### 效果
![TextView的封装.jpg](https://github.com/Peakmain/BasicUI/assets/26482737/e8dcfd21-3d15-4d91-ba3f-76653a255d26)

#### ShapeTextView
这个支持设置背景颜色，背景的圆角，线条的颜色，线条的宽度，支持文字上下左右图片资源两者居中，减少布局嵌套
```
    <com.peakmain.ui.widget.ShapeTextView
        android:id="@+id/shape_text_view"
        android:layout_width="@dimen/space_100"
        android:layout_height="@dimen/space_100"
        android:layout_centerInParent="true"
        android:gravity="center"
        android:textColor="@color/color_white"
        android:textSize="28sp"
        tools:text="A"
        app:shapeTvRadius="@dimen/space_6"
        app:shapeTvBackgroundColor="#333333" />
```
一共有以下属性
```
    <!--自定以CircleImageView属性-->
    <declare-styleable name="ShapeTextView">
        <!--设置线条的宽度-->
        <attr name="shapeTvStrokeWidth" format="dimension|reference" />
        <!--设置线条的颜色-->
        <attr name="shapeTvStrokeColor" format="color|reference" />
        <!--设置弧度-->
        <attr name="shapeTvRadius" format="dimension|reference" />
        <!--设置背景颜色-->
        <attr name="shapeTvBackgroundColor" format="color|reference" />
        <!--设置渐变开始颜色-->
        <attr name="shapeTvStartColor" format="color|reference" />
        <!--设置渐变结束颜色-->
        <attr name="shapeTvEndColor" format="color|reference" />
        <!--设置渐变方向-->
        <attr name="shapeTvOriention" format="integer">
            <enum name="LEFT_RIGHT" value="0" />
            <enum name="TOP_BOTTOM" value="1" />
        </attr>
        <!--RECTANGLE=0, OVAL=1, LINE=2, RING=3 默认是0-->
        <attr name="shapeTvShape" format="enum">
            <enum name="rectangle" value="0" />
            <enum name="oval" value="1" />
            <enum name="line" value="2" />
            <enum name="ring" value="3" />
        </attr>
        <!--是否开启点击后动画效果 默认false-->
        <attr name="shapeTvActiveMotion" format="boolean" />
        <!--按下后的背景颜色,也就是android:status_pressed功能-->
        <attr name="shapeTvPressedColor" format="color|reference" />
        <!--四周的圆角-->
        <attr name="shapeTvTopLeftRadius" format="dimension|reference" />
        <attr name="shapeTvTopRightRadius" format="dimension|reference" />
        <attr name="shapeTvBottomLeftRadius" format="dimension|reference" />
        <attr name="shapeTvBottomRightRadius" format="dimension|reference" />
    </declare-styleable>
```
##### TextView和ShapeTextView设置圆角代码区别
![image](https://github.com/Peakmain/BasicUI/assets/26482737/dc4c2ae8-cd24-40bd-beaa-5173ebdbfd99)
#### ShapeLinearLayout
使用
```
<com.peakmain.ui.widget.ShapeLinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    app:shapeLlBackgroundColor="@color/white"
    app:shapeLlRadius="4dp" />
```
一共有以下几个属性
```
    <!--自定义LinearLayout-->
    <declare-styleable name="ShapeLinearLayout">

        <attr name="shapeLlStrokeWidth" format="dimension|reference" />
        <attr name="shapeLlStrokeColor" format="color|reference" />
        <!--background color-->
        <attr name="shapeLlBackgroundColor" format="color|reference" />
        <!--background radius-->
        <attr name="shapeLlRadius" format="dimension|reference" />
        <attr name="shapeLlStartColor" format="color|reference" />
        <attr name="shapeLlEndColor" format="color|reference" />
        <!--四周的圆角-->
        <attr name="shapeLlTopLeftRadius" format="dimension|reference" />
        <attr name="shapeLlTopRightRadius" format="dimension|reference" />
        <attr name="shapeLlBottomLeftRadius" format="dimension|reference" />
        <attr name="shapeLlBottomRightRadius" format="dimension|reference" />
    </declare-styleable>
```
#### ShapeConstraintLayout
使用
```
<com.peakmain.ui.widget.ShapeConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:paddingTop="@dimen/dimen_150"
    android:paddingBottom="@dimen/dimen_150"
    app:shapeClBackgroundColor="@color/white"
    app:shapeClTopLeftRadius="@dimen/dimen_4"
    app:shapeClTopRightRadius="@dimen/dimen_4">
```
一共有以下属性
```
    <declare-styleable name="ShapeConstraintLayout">

        <attr name="shapeClStrokeWidth" format="dimension|reference" />
        <attr name="shapeClStrokeColor" format="color|reference" />
        <!--background color-->
        <attr name="shapeClBackgroundColor" format="color|reference" />
        <!--background radius-->
        <attr name="shapeClRadius" format="dimension|reference" />
        <attr name="shapeClStartColor" format="color|reference" />
        <attr name="shapeClEndColor" format="color|reference" />
        <!--四周的圆角-->
        <attr name="shapeClTopLeftRadius" format="dimension|reference" />
        <attr name="shapeClTopRightRadius" format="dimension|reference" />
        <attr name="shapeClBottomLeftRadius" format="dimension|reference" />
        <attr name="shapeClBottomRightRadius" format="dimension|reference" />
    </declare-styleable>
```