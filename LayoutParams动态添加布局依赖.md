#### 问题
- 自定义RelativeLayout布局时候，添加子View如何限制它们之间布局依赖关系，例如子ViewA如何在子ViewB的右边。在xml中可以通过android:layout_toRightOf=""来限制布局依赖关系。那么动态添加View时候应该怎么做呢？
- **目的**：这次讨论的是如何在自定义RelativeLayout中添加各种子View之间的依赖关系。
#### 介绍
1. LayoutParams是参与Measure宽高的重要因素之一。
2. Viewgroup布局的依赖关系，都可以通过LayoutParams进行动态设置。
- 看LinearLayout的LayoutParams可以动态设置gravity的属性
```
public static class LayoutParams extends ViewGroup.MarginLayoutParams {

        @ViewDebug.ExportedProperty(category = "layout")
        public float weight;

        @ViewDebug.ExportedProperty(category = "layout", mapping = {
            @ViewDebug.IntToString(from =  -1,                       to = "NONE"),
            @ViewDebug.IntToString(from = Gravity.NO_GRAVITY,        to = "NONE"),
            @ViewDebug.IntToString(from = Gravity.TOP,               to = "TOP"),
            @ViewDebug.IntToString(from = Gravity.BOTTOM,            to = "BOTTOM"),
            @ViewDebug.IntToString(from = Gravity.LEFT,              to = "LEFT"),
            @ViewDebug.IntToString(from = Gravity.RIGHT,             to = "RIGHT"),
            @ViewDebug.IntToString(from = Gravity.START,             to = "START"),
            @ViewDebug.IntToString(from = Gravity.END,               to = "END"),
            @ViewDebug.IntToString(from = Gravity.CENTER_VERTICAL,   to = "CENTER_VERTICAL"),
            @ViewDebug.IntToString(from = Gravity.FILL_VERTICAL,     to = "FILL_VERTICAL"),
            @ViewDebug.IntToString(from = Gravity.CENTER_HORIZONTAL, to = "CENTER_HORIZONTAL"),
            @ViewDebug.IntToString(from = Gravity.FILL_HORIZONTAL,   to = "FILL_HORIZONTAL"),
            @ViewDebug.IntToString(from = Gravity.CENTER,            to = "CENTER"),
            @ViewDebug.IntToString(from = Gravity.FILL,              to = "FILL")
        })
        public int gravity = -1;
```

- 再来对比下RelativeLayout的LayoutParam，比较相对布局与线性布局属性上差距是很大的。
```
public static class LayoutParams extends ViewGroup.MarginLayoutParams {
        @ViewDebug.ExportedProperty(category = "layout", resolveId = true, indexMapping = {
            @ViewDebug.IntToString(from = ABOVE,               to = "above"),
            @ViewDebug.IntToString(from = ALIGN_BASELINE,      to = "alignBaseline"),
            @ViewDebug.IntToString(from = ALIGN_BOTTOM,        to = "alignBottom"),
            @ViewDebug.IntToString(from = ALIGN_LEFT,          to = "alignLeft"),
            @ViewDebug.IntToString(from = ALIGN_PARENT_BOTTOM, to = "alignParentBottom"),
            @ViewDebug.IntToString(from = ALIGN_PARENT_LEFT,   to = "alignParentLeft"),
            @ViewDebug.IntToString(from = ALIGN_PARENT_RIGHT,  to = "alignParentRight"),
            @ViewDebug.IntToString(from = ALIGN_PARENT_TOP,    to = "alignParentTop"),
            @ViewDebug.IntToString(from = ALIGN_RIGHT,         to = "alignRight"),
            @ViewDebug.IntToString(from = ALIGN_TOP,           to = "alignTop"),
            @ViewDebug.IntToString(from = BELOW,               to = "below"),
            @ViewDebug.IntToString(from = CENTER_HORIZONTAL,   to = "centerHorizontal"),
            @ViewDebug.IntToString(from = CENTER_IN_PARENT,    to = "center"),
            @ViewDebug.IntToString(from = CENTER_VERTICAL,     to = "centerVertical"),
            @ViewDebug.IntToString(from = LEFT_OF,             to = "leftOf"),
            @ViewDebug.IntToString(from = RIGHT_OF,            to = "rightOf"),
            @ViewDebug.IntToString(from = ALIGN_START,         to = "alignStart"),
            @ViewDebug.IntToString(from = ALIGN_END,           to = "alignEnd"),
            @ViewDebug.IntToString(from = ALIGN_PARENT_START,  to = "alignParentStart"),
            @ViewDebug.IntToString(from = ALIGN_PARENT_END,    to = "alignParentEnd"),
            @ViewDebug.IntToString(from = START_OF,            to = "startOf"),
            @ViewDebug.IntToString(from = END_OF,              to = "endOf")
        }, mapping = {
            @ViewDebug.IntToString(from = TRUE, to = "true"),
            @ViewDebug.IntToString(from = 0,    to = "false/NO_ID")
        })
```

#### 使用介绍
##### 定义需要动态添加子view的id
1. 创建命名为self_view的Resource文件，定义view的id
```
<resources>
    <item name="label_left" type="id"></item>
    <item name="label_right" type="id"></item>
</resources>
```
##### 设置子View的属性值
1. 在values-styles.xml文件下定义子View的属性（这里以TextView属性为例）。因为个人比较懒惰，这部分也可以new TextView后动态设置。
```
    <!--定义TextView的样式-->
    <style name="MagiclItemLabel">
        <item name="android:textSize">12sp</item>
        <item name="android:gravity">center</item>
        <item name="android:textColor">@color/white_alpha50</item>
        <item name="android:minWidth">36dp</item>
    </style>
```
##### 定义布局的样式(styleable)
1. 在value下，创建一个命名为def_styles.xml的文件，这个文件单独存放自定义布局中自定义属性值。和上面不同的是：上面的是引用android已有的属性之，下面定义的==自定义布局==的属性值，即是android不存在的属性值。
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!--自定义布局的属性值 -->
    <declare-styleable name="MagicRelative">
        <attr name="_lsbShowLeftLabel" format="boolean"/>
        <attr name="_lsbShowRightLabel" format="boolean"/>
        <attr name="_lsbShowLeftText" format="string"/>
        <attr name="_lsbShowRightText" format="string"/>
    </declare-styleable>
</resources>
```
##### 自定义根布局
1. 这里需要特别注意的是addRule的使用，推荐看[addRule讲解](https://blog.csdn.net/yegucheng2618/article/details/39052427)。

2. 可以通过设置OnSeekBarChangeListener监听回调，改变右边显示的字体。
```
/**
 * 自定义布局之动态添加子View
 * Created by Magic
 * on 2018/10/23.
 */
public class MagicRelative extends RelativeLayout implements SeekBar.OnSeekBarChangeListener{
    private TextView textLeft;
    private TextView textRight;
    private SeekBar seekBar;
    private SeekBar.OnSeekBarChangeListener listener;//用于监听SeekBar回调

    public MagicRelative(Context context) {
        super(context);
        init(context,null);
    }

    public MagicRelative(Context context, AttributeSet attrs) {
        super(context, attrs);
        init(context,attrs);
    }

    public MagicRelative(Context context, AttributeSet attrs, int defStyleAttr) {
        //defStyleAttr是接受style文件下的自定义的样式
        super(context, attrs, defStyleAttr);
        init(context,attrs);
    }

    private void init(Context context, AttributeSet attrs){
//        LinearLayout linearLayout = new LinearLayout(context);
//        LinearLayout.LayoutParams params1 = new LinearLayout.LayoutParams(LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
//        params1.gravity = Gravity.CENTER;
//        addView(linearLayout,params1);

        TypedArray a = context.obtainStyledAttributes(attrs, R.styleable.MagicRelative);

        boolean isShowLeft;
        boolean isShowRight;
        String leftName = null;
        String rightName = null;

        try{
            isShowLeft = a.getBoolean(R.styleable.MagicRelative__lsbShowLeftLabel,false);//自定义布局属性，用来判断是否加载左边的TextView
            isShowRight = a.getBoolean(R.styleable.MagicRelative__lsbShowRightLabel,false);//自定义布局属性，用来判断是否加载右边的TextView
            leftName = a.getString(R.styleable.MagicRelative__lsbShowLeftText);
            rightName = a.getString(R.styleable.MagicRelative__lsbShowRightText);
        }finally {
            a.recycle();
        }
        if(isShowLeft){
            textLeft = new TextView(new ContextThemeWrapper(context,R.style.MagiclItemLabel),null,R.style.MagiclItemLabel);
            textLeft.setId(R.id.label_left);//引用resource定义的资源文件id
            textLeft.setGravity(Gravity.CENTER_VERTICAL | Gravity.LEFT);//设置垂直居中和居左
            textLeft.setPadding(4,0,0,0);
            if(!TextUtils.isEmpty(leftName)) textLeft.setText(leftName);
            RelativeLayout.LayoutParams ps = new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.WRAP_CONTENT,RelativeLayout.LayoutParams.WRAP_CONTENT);
            ps.addRule(ALIGN_PARENT_LEFT);//Rule that aligns the child's left edge with its RelativeLayout parent's left edge.
            ps.addRule(CENTER_VERTICAL);//Rule that centers the child vertically with respect to the bounds of its RelativeLayout parent.
            addView(textLeft,ps);//添加View
        }

        if(isShowRight){
            textRight = new TextView(new ContextThemeWrapper(context,R.style.MagiclItemLabel),null,R.style.MagiclItemLabel);
            textRight.setId(R.id.label_right);
            textRight.setGravity(Gravity.CENTER_VERTICAL | Gravity.RIGHT);
            textRight.setPadding(0,0,4,0);
            if(!TextUtils.isEmpty(rightName))textRight.setText(rightName);
            RelativeLayout.LayoutParams params = new RelativeLayout.LayoutParams(LayoutParams.WRAP_CONTENT,LayoutParams.WRAP_CONTENT);
            params.addRule(ALIGN_PARENT_RIGHT);
            params.addRule(CENTER_VERTICAL);
            addView(textRight,params);
        }

        seekBar = new SeekBar(context);
        seekBar.setMax(100);
        seekBar.setProgress(0);
        seekBar.setFocusable(true);
        seekBar.setOnSeekBarChangeListener(this);
        RelativeLayout.LayoutParams psBar = new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, LayoutParams.WRAP_CONTENT);
        psBar.addRule(CENTER_VERTICAL);
        if(leftName != null){
            psBar.addRule(RIGHT_OF,R.id.label_left);//等同于android:layout_toRightOf="@id/label_left"
        }
        if(rightName != null){
            psBar.addRule(LEFT_OF,R.id.label_right);//等同于android:layout_toLeftOf="@id/label_right"
        }
        addView(seekBar,psBar);
    }

    @Override
    public void onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) {
        if(listener != null)listener.onProgressChanged(seekBar,progress,fromUser);
    }

    @Override
    public void onStartTrackingTouch(SeekBar seekBar) {
        if(listener != null)listener.onStartTrackingTouch(seekBar);
    }

    @Override
    public void onStopTrackingTouch(SeekBar seekBar) {
        if(listener != null)listener.onStopTrackingTouch(seekBar);
    }

    public void setListener(SeekBar.OnSeekBarChangeListener listener) {
        this.listener = listener;
    }

    public void setTextRight(String rightName){
        textRight.setText("rightName");
    }
}

```

##### xml布局中引用
1. 引用自定义的布局
```
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        
        <cn.bili.linsixu.gestureview.view.MagicRelative
            android:layout_width="match_parent"
            android:layout_height="120dp"
            app:_lsbShowLeftLabel="true"
            app:_lsbShowRightLabel="true"
            app:_lsbShowLeftText="@string/text_left_name"
            app:_lsbShowRightText="@string/text_right_name">
        </cn.bili.linsixu.gestureview.view.MagicRelative>

</FrameLayout>
```

#### 最终的效果图



#### 总结
自定义布局没有想象中那么难，只要理解了LayoutParams的作用后，将简单的几个控件组合起来，也可以是一个简单的自定义布局。


