#### 效果
![仿今日头条的TableLayout](https://github.com/Peakmain/BasicUI/assets/26482737/604c593f-a036-4b91-a118-eb99986a2781)

#### 使用
第一步：自定义自己的TableLayout继承BaseTabLayout<T>将泛型换成自己的实体类就可以了
```
public class TabLayout extends BaseTabLayout<ProjectTreeBean> {//换成自己的实体类


    public TabLayout(Context context) {
        super(context);
    }

    public TabLayout(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    public TabLayout(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    @Override
    public String setTableTitle(List<ProjectTreeBean> bean, int position) {
        return bean.get(position).getName();//标题的名字，换成自己的
    }
}
```
第二步：在自己的布局中使用自己定义的布局就可以了

一共3个属性
```
    <declare-styleable name="ColorTrackTextView">
        <!--文字未选中默认的颜色-->
        <attr name="originTextColor" format="color" />
        <!--文字选中的时候颜色-->
        <attr name="changeTextColor" format="color" />
        <!--是否显示下划线-->
        <attr name="isShowTextUnderLine" format="boolean" />
    </declare-styleable>
```