##Android自定义控件系列——自定义开关
### 1-1 效果图
<font size=4 color=red>项目源码 ————> </font><a href="https://github.com/zhaolongs/CommonViewApplication/tree/master/app/src/main/java/com/example/androidlongs/popwindowapplication/path/base9">点击查看详情</a>
### 1-2 效果图
<br>
![](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/switch/custom_view_switch_button.gif?raw=true)
<br>
### 1-3 功能
* 可自定义设置开关的大小 
* 可自定义设置开关的开始或者关闭状态
* 可自定义设置开关的打开与关闭时背景颜色
* 可自定义设置开关的滑块颜色
* 可自定义设置滑块滑动的速度 

<hr>

###2 核心
#### 2-1 绘制开关圆角矩形背景 
<font size=3>
```
    //绘制背景
    private void defaulDrawBackgroundFunction(Canvas canvas, int color) {
        //设置背景绘制样式
        mSwitchButtonMainPaint.setStyle(Paint.Style.FILL);
        mSwitchButtonMainPaint.setColor(color);
        //绘制矩形背景
        //参数一 矩形背景限定
        //参数二 参数三 矩形圆角大小限定
        //参数四 画笔
        canvas.drawRoundRect(mSwitchButtonBackGroundRectF, mSwitchButtonSlideRadius, mSwitchButtonSlideRadius, mSwitchButtonMainPaint);
    }
```
</font>

#### 2-2 绘制开关圆角滑块 
<font size=3>
```
       //绘制圆环
    private void defaulDrawSlide(Canvas canvas, float i) {
        defaulDrawSlide(canvas, i, +1);
    }

    //参数一 画布
    //参数二 i 水平方向的平移比率
    //参数三 flag 为正，则向正方向移动，
    //      flag 为负，则向反方向移动
    private void defaulDrawSlide(Canvas canvas, float i, float flag) {
        //设置圆环画笔样式
        mSwitchButtonMainPaint.setStyle(Paint.Style.STROKE);
        mSwitchButtonMainPaint.setColor(mSwitchButtonSlideColor);
        mSwitchButtonMainPaint.setStrokeWidth(mSwitchButtonSlideWidth);
        //动态移动
        if (flag > 0) {
            canvas.translate((mSwitchButtonBackGroundRectF.width() - mSwitchButtonBackGroundRectF.height()) * (i), 0);

        } else {
            canvas.translate((mSwitchButtonBackGroundRectF.width() - mSwitchButtonBackGroundRectF.height()) * (1 - i), 0);
        }
        //绘制圆环
        canvas.drawCircle(-mSwitchButtonSlideRadius, 0, (mSwitchButtonBackGroundRectF.height() - mSwitchButtonSlideWidth) / 2, mSwitchButtonMainPaint);
    }

   
```
</font>

#### 2-3 点击开关有效区域设置
##### 2-3-1 开关有效点击区域范围限定

<font size=3>
```

    //点击范围
    private Region mSwitchButtonRightRegion;
    private Region mSwitchButtonLeftRegion;

    //开关点击区域控制
    mSwitchButtonLeftRegion = new Region();
    mSwitchButtonRightRegion = new Region();
    
    
    //设置点击有效区域
    mSwitchButtonLeftRegion.set(-2 * mSwitchButtonSlideRadius, -mSwitchButtonSlideRadius, 0, mSwitchButtonSlideRadius);
    mSwitchButtonRightRegion.set(0, -mSwitchButtonSlideRadius, 2 * mSwitchButtonSlideRadius, mSwitchButtonSlideRadius);


```
</font>

##### 2-3-2 点击获取物理坐标转换问题
<font size=3>在这里，我们将画布进行了平移操作，当通touch方法中获得到点击的坐标时，与画布上的坐标不相符，我们需要进行逆转操作 </font>
<font size=3>
```
	@Override
    public boolean onTouchEvent(MotionEvent event) {
        switch (event.getActionMasked()) {
            case MotionEvent.ACTION_DOWN:
                mDownx = event.getX();
                mDowny = event.getY();
              }
     }
     
     
     
```

绘制的时候 

```android
        ... ...
        
        //变换手指按下坐标
        float[] downPoint = new float[] {mDownx, mDowny};
        Matrix matrix = new Matrix();
        canvas.getMatrix().invert(matrix);
        matrix.mapPoints(downPoint);

        int x = (int) downPoint[0];
        int y = (int) downPoint[1];

        //点按有效区域
        if (mSwitchButtonLeftRegion.contains(x, y) || mSwitchButtonRightRegion.contains(x, y)) {
           			...		...		...
           }

        ... ...
```

</font>


##### 2-3-3 测量相关问题
<font size=3>
```android
@Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {

        super.onMeasure(widthMeasureSpec, heightMeasureSpec);


        //上下左右 内边距
        int left = getPaddingLeft();
        int bottom = getPaddingBottom();
        int top = getPaddingTop();
        int right = getPaddingRight();

        //定义默认宽
        int defaulWidth = mSwitchButtonSlideRadius * 5 + left + right;
        //定义默认高
        int defaulHeight = mSwitchButtonSlideRadius * 3 + top + bottom;

        LogUtils.v("v defaul width " + defaulWidth + "  " + defaulHeight);
        /**
         * MeasureSpec封装了父布局传递给子布局的布局要求，每个MeasureSpec代表了一组宽度和高度的要求
         * MeasureSpec由size和mode组成。
         * 三种Mode：
         * 1.UNSPECIFIED
         * 父不没有对子施加任何约束，子可以是任意大小（也就是未指定）
         * (UNSPECIFIED在源码中的处理和EXACTLY一样。当View的宽高值设置为0的时候或者没有设置宽高时，模式为UNSPECIFIED
         * 2.EXACTLY
         * 父决定子的确切大小，子被限定在给定的边界里，忽略本身想要的大小。
         * (当设置width或height为match_parent时，模式为EXACTLY，因为子view会占据剩余容器的空间，所以它大小是确定的)
         * 3.AT_MOST
         * 子最大可以达到的指定大小
         * (当设置为wrap_content时，模式为AT_MOST, 表示子view的大小最多是多少，这样子view会根据这个上限来设置自己的尺寸)
         *
         * MeasureSpecs使用了二进制去减少对象的分配。
         */
        //宽度
        int widthModel = MeasureSpec.getMode(widthMeasureSpec);
        if (widthModel == MeasureSpec.AT_MOST) {
            LogUtils.e(" width model is at_most");
        } else if (widthModel == MeasureSpec.EXACTLY) {
            LogUtils.e("width model is exactly ");
            defaulWidth = MeasureSpec.getSize(widthMeasureSpec);
        } else {
            LogUtils.e("width model is UNSPECIFIED");
        }

        //高度
        int heightModel = MeasureSpec.getMode(heightMeasureSpec);
        if (heightModel == MeasureSpec.AT_MOST) {
            LogUtils.e("height model  at_most ");
        } else if (heightModel == MeasureSpec.EXACTLY) {
            LogUtils.e("height model is  exatly ");
            defaulHeight = MeasureSpec.getSize(heightMeasureSpec);
        } else {
            LogUtils.e("height model is UNSPECIFIED  ");
        }
        //设置
        setMeasuredDimension(defaulWidth, defaulHeight);
    }


```

</font>

