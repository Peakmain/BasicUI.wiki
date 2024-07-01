

#### 一、单布局继承于 CommonRecyclerAdapter<T>,其中需要的方法是
```
public CommonRecyclerAdapter(Context context, List<T> data, int layoutId) {}
```
①、关于设置文本
第一种我们可以直接holder.setText方法
```
holder.setText(int viewId,CharSequence text)
```
第二种就是首先getView然后设置文字
```
TextView tv=holder.getView(view viewId)
tv.setText("")
```
②、可设置文字的颜色，文字的大小，view的点击事件和长按事件，view是否可见，某一条的点击事件
③、设置网络图片可使用setImageByUrl
```
            holder.setImageByUrl(R.id.iv_image, object : ViewHolder.HolderImageLoader(item.filePath!!) {
                override fun displayImage(context: Context?, imageView: ImageView?, imagePath: String?) {
                    ImageLoader.instance!!.displayImage(context!!, imagePath!!, imageView)
                }

            })
```
或者
```
  ImageLoader.instance?.displayImage(mContext!!,item,holder.getView(R.id.iv_image))
```
#### 二、关于多布局
继承extends CommonRecyclerAdapter<T>.但是实现的方法是  
```
public CommonRecyclerAdapter(Context context, List<T> data, MultiTypeSupport<T> multiTypeSupport) {}
```
for example:
```
 class MultiTypeRecyclerAdapter(context: Context?, data: List<String>) : CommonRecyclerAdapter<String>(context, data, multiTypeSupport=object :MultiTypeSupport<String>{
    override fun getLayoutId(item: String, position: Int): Int {
        if(position%2==0&&position%3!=0){
            return R.layout.item_recyclerview_home
        }else if(position%3==0){
            return R.layout.recycler_view_image
        }
        return R.layout.item_flow_layout
    }
}){
    override fun convert(holder: ViewHolder, item: String) {
        val position = holder.adapterPosition
        when {
            position%2==0&&position%3!=0 -> {
                holder.setText(R.id.tv_title,item)
            }
            position%3==0 -> {
                ImageLoader.instance?.displayImage(mContext!!,item,holder.getView(R.id.iv_image))
            }
            else -> {
                holder.setText(R.id.tv_label,item)
            }
        }
    }
}
```
#### 三、recyclerview实现下拉刷新、加载更多和多状态布局
##### 效果
![RecyclerView实现下拉刷新和加载1](https://github.com/Peakmain/BasicUI/assets/26482737/84aa3b54-ec90-48f8-85a8-0c6ed79af5b9)
![RecyclerView实现下拉刷新和加载更多2](https://github.com/Peakmain/BasicUI/assets/26482737/2719c91c-78be-4cfa-a850-d1ebfc944952)

##### 使用
①、布局
```
   <com.peakmain.ui.recyclerview.view.LoadRefreshRecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
```
②、下拉刷新
```
  mRecyclerView.addRefreshViewCreator(new DefaultRefreshViewCreator());
  mRecyclerView.setOnRefreshListener(this);
```
③、重写onRefresh的方法,数据获取完之后在其中调用onStopRefresh方法停止下拉刷新
```
   public void onRefresh() {
        new Handler().postDelayed(() -> {
            List<String> data = getData();
            mAdapter.setData(data);
            mRecyclerView.onStopRefresh();
        }, 2000);
    }
```
④、加载更多
```
mRecyclerView.addLoadViewCreator(new DefalutLoadViewCreator());
mRecyclerView.setOnLoadMoreListener(this);
```
⑤、重写onLoad方法,数据获取完之后在其中调用onStopLoad方法停止加载更多
比如示例中的代码
```
  public void onLoad() {
        new Handler().postDelayed(() -> {
            List<String> moreData = getMoreData();
            mAdapter.addData(moreData);
            mRecyclerView.onStopLoad();
        }, 2000);

    }
```
⑥、自定以下拉刷新和加载更多
下拉刷新继承RefreshViewCreator实现相关功能即可
for example
```
public class BestMissRefreshCreator extends RefreshViewCreator {
    // 加载数据的ImageView
    private ImageView mRefreshIv;
    @Override
    public View getRefreshView(Context context, ViewGroup parent) {
        View refreshView = LayoutInflater.from(context).inflate(R.layout.layout__bestmiss_refresh_header_view, parent, false);
        mRefreshIv = refreshView.findViewById(R.id.img_progress);
        return refreshView;
    }

    @Override
    public void onPull(int currentDragHeight, int refreshViewHeight, int currentRefreshStatus) {
        if (currentRefreshStatus == LoadRefreshRecyclerView.LOAD_STATUS_PULL_DOWN_REFRESH) {
            mRefreshIv.setImageResource(R.drawable.list_view_pull);
        }
        if (currentRefreshStatus == LoadRefreshRecyclerView.LOAD_STATUS_LOOSEN_LOADING) {
            mRefreshIv.setImageResource(R.drawable.list_view_release);
        }
    }

    @Override
    public void onRefreshing() {
        mRefreshIv.setImageResource(R.drawable.load_more_anim);
        ((AnimationDrawable) mRefreshIv.getBackground()).start();
    }
    @Override
    public void onStopRefresh() {
        // 停止加载的时候清除动画
        mRefreshIv.setRotation(0);
        ((AnimationDrawable) mRefreshIv.getBackground()).stop();
        mRefreshIv.clearAnimation();
    }
}
```
- 加载更多继承LoadViewCreator即可
for example
```
public class LoadMoreCreator extends LoadViewCreator {
    // 加载数据的ImageView
    private TextView mLoadTv;
    private View mRefreshIv;

    @Override
    public View getLoadView(Context context, ViewGroup parent) {
        View refreshView = LayoutInflater.from(context).inflate(R.layout.layout_load_footer_view, parent, false);
        mLoadTv = (TextView) refreshView.findViewById(R.id.load_tv);
        mRefreshIv = refreshView.findViewById(R.id.refresh_iv);
        return refreshView;
    }

    @Override
    public void onPull(int currentDragHeight, int refreshViewHeight, int currentRefreshStatus) {
        if (currentRefreshStatus == LoadRefreshRecyclerView.LOAD_STATUS_PULL_DOWN_REFRESH) {
            mLoadTv.setText("上拉加载更多");
        }
        if (currentRefreshStatus == LoadRefreshRecyclerView.LOAD_STATUS_LOOSEN_LOADING) {
            mLoadTv.setText("松开加载更多");
        }
    }

    @Override
    public void onLoading() {
        mLoadTv.setVisibility(View.INVISIBLE);
        mRefreshIv.setVisibility(View.VISIBLE);

        // 加载的时候不断旋转
        RotateAnimation animation = new RotateAnimation(0, 720,
                Animation.RELATIVE_TO_SELF, 0.5f, Animation.RELATIVE_TO_SELF, 0.5f);
        animation.setRepeatCount(-1);
        animation.setDuration(1000);
        mRefreshIv.startAnimation(animation);
    }

    @Override
    public void onStopLoad() {
        // 停止加载的时候清除动画
        mRefreshIv.setRotation(0);
        mRefreshIv.clearAnimation();
        mLoadTv.setText("上拉加载更多");
        mLoadTv.setVisibility(View.VISIBLE);
        mRefreshIv.setVisibility(View.INVISIBLE);
    }


    @Override
    public void onFinishLoadData() {
       mLoadTv.setText("无更多数据");
    }
}
```
#### 四、Recyclerview实现多状态布局
##### 效果
![RecyclerView实现多状态布局](https://github.com/Peakmain/BasicUI/assets/26482737/62186a30-4c9e-456e-9378-4ed21a22a28c)

##### 使用
使用WarpRecyclerView(只能添加头部或尾部)、RefreshRecyclerView(下拉刷新)或者LoadRefreshRecyclerView（加载更多和下拉刷新）

①、自定义状态布局,一共四个属性
```
   <declare-styleable name="MultipleStatusView">
        <attr name="loadingView" format="reference" />
        <attr name="errorView" format="reference" />
        <attr name="emptyView" format="reference" />
        <attr name="noNetworkView" format="reference" />
    </declare-styleable>
```
for example
```
  <com.peakmain.ui.recyclerview.view.WrapRecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:emptyView="@layout/layout_empty_view"
        app:errorView="@layout/layout_error_view"
        app:noNetworkView="@layout/layout_network_view"
        app:loadingView="@layout/layout_loading_view"/>
```
注意:这里的emptyView、errorView、noNetworkView布局的根布局需要设置id,对应的id分别是:empty_retry_view、error_retry_view、no_network_retry_view
basicUI提供了默认的状态布局,可不设置自定义属性

②、无网络显示
```
mRecyclerView.showNoNetwork();
```

③、空布局
这里大家放在什么位置都可以，源码中会自动根据是否有数据进行显示或隐藏
```
mRecyclerView.showEmptyView();
```

④、显示loading和隐藏loading
```
  mRecyclerView.showLoading();
  mRecyclerView.hideLoading();
```

⑤、显示错误
```
 mRecyclerView.showError();
```

⑥、显示内容
```
mRecyclerView.showContentView();
```

⑦、设置emptyView、errorView、noNetworkView可以设置点击事件
```
mRecyclerView.setOnRetryClickListener(v -> ToastUtils.showShort("正在重新请求接口..."));
```

#### 五、Recyclerview的悬浮和分组
##### 效果
![LinearlayoutManager悬浮](https://github.com/Peakmain/BasicUI/assets/26482737/4ae1237c-99ad-43c0-80d8-236ce96a0cc5)
![LinearlayoutManager分组](https://github.com/Peakmain/BasicUI/assets/26482737/546a3ab4-3084-4e96-b941-8b6331505453)
![ItemTouchHelp实现删除和土拖拽](https://github.com/Peakmain/BasicUI/assets/26482737/5db10a1f-7fb0-4224-836b-e8f27fb8cad8)
![GridLayoutManager悬浮](https://github.com/Peakmain/BasicUI/assets/26482737/cf0b7384-24dd-44a8-8912-2a301ee3c505)
![GridLayoutManager分组](https://github.com/Peakmain/BasicUI/assets/26482737/2c9e8cb6-9b3d-46f3-b20e-54f12b0fda58)

##### 使用
①、LinearLayout分组
大家只需要适配器去继承BaseGroupRecyclerAdapter就可以了
一共有三个方法：构造方法，converHead，convert
  - 构造方法:主要设置头部布局和内容布局
  - converHead：主要设置分组标题数据
  - conver:设置内容数据

for example
```
public class GroupLinearAdapter extends BaseGroupRecyclerAdapter<GroupBean> {
    public GroupLinearAdapter(Context context, List<GroupBean> data) {
        super(context, data, R.layout.item_recycler_group, R.layout.item_group_head);
    }

    @Override
    protected void convertHead(ViewHolder holder, GroupBean item) {
        holder.setText(R.id.tv_index, item.header);
    }

    @Override
    public void convert(ViewHolder holder, GroupBean item) {
        ImageView imageView = holder.getView(R.id.iv_image);
        ImageLoader.getInstance().displayImage(mContext, item.getUrl(), imageView, 0);
    }
}
```
②、GridLayoutManager实现分组：
大家只需要继承BaseGridGroupRecyclerAdapter就可以了
只有两个方法：构造方法和convert，主要作用就不阐述了
example:
```
public class GroupGridAdapter extends BaseGridGroupRecyclerAdapter<GroupBean> {
    public GroupGridAdapter(Context context, List<GroupBean> data) {
        super(context, data, R.layout.item_recycler_group);
    }

    @Override
    public void convert(ViewHolder holder, GroupBean item) {
        ImageView imageView = holder.getView(R.id.iv_image);
        ImageLoader.getInstance().displayImage(mContext, item.getUrl(), imageView, 0);
    }
}
```
③、 LinearLayoutManager实现悬浮效果
大家只需要继承BaseSuspenisonItemDecoration,实现其中的getTopText，如果大家需要设置样式还需要在其中设置Builder去继承BaseSuspenisonItemDecoration.Builder，使用还是很简单的
注意适配器需要调用这个方法:保证标题单独占一行
```
 mGroupAdapter.adjustSpanSize(mRecyclerView);
```
example:
```
public class SuspenisonItemDecoration extends BaseSuspenisonItemDecoration<GroupBean> {


    public SuspenisonItemDecoration(Context context, List<GroupBean> data) {
        super(context, data);
    }

    public SuspenisonItemDecoration(BaseSuspenisonItemDecoration.Builder builder) {
        super(builder);
    }

    @Override
    public String getTopText(List<GroupBean> data, int position) {
        return data.get(position).getTime();
    }
    public static class Builder extends BaseSuspenisonItemDecoration.Builder<Builder,GroupBean> {
        public Builder(Context context, List<GroupBean> data) {
            super(context, data);
        }

        @Override
        public BaseSuspenisonItemDecoration create() {
            return new SuspenisonItemDecoration(this);
        }
    }
}
```
随后在activity中recycleview添加分割线即可，两种方式
```
  //第一种方式：调用build方法去设置一些参数
       BaseSuspenisonItemDecoration itemDecoration = new SuspenisonItemDecoration
                .Builder(this, mGroupBeans)
                .setTextCenter(true).create();
//第二种方式：直接new
        SuspenisonItemDecoration suspenisonItemDecoration = new SuspenisonItemDecoration(this, mGroupBeans);
        mRecyclerView.addItemDecoration(itemDecoration);
```
目前设置的参数有：
1.设置背景颜色 
2.设置文字到左边的距离 
3.设置文字到底部的距离 
4.设置文字到顶边的距离 
5.置顶距离文字的高度 默认是30 
6.两个置顶模块之间的距离，默认是10 
7.设置文字的大小
8.设置文字的颜色
9.设置文字是否居中

④、GridLayoutManage实现悬浮
首先大家需要进行分组，分组方法使用刚才我介绍的GridlayoutManager中的分组,随后大家和刚才LinearLayoutManger悬浮使用方式一样即可,勿忘调用adjustSpanSize方法


#### 六、ItemTouchHelper实现拖拽和删除
##### 效果
![ItemTouchHelp实现删除和土拖拽.gif](https://github.com/Peakmain/BasicUI/blob/androidx/img-preview/ItemTouchHelp实现删除和土拖拽.gif)&emsp;
##### 使用
大家只需要继承BaseItemTouchHelper就可以了，只需要就参数传进去就好
 for example
```
public class GridItemTouchHelper extends BaseItemTouchHelper<GroupBean> {


    public GridItemTouchHelper(RecyclerView.Adapter adapter, List<GroupBean> data) {
        super(adapter, data);
    }
}
```
使用很简单
```
   GridItemTouchHelper itemTouchHelper = new GridItemTouchHelper(mGroupAdapter, mGroupBeans);
        itemTouchHelper.attachToRecyclerView(mRecyclerView);

        mGroupAdapter.adjustSpanSize(mRecyclerView);
        //获取更新后的数据
        itemTouchHelper.setOnDataUpdatedListener(datas -> {
            for (GroupBean data : datas) {
                Log.e(BuildConfig.TAG, data.isHeader ? "head" : data.getUrl());
            }
        }).setGridDragFlags(ItemTouchHelper.UP);
```
一共有以下几个方法可以调用
1. attachToRecyclerView需要将itemTouchHelper和recycleview进行绑定
2. setOnDataUpdatedListener可以获取到拖拽和删除后的数据 
3. setGridDragFlags：设置GridLayoutManager 的拖拽flags，默认是 ItemTouchHelper.LEFT | ItemTouchHelper.RIGHT | ItemTouchHelper.UP | ItemTouchHelper.DOWN
4. setLinearDragFlags：设置LinearLayoutManager 的拖拽flags，默认是 ItemTouchHelper.LEFT  | ItemTouchHelper.UP | ItemTouchHelper.DOWN;
5. setSwipeFlags：设置滑动删除的flags：默认是 ItemTouchHelper.LEFT  | ItemTouchHelper.RIGHT;
6. 设置数据：setDatas