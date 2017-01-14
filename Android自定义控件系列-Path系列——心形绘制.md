welcome
### 1 Path综述篇
<a href="https://github.com/zhaolongs/CommonViewApplication/wiki/Android%E8%87%AA%E5%AE%9A%E4%B9%89%E6%8E%A7%E4%BB%B6%E7%B3%BB%E5%88%97-Path%E7%BB%BC%E8%BF%B0">点击查看详情</a>
### 2 Path绘制二阶曲线 ——创建一个心形
<font size=2>效果图</font><font size=1.8>（path 图20-1），（path 图20-2）</font>
<font size=3>
```java
//数据点
private PointF A, B, C, D;
//控制点
private PointF C1, C2, C3, C4, C5, C6, C7, C8;

//初始化数据点与控制点
A = new PointF(0, -35);
B = new PointF(150, 0);
C = new PointF(0, 150);
D = new PointF(-150, 0);

C1 = new PointF(70, -150);
C2 = new PointF(150, -70);

C3 = new PointF(150, 75);
C4 = new PointF(75, 130);

C5 = new PointF(-75, 130);
C6 = new PointF(-150, 70);

C7 = new PointF(-150, -70);
C8 = new PointF(-70, -150);


//绘制 
	@Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);

        canvas.translate(centerX,centerY);

        Path path = new Path();

        path.moveTo(A.x,A.y);

        //第一象限
        path.cubicTo(C1.x,C1.y,C2.x,C2.y,B.x,B.y);
        //第二象限
        path.cubicTo(C3.x,C3.y,C4.x,C4.y,C.x,C.y);
        //第三象限
        path.cubicTo(C5.x,C5.y,C6.x,C6.y,D.x,D.y);
        //第四象限
        path.cubicTo(C7.x,C7.y,C8.x,C8.y,A.x,A.y);

        path.close();

        //绘制曲线
        canvas.drawPath(path, mPaint);
    }
```
</font>
<font size=2>也就是说 只要我们能灵活的控制 控制点与数据点，就可以创造出意想不到的效果</font>



