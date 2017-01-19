##Android自定义控件系列——自定义开关
### 1 效果图
<br>
![]();
<br>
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


