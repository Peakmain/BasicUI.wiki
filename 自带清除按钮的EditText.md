#### 效果
![自带删除的EditText.jpg](https://github.com/Peakmain/BasicUI/blob/androidx/img-preview/自带删除的EditText.jpg)&emsp;

#### 使用
自带清除按钮的图标，并且可对删除按钮进行填色，或者对删除按钮图标进行替换
```
 <com.peakmain.ui.widget.AutoDeleteEditText
                    android:id="@+id/edt_address"
                    android:layout_width="0dp"
                    android:layout_height="match_parent"
                    android:layout_weight="3"
                    android:paddingBottom="@dimen/spacing_5"
                    app:ad_HintColor="@color/color_9B9B9B"
                    app:ad_TextColor="@color/color_4A4A4A"
                    app:ad_TextSize="@dimen/font_16"
                    app:ad_hint="@string/input_details_address"
                    app:ad_paddingTop="@dimen/spacing_15"
                    app:ad_top="true" />
```
一共11个属性
```
    <!--自定义带有删除按钮的Edittext-->
    <declare-styleable name="AutoDeleteEditText">
        <!--字体大小-->
        <attr name="adet_text_size" format="dimension" />
        <!--字体颜色-->
        <attr name="adet_text_color" format="color|reference" />
        <!--未输入文字是字体颜色-->
        <attr name="adet_hint_color" format="color|reference" />
        <!--是否内容居上-->
        <attr name="adet_isTop" format="boolean|reference" />
        <!--内容内边距离顶部的距离-->
        <attr name="adet_padding_top" format="dimension|reference" />
        <!--hint的资源-->
        <attr name="adet_hint" format="string|reference" />
        <!--是否单行-->
        <attr name="adet_isSingle" format="boolean|reference" />
        <!--输入类型-->
        <attr name="android:inputType" />
        <!--输入长度-->
        <attr name="adet_max_length" format="integer|reference" />
        <!--删除的图片的颜色-->
        <attr name="adet_tint_color" format="color" />
        <!--删除图片的资源-->
        <attr name="adet_delete_src" format="reference|color" />
    </declare-styleable>

```