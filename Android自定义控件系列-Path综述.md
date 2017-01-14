welcome

## Path 
* 中文 释义为路径 
* 然而它在自定义控件中却有着神一样的着色，这个神，是创造神奇效果的意思

### 1 Path 的创建
```
Path path = new Path();
```
<hr >
### 2 Path绘制单纯的直线
<hr>
#### 2-1 从默认开始
<font size=3>
```java
Path path = new Path();
//操作一
path.lineTo(100,100);

//操作二
path.lineTo(200,400);

canvas.drawPath(path,mPaint);
```
</font>

*  <font size=3 color=red>操作一</font> <font size=2>这样将要绘制一个起点为（0，0），终点为（100，100）的直线，Path刚刚创建，没有做任何操作，所以默认的起点在（0，0）点  (path 图1)</font>
*  <font size=3 color=red>操作二</font> <font size=2> 这样要绘制一个起点为（100，100），终点为（200，400）的直线，因为在操作一的基础上，已经将Path的切点移动到了（100，100）点处，所以在此基础上再进行操作的起点就是点（100，100）(path 图2)；</font>
*  <font size=2>假设刚刚开始的时候，我们就直接想绘制起始点 为（100，100），终点为（200，200）的一直线,我们可以使用moveTo(x,y)方法，moveTo方法只改变下次绘制的开始起点 (path 图3)。</font>

<font size=3>
```java
Path path = new Path ();
//移动绘制起始点
path.moveTo(100,100);
path.lineTo(200,200);

canvas.drawPath(path,mPaint);

```
</font>
* 图集 <br>

![path 图1](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE1.png?raw=true )
<br>
![path 图2](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE2.png?raw=true)
<br>
![path 图3](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE3.png?raw=true)

<hr>  

#### 2-2 重置最后一个点的操作
<font size=2>可以理解为撤销最后一个点</font><font size=1.5 color=blue> (path 图4)</font>
<font size=3>
```java
Path path = new Path ();
//默认从 （0，0）点开始
path.lienTo(100,100);
path.lienTo(200,300);

//重置最后一个点
path.setLastPoint(200,100);

canvas.drawPath(path,mPaint);

```
</font>

![path 图4](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE4.png?raw=true)
<hr>
#### 2-3 闭合曲线 close 
* <font size=2>如果 我们这样写 </font><font size=3>

```android
Path path = new Path();

//操作一
path.lineTo(200,200);
//操作二
path.lineTo(200,0);

//绘制
canvas.drawPath(path,mPaint);

```
</font><font size=2>我们会得到如</font> <font size=1.8>（ path 图5 ）</font><font size=2>所示效果</font>
![path 图5](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE5.png?raw=true)
<font size=2>
* 如果 我们在结尾再加上结束标识，那么path将会形成一个闭合的图形如</font><font size=1.8>（path 图6）</font><font size=3>

```android
Path path = new Path();

//操作一
path.lineTo(200,200);
//操作二
path.lineTo(200,0);
//闭合
path.close();
//绘制
canvas.drawPath(path,mPaint);

```
</font>

![path 图6](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE6.png?raw=true)

<hr>
### 3 Path绘制基本图形
<hr>
#### 3-1 Path绘制矩形 
<font size=3>
* 基本操作方法 (顺时针)</font><font size=1.8>（path 图 7 ）</font>

<font size=3>
```android
//将坐标原点移动到中间
canvas.translate(mWidth/2,mHeight/2);
//
Path path = new Path();
//添加一个矩形 
path.addRect(-100,-100,100,100,Path.Direction.CW);
//绘制 
canvas.drawPath(path,mPaint);

```
</font>
![path 图7](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE7.png?raw=true)
<font size=3>
* 基本操作方法 （逆时针) </font><font size=1.8>（path 图 8 ）</font>
<font size=3>
```android
//将坐标原点移动到中间
canvas.translate(mWidth/2,mHeight/2);
//
Path path = new Path();
//添加一个矩形 
path.addRect(-100,-100,100,100,Path.Direction.CWW);
//绘制 
canvas.drawPath(path,mPaint);
```
![path 图8](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE8.png?raw=true)
</font><font size=2>
上述两种方式绘制的效果图都是一样的

* 不同之处是，绘制图形时，在内存中是以点的位置来保存图形的，所以，
* 如果设置的是顺时针来绘制 图形，那么将会保存点的顺序 为 A -> B -> C ->D 也就是说这时候 最后一个点为D点
* 如果设置的是逆时针来绘制 图形，那么将会保存点的顺序 为 A -> D -> C ->B 也就是说这时候 最后一个点为B点

当我们分别用setLastPoint方法来重制最后一个点的绘制时，我们将回得到不同的效果
</font>
<font size=3>
* 顺时针绘制 </font><font size=1.8>（重制最后一个点  path 图9）</font>
<font size=3>
```java
canvas.translate(mWidth/2,mHeight/2);

Path path = new Path();
//添加矩形 顺时针
path.addRect(-200,-200,200,200,Path.Direction.CW);
//重制最后一个点的坐标
path.setLastPoint(100,-100);
//绘制
canvas.drawPath(path,mPaint);
```

![path 图9](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE9.png?raw=true)
</font><font size=3>

* 逆时针绘制 </font><font size=1.8>（重制最后一个点  path 图10）</font>

<font size=3>

```java
canvas.translate(mWidth/2,mHeight/2);

Path path = new Path();
//添加矩形 顺时针
path.addRect(-200,-200,200,200,Path.Direction.CWW);
//重制最后一个点的坐标
path.setLastPoint(100,100);
//绘制
canvas.drawPath(path,mPaint);
```
</font>
![path 图10](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE10.png?raw=true)

<hr>
#### 3-2 Path绘制圆形
<font size=1.8>(path 图11)</font><font size=3>
```android
canvas.translate(mWidth/2,mHeight/2);
Path path = new Path();

//参数一 圆心x轴坐标
//参数二 圆心y轴坐标、
//参数三 半径 
path.addCircle(0,0,100,Path.Direction.CW);

canvas.drawPath(path,mPaint);
``` 
</font>
![path 图11](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE11.png?raw=true)


<hr>
#### 3-3 Path绘制椭圆圆形
<font size=1.8>(path 图12)</font>
<font size=3>
```android
canvas.translate(mWidth/2,mHeight/2);
Path path = new Path();


path.addOval(new RectF(-200,-100,200,100),Path.Direction.CW);

canvas.drawPath(path,mPaint);
``` 
</font><font size=2>
* 其中RectF对应的是椭圆的外切矩形
</font>
![path 图12](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE12.png?raw=true)


<hr>
#### 3-4 Path绘制圆弧形
##### 3-4-1 addArc方法
<font size=1.8>(path 图13)</font><font size=2> 中红色的圆弧
</font><font size=3>
```android
canvas.translate(mWidth/2,mHeight/2);
Path path = new Path();

//参数一 椭圆内切矩形大小
//参数二 圆弧的起始位置 
//参数三 圆弧的结束位置 
path.addArc(new RectF(-200,-100,200,100),0,45);

canvas.drawPath(path,mPaint);
``` 
* 其中RectF对应的是椭圆的外切矩形 </font>
<br>
![path 图13](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE13.png?raw=true)


<hr>
##### 3-4-2 arcTo方法
* <font size=2>与addArc方法的效果一至</font><font size=1.8>
(path 图13) </font><font size=2>中红色的圆弧</font><font size=3>

```android
canvas.translate(mWidth/2,mheight/2);

Path path = new Path();
path.arcTo(new RectF(-200,-100,200,100),0,45);

canvas.drawPath(path,mPaint);

```
</font><font size=2>
* 与addArc方法不同的是，在使用之前，可以保留之前操作留下的路径的连续性
如 使用arcTo方法前，先操作path移动，圆弧的起点和上次最后一个坐标点不相同，就连接两个点</font><font size=1.8>(path 图14)</font><font size=2 中红色的路径</font><font size=3>

```android
canvas.translate(mWidth/2,mheight/2);

Path path = new Path();
//移动起点到(0,0)点
path.moveTo(0,0);
path.lineTo(100,100);

path.arcTo(new RectF(-200,-100,200,100),0,45);

canvas.drawPath(path,mPaint);
```

![path 图14](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE14.png?raw=true)
</font><font size=2>
当然 arcto也有一个重构方法，比上述多一个boolean参数类型，当为true时，效果与addArc相同（圆弧的起点和上次最后一个坐标点不相同，不连接两个点），为false时，起到连续性（圆弧的起点和上次最后一个坐标点不相同，连接两个点）

* 使用 addArc方法做相同的操作 得</font><font size=1.8> (path 图15)</font><font size=2> 中红色的路径</font><font size=3>

```android
canvas.translate(mWidth/2,mheight/2);

Path path = new Path();
//移动起点到(0,0)点
path.moveTo(0,0);
path.lineTo(100,100);

path.addArc(new RectF(-200,-100,200,100),0,45);

canvas.drawPath(path,mPaint);
```
</font>
<hr>
![path 图15](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE15.png?raw=true)


#### 3-5 Path绘制圆角矩形
##### 3-5-1 方式一
<font size=1.8>
(path 图16)</font><font size=3> 中

```android
canvas.translate(mWidth/2,mheight/2);

Path path = new Path();
//参数一 矩形
//参数二 圆角x轴方向大小
//参数三 圆角y轴方向大小 
//参数四 顺时针
path.addRoundRect(new RectF(-200,-100,200,100),10,10,Path.Dirction.CW);

canvas.drawPath(path,mPaint);
```
</font>
![path 图16](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE16.png?raw=true)



##### 3-5-2 方式二
<font size=3>
```android
canvas.translate(mWidth/2,mheight/2);

Path path = new Path();
//参数一 矩形
//参数二 四个角分别 对就的 圆角x轴方向大小与y轴方向大小 
//参数三 顺时针
path.addRoundRect(new RectF(-200,-100,200,100),new float[]{10,10,12,12,14,14,20,20},Path.Dirction.CW);

canvas.drawPath(path,mPaint);
```
</font>
<hr>
#### 3-6 Path 结合 Path 
<font size=2>也就是将两条path 进行合并 </font><font size=1.8>
(path 图17) </font>中<font size=3>

```android
canvas.translate(mWidth/2,mheight/2);

Path path1 = new Path();
//向path1中添加一个圆
path1.addCircle(0,0,100,Direction.CW);

Path path2 = new Path();
//path2 添加一条直线
path2.lineTo(100,100);

//将path1添加到path2中
path2.addPath(path1);
//绘制 path2
canvas.drawPath(path2,mPaint)
```
</font>
![path 图17](https://github.com/zhaolongs/CommonViewApplication/blob/master/picture/path/base/path-%E5%9B%BE17.png?raw=true)


### 3 Path绘制贝赛尔曲线
#### 3-1 贝赛尔曲线分类
* <font size=2> 一阶曲线，可以理解为直线，没有控制点，只有数据点
* 二阶曲线，可以理解为双曲线，有两个数据点，一个控制点
* 三阶曲线，有两个数据点，两个控制点
* 多阶曲线，有两个数据点，多个控制点</font>

#### 3-2 Path绘制一阶曲线
参考Path绘制直线
#### 3-3 Path绘制二阶曲线
<font size=2>
两个数据点是控制贝塞尔曲线开始和结束的位置，比较容易理解，而控制点则是控制贝塞尔的弯曲状态</font>
<font size=3>
```android
canvas.tralate(mWidth/2,mHeigth/2);
//创建路径
Path path = new Path()
//起始点 A
int startX=-200;
int startY=100;
//终点 B
int endX = 200;
int endY =100;
//控制点
int controlX=0;
int controlY=-200;
//创建二阶曲线
path.moveTo(startX,startY);
path.quadTo(controlX,controlY,endX,endY);
//绘制
canvas.drawPath(path,mPaint);
```
</font>
<font size=2> 上述绘制了一条二阶曲线，效果如图</font><font size=1.8>path 图 18</font>

#### 3-4 Path绘制二阶曲线
<font size=2>
两个数据点是控制贝塞尔曲线开始和结束的位置，比较容易理解，而控制点则是控制贝塞尔的弯曲状态</font>
<font size=3>
```android
canvas.tralate(mWidth/2,mHeigth/2);
//创建路径
Path path = new Path()
//起始点 A
int startX=-200;
int startY=100;
//终点 B
int endX = 200;
int endY =100;


//控制点1
int controlX_1=-100;
int controlY_1=-200;
//控制点2
int controlX_2=200;
int controlY_2=-00;


//创建三阶曲线
path.moveTo(startX,startY);
path.cubicTo(controlX_1,controlY_1,controlX_2,controlY_2,endX,endY);
//绘制
canvas.drawPath(path,mPaint);
```
</font>
<font size=2> 上述绘制了一条三阶曲线，效果如图</font><font size=1.8>path 图 19</font>
<font size=2>三阶曲线可以创建出更为复杂的曲线图</font>
##### 3-4- Path绘制二阶曲线 ——创建一个心形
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

