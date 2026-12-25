---
# try also 'default' to start simple

theme: academic #非常好
#theme: dracula  #常用
#theme: vuetiful  # 很好
#theme: frankfurt #不错

# 官方主题
#theme: default
#theme: seriph
#theme: apple-basic
#theme: bricks
#theme: shibainu

# 社区主题

#theme: purplin # 可用
#theme: unicorn # 可用
#theme: zhozhoba # 可用

#theme: takahashi # 文字太大
#theme: mokkapps #颜色太淡 但有标题
#theme: the unnamed 不可用
#theme: hep
#theme: excali-slide # 符号手写
#theme: mint  # 不喜欢

#theme: neversink
#theme: ktym4a #不可用
#theme: nord 不可用
#theme: vercel 不可用
#theme: light Icons 不可用
#theme: eloc 字体太大
#theme: penguin 不可用

# colorSchema: light

# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev

# background: https://picsum.photos/1920/1080
# some information about your slides (markdown enabled)

# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false

# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 35min

layout: cover

lineNumbers: true

highlighter: shiki

author: 绘老师
hideInToc: true

fonts:
  # 改用没有连字特性的字体，如 Roboto Mono 或 Courier New
  mono: Roboto Mono


# 隐藏控制
# hideNavControls: true
---

# C++基础篇

乐绘少儿编程


---
layout: full
image: https://picsum.photos/1200/675?_=${Math.random()}
hideInToc: true
---

## 目录 

<br>

<div class="h-[400px] overflow-y-auto pr-1">

<Toc maxDepth= 2 />
</div>

---
layout: cover
class: text-left
background: ./image/shuxun.jpg
---

# 第一章 顺序结构

- 春风先发苑中梅，樱杏桃梨次第开。 ——【唐·白居易】



---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第1节 C++ 框架与输出

  

---
layout: two-cols-header
---


### C++框架

```c {1|2|3-7|all}{lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){


  return 0;
}
```

::left ::

<v-clicks> 

- 万能头文件，将所有的库导入进来
- 命名空间 
- 主函数：程序的执行入口，程序都是由此来执行的
</v-clicks>

<br>
<br>

<v-click>

> 如果你不理解 万能头文件、命名空间、主函数是什么，也不要担心。在之后的课程中，会讲解其中的细节。现在你只需要会照着写就可以。

</v-click>

::right::

<v-click>

**单词**

- <Speak> include </Speak> 
- <Speak> bits </Speak>
- <Speak> using </Speak> 
- <Speak> namespace </Speak> 
- <Speak> main </Speak> 
- <Speak> return </Speak>

</v-click>



---

### cout 输出


```c
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Hello world!";

  return 0;
}
```

```c 
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Hello world!";
  cout << "I am leaning C++";

  return 0;
}
```


<v-clicks>

- cout 输出
- 你可以添加很多cout在你的程序中，但是 **记住** 它并不能另起一行。

</v-clicks>

---

### 换行

在输出中，如果想换行，可以在字符串的后面添加换行符 \n

```c
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Hello World!\n";
  cout << "I am learning C++";

  return 0;
}
```

当然也可以，加一个 << , 在 << 后面加一个换行符 \n


```c
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Hello World!" << "\n";
  cout << "I am learning C++";

  return 0;
}
```

---

### 换行

如果你觉得换一行太少，也可以多换几行，两个、三个... 多少个都可以。

但是要小心，以后如果做题，一定要按照要求来，不能想换多少就换多少。

```c
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Hello World!" << "\n\n";
  cout << "I am learning C++";

  return 0;
}
```

<br>

试一试代码吧！

---

### 另一种换行

另一种换行的方式是使用 **end** 操作符

```c
#include <bits/stdc++.h>
using namespace std;

int main() {
  cout << "Hello World!" << endl;
  cout << "I am learning C++";
  return 0;
}
```

<br>

使用 **end**操作符的效果跟 **\n** 换行符的效果是一样的。但是要注意他们的不同，使用 end 操作符，只能单独的使用，即在 << 符号后面。

而使用 **\n**, 可以单独使用，也可以作为字符串的一部分，都是可以的。注意单独使用的时候，也要包裹在字符串中。



---

### 插入操作符


你一定对 cout 后面的 << 感到好奇吧！这究竟是什么呢？它叫做插入操作符。

<< : 插入操作符，将右侧数据插入到左侧流中。也就是 将它右侧的东西，送给cout, 然后 cout 送给屏幕。最后屏幕就显示出来了。

```c
cout << "hello world";
```

<v-click>

<img src="/image/C++cout.gif"  class="w-3/8 mx-auto"/>

</v-click>


---
layout: two-cols-header
---

### 3002：【例2.2】你好世界

::left::

【题目描述】

输出中文短句"你好，世界。"

【输入】

无

【输出】

你好，世界。

【输入样例】

无

【输出样例】

你好，世界。

::right::



<div v-click>

```c [题解.cpp] {lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "你好，世界。";

  return 0;
}
```

</div>

<div v-click>  

**注意： 字符串是双引号引起来** 

</div>



---
layout: two-cols-header

---

### 3003：练2.1 春节快乐

::left::

【题目描述】

一年一度的春节到啦！试着把你的春节祝福表达在代码中吧。

【输入】

无

【输出】

输出一行"Happy Spring Festival!"

【输入样例】

无

【输出样例】
Happy Spring Festival!

::right::

<div v-click>

```c [题解.cpp] {lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Happy Spring Festival!";

  return 0;
}
```

</div>


---
layout: two-cols-header
---

::left::

### 3007：练3.1 唐诗春晓


《春晓》是一首有名的诗，但校园里更流行的孩子们自编的《春晓》。诗如下：

春晓

春眠不觉晓，

处处蚊子咬。

夜来嗡嗡声，

脓包知多少。

【输入】 

无

【输出】

输出题目与诗句，其中题目、每句诗句都要换行。

::right::

```[输入样例] {lines:false}
无
```

```text [输出样例] {lines:false}
春晓
春眠不觉晓，
处处蚊子咬。
夜来嗡嗡声，
脓包知多少。
```
<div v-click>

```c[题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
	
    cout << "春晓" << endl;
    cout << "春眠不觉晓，" << endl;
    cout << "处处蚊子咬。" << endl;
    cout << "夜来嗡嗡声，" << endl;
    cout << "脓包知多少。" << endl;

	return 0;
}
```

</div>

---

### 输出数字

你也可以用cout输出数字，但是输出数字跟输出字符串不一样

```c
#include <bits/stdc++.h>
using namespace std;
int main(){

    cout << 3;

    return 0;
}
```

写一下程序，看输出什么了。



---

### 输出表达式的值

你可以输出数学中的算式，只不过在C++中通常叫做表达式。

**表达式：** 由运算符与操作数组成的式子。
```c {lines:true}{monaco-run} {autorun:false}
#include <bits/stdc++.h>
using namespace std;
int main(){
 
    cout << "5 + 3 = " << 5 + 3 << endl;
    cout << "5 - 3 = " << 5 - 3 << endl;
    cout << "5 * 3 = " << 5 * 3 << endl;
    cout << "5.0 / 3 = " << 5.0 / 3 << endl;
    cout << "5 / 3 = " << 5 / 3 << endl;
    cout << "5 % 3 = " << 5 % 3 << endl;
 
    return 0;
}
```
<br>
<br>

**运行一下程序，看一下结果是否跟你想的一样**

---

### 算术运算符

|运算符|名称|说明|结果|
|-----|----|----|---|
|+|加法|求和|10 + 3 = 13|
|-|减法|求差|10 - 3 = 7|
|*|乘法|求积|10 * 3 = 30|
|/|除法|求商|10.0 / 3 = 3.33333|
|/|取整|取整数|10 / 3 = 3|
|%|取余|取余数|10 % 3 = 1|


---

### 取整与取余

- / 取整： 两数相除的商
- % 取余： 两数相除的余数
- /： 一个符号，两种用法。当两边都是整数，做取整运算。一边是浮点数，做除法运算。
  
<br>

<v-click>

<img src="/image/quyuquzheng.png"  class="w-1/2 mx-auto rounded shadow"/>
</v-click>

<v-clicks>

- **取整运算** 每人分几块糖
- **取余运算** 平均分糖后，每人还剩几块糖。

</v-clicks>

---

### 分糖果

<CandyVisualizer />


---
layout: two-cols-header
---

### 取整与取余规律

::left::

<v-click>

<img src="/image/fencaomei1.png"  class="w-4/4 mx-auto shadow"/>

</v-click>

<v-click>
<img src="/image/fencaomei2.png"  class="w-4/4 mx-auto shadow"/>
</v-click>


<v-click>
<img src="/image/fencaomei3.png"  class="w-4/4 mx-auto shadow"/>

</v-click>

::right::


<v-click>

#### 规律1：余数周期性

</v-click>

<v-clicks>

- n % m 的结果永远在 0 到 m-1 之间 
- 例如 n % 10 取余结果只能是0, 1, 2, 3, 4, 5, 6, 7, 8, 9
- 当 n < m 时， 余数是 n


</v-clicks>


<br>

<v-click>

#### 规律2：取整“阶梯状”周期

</v-click>

<v-clicks depth="2">

- 取整运算的本质是把连续的数字变成阶梯型 

- 例如n/3
  
  - 当n为0, 1, 2 时，结果是 0

  - 当n为3, 4, 5 时，结果是 1

  - 当n为6, 7, 8 时，结果是 2

</v-clicks>



---
zoom: 1.2

---

### 取整取余运算代码测试

```c {lins:true}
#include <bits/stdc++.h>
using namespace std;
int main() {

    cout << "0 / 3 = "<< 0 / 3 << "  0 % 3 = " << 0 % 3 << endl;
    cout << "1 / 3 = "<< 1 / 3 << "  1 % 3 = " << 1 % 3 << endl;
    cout << "2 / 3 = "<< 2 / 3 << "  2 % 3 = " << 2 % 3 << endl;
    cout << "3 / 3 = "<< 3 / 3 << "  3 % 3 = " << 3 % 3 << endl;
    cout << "4 / 3 = "<< 4 / 3 << "  4 % 3 = " << 4 % 3 << endl;
    cout << "5 / 3 = "<< 5 / 3 << "  5 % 3 = " << 5 % 3 << endl;
    cout << "6 / 3 = "<< 6 / 3 << "  6 % 3 = " << 6 % 3 << endl;
    cout << "7 / 3 = "<< 7 / 3 << "  7 % 3 = " << 7 % 3 << endl;
    cout << "8 / 3 = "<< 8 / 3 << "  8 % 3 = " << 8 % 3 << endl;
    cout << "9 / 3 = "<< 9 / 3 << "  9 % 3 = " << 9 % 3 << endl;

    return 0;
}
```

---
layout: two-cols-header
---

### 3011：【例4.2】 天安门广场的面积

::left::

【题目描述】

天安门广场在北京市中心，它南北长880
米，东西宽500
米，试编一程序，计算天安门广场面积是多少平方米。

【输入】

无

【输出】

输出天安门广场面积。

【输入样例】

无

【输出样例】

440000


::right::

<v-click>

**注意：字符串是原样输出，表达式输出的是计算结果**

</v-click>

<div v-click>

```c [题解.cpp] {lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << 880*500 << endl;

  return 0;
}
```

</div>



---
layout: two-cols

---

### 平均分



【题目描述】

期末考试结束了，小明语数英的成绩分别是96，93，98，现在小明想知道他的平均分是多少。
请你帮助小明计算他的平均分。

【输入】

无

【输出】

小明的平均分

【输入样例】

无

【输出样例】

小明的平均分为：95.6667


::right::

<v-click>

**注意：\ 一个符号两种用法。两边都是整数时，做取整运算；一边时浮点数时，做除法运算**

</v-click>

<br>


<div v-click>

```c [题解.cpp] {lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "小明的平均分为：" <<(96 + 93 + 98) / 3.0 << endl;

  return 0;
}
```

</div>




---

### 总结


```c{lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){
 
    cout << "5 + 3 = " << 5 + 3 << endl;
    cout << "5 - 3 = " << 5 - 3 << endl;
    cout << "5 * 3 = " << 5 * 3 << endl;
    cout << "5.0 / 3 = " << 5.0 / 3 << endl;
    cout << "5 / 3 = " << 5 / 3 << endl;
    cout << "5 % 3 = " << 5 % 3 << endl;
 
    return 0;
}
```

<br>

<v-click> 1. 框架 </v-click> <br>
<v-click> 2. 输出 </v-click> <br>
<v-click> 3. 字符串 </v-click> <br>
<v-click> 4. 算术运算符与表达式 </v-click><br>

---
layout: cover
backgroud: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战
---

### B2025 输出字符菱形

【题目描述】

用 * 构造一个对角线长 5 个字符，倾斜放置的菱形。


【输入】

无

【输出】

<pre>
  *
 ***
*****
 ***
  *
</pre>


---

### 3004：练2.2 单句春晓

【题目描述】

《春晓》是一首有名的诗，其中一句为“春眠不觉晓，处处蚊子咬。”试编一程序，输出诗句。

【输入】

无

【输出】

改编的诗句。

【输入样例】

无

【输出样例】

春眠不觉晓，处处蚊子咬。

---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看


---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第2节 变量与输入

---

### 什么是变量

变量就是用字母表示数字。

```c
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a;
    a = 50;
    cout << a;
    return 0;
}
```

<br>

<v-clicks>

- int a 定义一个整数类型的变量，int 表示整型。这样就有了一个变量a用来表示整数
- a = 50 将50赋值给a，a 就可以表示 50
- 注意区分数学中的等号与编程中的赋值号，编程中将“=”叫做赋值号。
- 赋值号的作用：把右侧的数值给到左侧的变量，变量a就可以表示右侧的数值
- 赋值号的左侧只能是变量，赋值号的右侧可以是数值、表达式。
- 最后用 cout 输出变量a，输出的是变量表示的值，而不是a本身。

</v-clicks>

---

### 试一试

```c
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a;
    a = 50;
    cout << a << endl;
    
    int b;
    b = a + 10;
    cout << b << endl;
 
    a = a + 1;
    cout << a << endl;
 
    return 0;
}
```
<br>


试一试，程序中的结果分别是多少？

---

### 小结

```c
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a;
    a = 50;
    cout << a << endl;
    
    int b;
    b = a + 10;
    cout << b << endl;
 
    a = a + 1;
    cout << a << endl;
 
    return 0;
}
```
<br>

<v-clicks>

- 赋值号的左侧只能是变量
- 赋值号的右侧可以是数字、表达式。表达式可以是算术表达式，也可以是变量表达式
- 只能通过赋值的方式改变变量的值。表达式中是使用变量，不会改变它所表示的值。

</v-clicks>

---

### 为什么使用变量
<br>

#### 一句话概括：化繁为简

例如，可以用变量表达式 $(a\times b)/2.0$ 表示一切三角形的面积。
如果没有变量，不同底跟高的三角形面积，都要写一个算式。如此一来，就会有无穷多个式子需要写！
在编程中，用变量表达式来表示三角形的面积，通过输入不同的a,b的值，就可以计算出不同的三角形的面积了。

```c
#include <bits/stdc++.h>
using namespace std;
int main(){
 
    int a, b;
    cin >> a >> b;
    cout << "三角形的面积为:" << a * b/2.0;
 
    return 0;
}
```

<br>

#### 其他作用

- 一处改变，处处改变
- 表示复杂值，用变量表示更简单【3028：【例7.2】与圆相关的计算】

---

### 变量的命名规则

- 由字母、数字、下划线组成
- 不能以数字开头
- 不能使用关键字
- 见名知义

```cpp
int a;

int _a;

int a_;

int a1;

int 1a;

int _;
```

---

### 输入 cin
<br>

```c
#include <bits/stdc++.h>
using namespace std;
int main() {
    int a, b;

    cin >> a >> b;
    cout << "三角形的面积为:" << a * b/2.0;

    return 0;
}
```
<br>
<br>

<v-clicks>

- cin输入 >>：提取操作符，将左侧中的数据“提取”出来，放到右侧的变量中
- 输入的时候，每个值要用空格或者换行符分割。cin对象会按照空格或者换行 符分割，给到不同的变量

</v-clicks>

---

### cin 与 cout 的比较
<br>

|操作 |符号	| 理解	|方向|
|----|----|-------|-----|
|cout|	<<|	将程序中的值，送给cout，由cout负责输出到屏幕上|	由程序到屏幕|
|cin |	>>|	将键盘打印到屏幕的值，送给cin, 由cin分发给每个变量|	由屏幕到程序|

<br>
<br>

#### 注意:

- cout 与 cin 使用的操作符是相反的
- 不同的数据，必须使用操作符分割，末尾不需要操作符。

---
layout: two-cols-header
---

### 3016：【例5.1】量身高

::left::

【题目描述】

输入一个数字n
，表示身高，程序会输出一句英文，"My height is n
cm.”，其中n
代指输入的数字。例如：输入180
，输出是“My height is 180cm.”。

【输入】

输入一个数 n。

【输出】

输出"My height is n cm."

```[输入样例] {lines:false}
175
```


```[输出样例] {lines:false}
My height is 175cm.
```

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
 
    cin >> n;
 
    cout << "My height is " << n << "cm.";

    return 0;
}
```

</div>



---
layout: two-cols-header

---

### 3017：【例5.2】输出第二个整数

::left::

【题目描述】

输入三个整数，整数之间由一个空格分隔，整数是32位有符号整数。把第二个输入的整数输出”。

【输入】

只有一行，共三个整数，整数之间由一个空格分隔。整数是32位有符号整数。

【输出】

只有一行，一个整数，即输入的第二个整数。

```[输入样例]{lines:false}
123 456 789
```

```[输出样例]{lines:false}
456
```

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a, b, c;
 
    cin >> a >> b >> c;
 
    cout << b;

    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 3024：练6.1 植树造林

::left::

【题目描述】

某小学向全校师生发出“植树造林，还我绿色”的倡议，鼓励大家多植树。给出每个班的人数与平均每个人种的棵数，输出这个班总共种了几棵树。

【输入】

两个正整数，分别是人数与平均每人种的棵数。

【输出】

总共种了几棵树。

```[输入样例]{lines:false}
50 4
```

```[输出样例]{lines:false}
总的棵数：200

```

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a, b;
 
    cin >> a >> b;
 
    cout << "总的棵数：" << a * b;

    return 0;
}
```

</div>



---

### 两个变量交换演示

<!--
<iframe src="/animation/jiaohuanbianliang.html" width="100%" height="400px" border="0"></iframe>
-->

<br>

<swap />

---

### 交换两个变量

```cpp [方法1.cpp] {*|4|5|6|7|8|all}
#include <bits/stdc++.h>
using namespace std;
int main() {
    int a = 100, b = 50, c;
    c = a;
    a = b;
    b = c;
    cout << a << " " << b;
    return 0;
}
```
```cpp [方法2.cpp] {*|4|5|6-7|all}
#include <bits/stdc++.h>
using namespace std;
int main() {
    int a = 100, b = 50;
    swap(a, b);
 
    cout << a << " " << b;
    return 0;
}
```

---
layout: two-cols-header
---

### 3012：练4.1 阿布拉1

::left::

尼克是一位好学的学生，他经常做实验。有一天他在做实验的时候需要交换一瓶10毫升的红墨水和一瓶20毫升的蓝墨水，但他不会，便向狐狸老师求助，狐狸老师念了一句咒语“阿布拉”帮助了尼克。试编一程序，模拟这一过程。

【输入】

无

【输出】

第一行输出交换前两个瓶子的墨水数量。

第二行交换后两个瓶子的墨水数量（单位ml）。

<div class="grid grid-cols-2 gap-3 items-start">

```[输入样例] {lines:false}
无
```

```[输出样例] {lines:false}
a=10 b=20
a=20 b=10
```

</div>

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a = 10, b = 20;

    cout << "a=" << a << " b=" << b << endl;
    swap(a, b);
    cout << "a=" << a << " b=" << b << endl;

    return 0;
}
```

</div>



---
layout: two-cols-header
zoom: 0.93
---

### 3019：练4.1 阿布拉2

::left::

【题目描述】

尼克是一位好学的学生，他经常做实验。有一天他在做实验的时候需要交换一瓶a毫升的红墨水和一瓶b毫升的蓝墨水，但他不会，便向狐狸老师求助，狐狸老师念了一句咒语“阿布拉”帮助了尼克。试编一程序，模拟这一过程。

【输入】 输入a, b。

【输出】

第一行输出交换前两个瓶子的墨水数量。

第二行交换后两个瓶子的墨水数量（单位ml）


```[输入样例]{lines:false}
10 20
```

```[输出样例]{lines:false}
a=10 b=20
a=20 b=10
```
::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a, b;
    cin >> a >> b;

    cout << "a=" << a << " b=" << b << endl;
    swap(a, b);
    cout << "a=" << a << " b=" << b << endl;

    return 0;
}
```

</div>



---
layout: two-cols-header
zoom: 0.93
---

### 挑战 分水果

::left::

【题目描述】
今年出去春游，小A和小伙伴小B 和 小C 各自带了不同的水果。现在老师想要大家分享一下他们的水果，这样他们就可以吃到不止一种水果了。

现在A 想和 B 交换水果，然后再跟C 交换水果。 请问，最后他们手中的水果各是什么？


【输入】

输入为一行三个数，分别表示 A、B、C 手中水果的编号

【输出】

交换后水果的编号

```[输入样例] {lines:false}
1 2 3
```

```[输出样例]{lines:false}
3 1 2
```

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a, b, c;
    cin >> a >> b >> c;

    swap(a, b);
    swap(a, c);
    
    cout << a << " " << b  << " " << c;

    return 0;
}
```

</div>


---

### 总结

```cpp
#include <bits/stdc++.h>
using namespace std;
int main() {
    int a = 100, b = 50;
    swap(a, b);
 
    cout << a << << b;
    return 0;
}
```

- 变量的定义
- 输入cin
- 交换两个变量

---
layout: cover
background: https://picsum.photos/1200/675
class: text-center
hideInToc: true
---

## 挑战

---

### 20210903 交换输出

输入两个整数a、b,将他们交换输出。

【输入】

一行两个整数a、b，以空格分隔。

【输出】

一行两个整数b、a，以空格分隔。

<div class='w-1/2'>

```[输入样例]{lines:false}
123 12345654321
```

```[输出样例] {lines:false}
12345654321 123
```

</div>



---


### 20220901指定顺序输出


依次输入3个整数a、b、c,将他们以c、a、b的顺序输出。

【输入】

一行3个整数a、b、c，以空格分隔。 $0 < a,b,c <10^8$ 

【输出】

一行3个整数c、a、b，整数之间以一个空格分隔。

<div class="w-1/2">

```[输入样例]{lines:false}
1 2 3
```

```[输出样例] {lines:false}
3 1 2
```

</div>



---

### 20221201 加一


输入一个整数x，输出这个整数加1后的值，即x+1的值。

【输入】

一个整数x（0 ≤ x ≤ 1000）。

【输出】

按题目要求输出一个整数。

<div class="w-1/2">

```[输入样例]{lines:false}
9
```

```[输出样例]{lines:false}
10
```

</div>


---
layout: cover
background: https://picsum.photos/1200/675
class: text-center
hideInToc: true
---

## 谢谢观看

---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第3节 变量的类型与输出



---

### 整数类型

|类型|名称|2为底表示范围|10为底表示范围|
|----|----|------|-----|
|short|短整型| $-2^{16}$ ~ $2^{16}$ | |
|int|整型| $-2^{32}$ ~ $2^{32}$ |$-2\times10^{9}$ ~ $2\times10^{9}$|
|long|长整型| $-2^{32}$ ~  $2^{32}$ |
|long long|长长整型| $-2^{64}$ ~ $2^{64}$ | $-9\times10^{18}$ ~ $9\times10^{18}$|

<br>

- 重点掌握 int、long long 两个类型，其他 类型了解即可。
- 四种整型都可以表示整数，唯一区别是表示的范围不同。
- 做题的时候，一定要注意数据的范围，使用合适的类型。
- long 类型与 int 类型的表示范围一致。但标准中，要求long类型比int类型要大，不同的编译器实现不一致。

---
layout: two-cols-header
---

### 3057：练11.4计算(a+b)×c的值

::left::

【题目描述】

给定3个整数a、b、c，计算表达式(a+b)×c的值。

【输入】

输入仅一行，包括三个整数a、b、c, 数与数之间以一个空格分开。($−100000<a,b,c<100000$)

【输出】

输出一行，即表达式的值。

```[输入样例] {lines:false}
2 3 5
```

```[输出样例] {lines:false}
25
```

::right::

<br>

<div v-click> 

**注意：变量的表示范围** 

</div> 

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    long long a, b, c;
    cin >> a >> b >> c;
    cout << (a + b) * c;

    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 3064：练12.3 A×B问题


::left::

【题目描述】

输入两个正整数A和B，求A×B的值。注意乘积的范围和数据类型。

【输入】

一行，包含两个正整数A和B，中间用单个空格隔开。1≤A,B≤50000。

【输出】

一个整数，即 A×B的值。

```[输入样例]{lines:false}
3 4
```

```[输出样例] {lines:false}
12
```


::right::

<br>

<div v-click> 

**注意：变量的表示范围** 

</div> 

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){

    long long a, b;
    cin >> a >> b;
    cout << a*b;

    return 0;
}
```

</div>




---

### 浮点类型

|类型|名称|有效数字|范围|
|----|----|------|-----|
|float|单精度浮点型| 6~7 位有效数字 | $\pm 10^{-38} \sim \pm 10^{38}$|
|double|双精度浮点型| 15~16 位有效数字 |$\pm 10^{-308} \sim \pm 10^{308}$|

<br>

- 有效数字 = 从左边第一个非 0 数字开始，往后数的数字个数
  - 0.0012345
    - 第一个非 0 是 1，后面：1、2、3、4、5 → 5 位有效数字前面的 0 不算有效数字。
  - 123.45
    - 1、2、3、4、5 → 5 位有效数字
- float（单精度）：6～7 位有效数字
  - 意味着：只能保证前 6~7 个数字准确，第 8 位开始大概率出错。
  
---

### 浮点数

```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
	
	float a = 1.234565673;
	
	cout << a << endl;
	printf("%.6f", a);
	
	return 0;
}

```
<br>


- 数字：1.23456
- 前 6 位「1.23456」可信，后面的 5673 会被舍入失真。
- double（双精度）：15～16 位有效数字,可以保存 15~16 个数字，精度高很多。

<div v-click>

```text[输出]
1.23457
1.234566
```
</div>

---
layout: two-cols-header
---

### 字符类型

<br>

::left::

#### 字符的定义与混淆点

- 用来表示单个字符的类型，必须在单引号里面。例如 'a'、'A'、'B'、'0'。
- 区分变量与字符。'a'、'b'、'c' 这些是字符，读作字符a,字符b，字符c。a、b、c 这些是变量，读作变量a,变量b,变量c。
- 区分数字与字符。'0'、'1'、'2' 这些是字符，读作字符0，字符1，字符2。0、1、2 这些是数字，读作数字 0，数字 1， 数字2。

::right::

#### 字符的声明与输出

```c
char a = 'a';
cout << a;
```

- 注意赋值号左侧是字符变量 a, 赋值号右侧是 字符 'a'。
- 输出变量a时，会输出它所表示的值 --> 字符 'a'。

```text[输出]
a
```

---

### bool类型

<br>

#### bool类型的定义与使用场景

- 用来表示程序中true 跟 false, 即 真 与 假
- 比较运算符的结果为 bool 类型
- 通常在分支语句与循环语句中与比较运算符结合使用

#### bool 类型的声明与输出

```c
bool a = false;
cout << a << endl;
bool b = true;
cout << b << endl;
```

```text [输出]
0
1
```
- 程序中，也可以用0表示false, 用1表示true。但是用false 跟 true可读性更强。输出会直接输出 0 或 1。

---

### 类型掌握要求

|类型|掌握程度|
|---|---------|
|int|  重点|
|long long | 重点|
|double| 重点|
|char| 了解|
|bool| 了解|

---

### 整型与浮点型的类型转换

<br>

#### 计算中的类型转换
不同类型之间是不可以相互运算的。但是我们注意到，整型与浮点型都可以表示数字，一个表示整数，一个表示小数。数学中，两类数是可以进行运算的。同样，在编程中，两种数也是可以运算的。不过，它们要转换为同一种类型进行运算。由于，浮点数的表示的范围更大，因此，它们之间运算前，都会先转换为浮点数，然后再运算。

```cpp
int a = 10;
double b = 16.5;

cout << a + b;
```

```text
26.5
```
<br> 

####  / 一号两用 的原因

- 其中一边是浮点数，两边都会转换为浮点数，然后计算。即除法运算。
- 两边都是整数，不做类型转换，即做整除运算。

---

### 整数与浮点型的类型转换

<br>

#### 赋值中的类型转换

既然，整型跟浮点型都可以表示数字。那么，把一个整数类型赋值给一个浮点类型，或者把一个浮点类型赋值给一个整数类型会发生什么呢？

```cpp
int a = 40;
double b = a;
cout << a << " " << b << endl;

double d = 99.6;
int e = d;
cout << d << " " << e << endl;
```

```text
40 40
99.6 99
```

我们会发现，整数类型赋值给浮点类型，原来的数字不会发生变化，浮点数赋值给整数类型，小数部分会去掉。

- 赋值的时候，小的类型向大的类型转换时，数据不会丢失。但是大类型向小类型转化时，数据会丢失。因此，当大类型转换为小类型时，一定要小心。

---

### 整数与浮点型的类型转换

<br>

#### 强制类型转换/显式类型转换

之前的两种转换，都是隐式类型转换。就是程序内部按照一定规则，自行完成的类型转换。强制类型转换又叫做显示类型转换，是明确告诉计算机向某种类型转换。

```cpp
int a = 20;
double b = 35.6;

cout << a + int(b);
cout << b;
```

```text
55
```

int(b) 告诉计算机，将b转换为整型。b是不会发生变化的，还是35.6，还记得之前提到过的吗？只有赋值才能改变一个变量的值，在这里依然是对的。

---

### 整数与浮点型的类型转换

#### 转换格式

类型名(需要转换的数据) 【需要转换的数据可以是常数，也可以是变量】

```cpp
double a = 10.6;
int b = 9;
double(b); // 将整数转换为浮点数
int(a); // 将浮点数转换为整数
double(10); // 一个常数也可以

int c = double(b) + a; // 可以嵌入到表达式，参与运算。将变量 a 转换为整数，然后跟b进行加运算。

cout << int(a) + 35; // 可以直接输出，跟之前的算术表达式的规则是一样的。
```

<br>

#### 转换规则比较

- 强制类型转换：你想转换什么类型，就转化什么类型。
- 隐式类型转换：
  - 计算转换，从小类型向大类型转换。
  - 赋值转换, 赋值号右侧的类型向左侧类型转换。
---
layout: two-cols-header

---

### 输出 cout 与 printf

::left::

```c [方法1.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
 
    cout << "5 + 3 = " << 5 + 3 << endl;
    cout << "5 - 3 = " << 5 - 3 << endl;
    cout << "5 * 3 = " << 5 * 3 << endl;
    cout << "5 / 3 = " << 5 / 3 << endl;
    cout << "5 % 3 = " << 5 % 3 << endl;
 
    return 0;
}
```

::right::

```c [方法2.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
 
    printf("5 + 3 = %d \n", 5 + 3);
    printf("5 - 3 = %d \n", 5 - 3);
    printf("5 * 3 = %d \n", 5 * 3);
    printf("5 / 3 = %d \n", 5 / 3);
    printf("5 % 3 = %d \n", 5 % 3);
 
    return 0;
}
```




---

### printf函数中格式控制的作用

<br>

#### 1. 给输出项提供输出格式说明

- 格式说明由“%”符号和紧跟在其后的格式描述符组成。
- 当输出项为int类型时，用ｄ作为格式描述字符，其形式为%ｄ；
- 当输出项为float或double类型时，用ｆ或ｅ作为格式描述字符，其形式为%f或%e（对于double类型也可用%lf或%le）。

<br>

#### 2.提供需要原样输出的文字或字符

- 除了格式转换说明外，字符串中的其他字符（包括空格）将按原样输出。例如，对于下面程序段:

```cpp
int a = 3, b = 4;
printf(＂a=%d, b=%d＂, a,b);
```

```text
a=3, b=4
```
其中的“a=”、“,”和“b=”都是按原样输出的内容。

---

### printf函数中格式控制的作用

<br>

#### 3. 各输出项之间要用逗号隔开

- 输出项可以是任意合法的常量、变量或表达式。 

```cpp
printf("%d", 35); // 输出常量

int a = 50;  
printf("%d", a)  // 输出变量

printf("%d", a + 30) // 输出 表达式

int b = 60;
printf("%d %d", a, b); // 输出 多个变量，变量之间用空格隔开。

double x = 30.99, y = 80.1;
printf("%.2f %.3f", x, y);

```

<br>

#### 4.printf可以没有输出项, 可以直接输出字符串。

```cpp
printf(); // 什么也不输出
printf("C++是世界上最好的编程语言"); // 直接输出字符串
```

---
layout: two-cols-header
---

::left::

### printf()函数的格式说明

<br>

|格式字符|说明|
|--------|----|
|c| 输出一个字符|
|d或i| 输出10进制整数|
|f| 输出浮点数(单精度，双精度)|
|%%| 输出单个%|

::right::

#### 输出数据所占宽度说明

<br>

##### １.在％和格式字符之间插入一个整常数指定输出宽度ｎ

- ％4d  按宽度4输出整型数
- 如果指定的宽度ｎ不够，输出时按数据实际宽度输出。如果指定的宽度ｎ超过输出数据的实际宽度，输出时将会右对齐，左边补以空格，达到指定的宽度。

<br>

##### ２）浮点数用“$n_1.n_2$”形式指定输出宽度及保留小数位数

- $n_1$指定输出数据的宽度（包括小数点），$n_2$指定小数点后小数位的位数,例如，％12.4f
- 浮点数一般不会是使用宽度，只使用指定小数点后小数位【保留$n_2$位小数】

<br> 

##### 3) 动态输出保留位数。
- printf("%.*f", bit, num); 



---
layout: two-cols-header
---

### 整数宽度与保留小数位

::left::

<br>

#### 整数宽度，不足用0填充
```cpp [整数宽度.cpp]
int a = 500;

printf("[%05d]\n", a);
printf("[%04d]\n", a);
printf("[%03d]\n", a);
printf("[%02d]\n", a);
printf("[%01d]\n", a);
```

```text
[00500]
[0500]
[500]
[500]
[500]
```
- \n 换行符
- 宽度前的0是用来补全的，当宽度大于数字的实际长度，用0补全。

::right::

<br>

#### 保留小数位

```cpp [保留小数位数.cpp]
double a = 35.2345265;

printf("%.1f\n", a);
printf("%.2f\n", a);
printf("%.3f\n", a);
printf("%.4f\n", a);
printf("%.5f\n", a);
```

```text
35.2
35.23
35.235
35.2345
35.23453
```

- 注意保留小数位并不是四舍五入，是四舍六入五留双。
  


---
layout: two-cols-header
---

### 3027：【例7.1】保留3位小数

::left::

题目描述】
读入一个浮点数，保留 3 位小数输出这个浮点数。

【输入】
只有一行，一个浮点数 $x(-10^5 \le x \le 10^5)$。

【输出】

也只有一行，保留3位小数的浮点数。

```[输入样例] {lines:false}
12.34521
```

```[输出样例] {lines:false}
12.345
```

::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    double x;
    cin >> x;
    printf("%.3f", x); 

    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3029：练7.1 埃及金字塔

::left::

【题目描述】

金字塔的侧面是由四个大小相同的等腰三角形构成的。给出三角形的底和高，输出其中一个侧面的面积。

【输入】

输入两个数分别是底和高。

【输出】

输出三角形的面积。

```[输入样例]{lines:false}
9 10
```

```[输出样例]{lines:false}
s=45
```

::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    double a, h;

    cin >> a >> h;

    cout << "s=" << a*h/2;

    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 3031：练7.3买图书

::left::

【题目描述】
已知小明有n元，他买了一本书，这本书原价为m元，现在打8折出售。求小明还剩多少钱(保留2位小数)。

【输入】

输入n,m。

【输出】

小明还剩多少钱(保留2位小数)。

```[输入样例]{lines:false}
100 100
```

```[输出样例]{lines:false}
20.00
```

::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    double n, m;

    cin >> n >> m;

	  printf("%.2f", n - m*0.8);

    return 0;
}
```

</div>

---
layout: two-cols-header
---

### 3035：【例8.3】计算球的体积

::left::

【题目描述】

球是一种很常见的模型，我们都知道它的体积计算公式：对于半径为 r 的球，其体积的计算公式为 $V= \frac{4}{3} \times π \times r^3$，这里取π=3.14。现给定 r，求 V。

【输入】

输入为一个不超过 100的非负实数，即球半径。

【输出】

输出一个实数，即球的体积，保留到小数点后 2位。

```[输入样例] {lines:false}
4
```

```[输出样例] {lines:false}
267.95
```

::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    double r;
    cin >> r;

    printf("%.2f", 4.0/3 * 3.14 * r * r * r);

    return 0;
}
```

</div>


---

### 总结

- 变量的类型
  - 数字
    - 整数
    - 浮点数
  - char类型
  - bool 类型

- 输出
  - cout
  - printf()

---
layout: cover
background: https://picsum.photos/1200/675
hideInToc: true
class: text-center
---

## 挑战


---

### 20210902 计算乘积

给定两个数a、b，计算它们的乘积。

【输入】

一行两个整数a、b，以空格分隔。($0 \le a, b \le 10^8$ )

【输出】

输出一个整数，表示a、b的乘积。

<div class="w-1/2">

```[输入样例] {lines:false}
123456 123456
```

```[输出样例] {lines:false}
15241383936
```
</div>

---

### 20210903 交换输出

输入两个整数a、b,将他们交换输出。

【输入】

一行两个整数a、b，以空格分隔。 $0 < a < 10^8, 0 < b  < 10^{16}$

【输出】

一行两个整数b、a，以空格分隔。

<div class="w-1/2">

```[输入样例]{lines:false}
123 12345654321
```

```[输出样例] {lines:false}
12345654321 123
```

</div>

---

### 20220301双精度浮点数的输入输出

输入一个双精度浮点数，保留8位小数，输出这个浮点数。

【输入】

只有一行，一个双精度浮点数。

【输出】

一行，保留8位小数的浮点数。

<div class="w-1/2">

```[输入样例] {lines:false}
3.1415926535798932
```

```[输出样例] {lines:false}
3.14159265
```

</div>

---

### 20221202(a/b)*c的值


给定整数a、b、c，计算(a / b)*c的值，这里的除法为实数除法。

【输入】

一行，三个整数a、b、c，整数间以空格分隔。（1 ≤ a,b,c ≤ 1000）

【输出】

将计算结果保留6位小数输出。

<div class="w-1/2">

```[输入样例] {lines:false}
1 3 3
```

```[输出样例] {lines:false}
1.000000
```

</div>

---
layout: cover
background: https://picsum.photos/1200/675
hideInToc: true
class: text-center
---

## 谢谢观看

---
layout: cover
background: https://cover.sli.dev
class: text-center

---

## 第4节 取数位

---
layout: two-cols-header
---

### 取整与取余规律

::left::

<v-click>

<img src="/image/fencaomei1.png"  class="w-4/4 mx-auto shadow"/>

</v-click>

<v-click>
<img src="/image/fencaomei2.png"  class="w-4/4 mx-auto shadow"/>
</v-click>


<v-click>
<img src="/image/fencaomei3.png"  class="w-4/4 mx-auto shadow"/>

</v-click>

::right::


<v-click>

#### 规律1：余数周期性

</v-click>

<v-clicks>

- n % m 的结果永远在 0 到 m-1 之间 
- 例如 n % 10 取余结果只能是0, 1, 2, 3, 4, 5, 6, 7, 8, 9,


</v-clicks>


<br>

<v-click>

#### 规律2：取整“阶梯状”周期

</v-click>

<v-clicks depth="2">

- 取整运算的本质是把连续的数字变成阶梯型 

- 例如n/3
  
  - 当n为0, 1, 2 时，结果是 0

  - 当n为3, 4, 5 时，结果是 1

  - 当n为6, 7, 8 时，结果是 2

</v-clicks>


---
layout: two-cols-header
---

### 对10取余 取整

::left::

#### 取余
- 对 10 取余，取出个位
- 对 100 取余，取出后两位
- 对 1000 取余，取出后 三位
  
##### 取余规律

- 对 $10^n$ 取余，取出后n位

<br>

#### 取整
- 对 10 取整，去掉个位
- 对 100 取整，去掉后两位
- 对 1000 取整，去掉后三位

##### 取整规律

- 对 $10^n$ 取整，去掉后n位。


::right::

```cpp {maxHeight:'200px'}
int a = 1234567;

cout << 1234567 << endl;
cout << a % 10 << endl;
cout << a / 10 << endl;
cout << "----------" << endl;

cout << 1234567 << endl;
cout << a % 100 << endl;
cout << a / 100 << endl;
cout << "----------" << endl;

cout << 1234567 << endl;
cout << a % 1000 << endl;
cout << a / 1000 << endl;
cout << "----------" << endl;

cout << 1234567 << endl;
cout << a % 10000 << endl;
cout << a / 10000 << endl;
cout << "----------" << endl;

cout << 1234567 << endl;
cout << a % 100000 << endl;
cout << a / 100000 << endl;
cout << "----------" << endl;
```

```text [输出]{maxHeight:'200px'} 
1234567
7
123456
----------
1234567
67
12345
----------
1234567
567
1234
----------
1234567
4567
123
----------
1234567
34567
12
----------
```

---
layout: two-cols-header
---

### 取数位

::left::

<br>

**取个位**

x % 10


**取十位**

x / 10 % 10

**取百位**

x / 100 % 10

**取千位**

x / 1000 % 10

::right::

```cpp {5-15|all}
#include <bitsc++.h>
using namespace std;
int main(){

    int x;

    cin >> x;

    int a = x % 10;
    int b = x / 10 % 10;
    int c = x / 100 % 10;
    int d = x / 1000 % 10;

    cout << a << " " << b << " " << c << " " << d;

    return 0;
}
```

---
layout: two-cols-header
---

### 3036：练8.1 尼克与强盗 


::left::

有一天一个强盗来到尼克家门口，记下了他家的门牌号——62号，准备晚上再动手。刚好尼克看到了就把门牌号上的十位数字与个位数字调换一下，变成了26号躲过了一劫。试编一程序，输入一个两位数，交换十位与个位并输出。

【输入】

一个数字门牌号。

【输出】

变换后的门牌号。

|输入样例|输出样例|
|-------|-------|
| 67 | 76|
|70| 7|


::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    
    int a;
    
    cin >> a;
    cout << a%10*10 + a/10;

    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3039：练8.4带余除法

::left::

【题目描述】

给定被除数和除数，求整数商及余数。此题中请使用默认的整除和取余运算，无需对结果进行任何特殊处理。

【输入】

一行，包含两个整数，依次为被除数和除数（除数非零），中间用一个空格隔开。

【输出】

一行，包含两个整数，依次为整数商和余数，中间用一个空格隔开。

【输入样例】 10 3

【输出样例】 3 1

::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){

    int a, b;

    cin >> a >> b;

    cout << a/b << " " << a%b;

    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3053：【例11.2】数字对调

::left::

【题目描述】

输入一个三位数，要求把这个数的百位数与个位数对调，输出对调后的数。

【输入】

一个三位数。

【输出】

如题述结果。

|输入样例|输出样例|
|-------|--------|
|123|321|
|480| 084|


::right::


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){

    int n, a, b, c;
    cin >> n;

    a = n % 10;
    b = n / 10  % 10;
    c = n / 100;
    cout << a << b << c;

    return 0;
}
```

</div>



---
layout: two-cols-header
---

::left::

### 3033：【例8.1】人民币支付

【题目描述】

给定一个金额（以元为单位，如 345），现在想知道支付该金额的各种面额的人民币数量，显示 100元，50元，20元，10元，5元，1元各多少张，要求尽量使用大面额的钞票。

【输入】

一个小于 1000的正整数。

【输出】

输出分行，每行显示一个整数，从上到下分别表示100元,50元,20元,10元,5元,1元人民币的张数。

```text [输入样例] {lines:false}
735
```
::right::

```[输出样例] {lines:false}
7
0
1
1
1
0
```

<div v-click>

```c [题解.cpp] {maxHeight:'340px'}
#include <bits/stdc++.h>
using namespace std;
int main(){
	  int n;
    cin >> n;

    cout << n / 100 << endl;
    n = n % 100;

    cout << n / 50 << endl;
    n = n % 50;

    cout << n / 20 << endl;
    n = n % 20;

    cout << n / 10 << endl;
    n = n % 10;

    cout << n / 5 << endl;
    n = n % 5;

    cout << n;

    return 0;
}
```

</div>



---

### 总结

- 取整取余规律
- 对10取余 取整规律

---
layout: cover
background: https://picsum.photos/1200/675
hideInToc: true
class: text-center
---

## 挑战

---
layout: two-cols-header
---

### 计算各个位数的和



输入一个不超过9999的整数n，计算它每一位上的数字和。

【输入格式】

输入一个整数$(1 \le n \le 9999)$

【输出格式】

输出这个整数每一位的数字和

::left::

```[输入样例1] {lines:false}
12
```

```[输出样例1] {lines:false}
3
```

::right::

```[输入样例2] {lines:false}
9999
```
```[输出样例2] {lines:false}
36
```



---
layout: two-cols-header
---


### 数字反转

给定一个五位的整数，请将各个位上的数字反转得到一个新数。新数应该满足整数的常见形式，即除非给定的原数为0，否则反转后得到的新数的最高位不应该为0.

【输入格式】

输入一个共1行，一个整数N

【输出格式】

输出共1行，一个整数，表示反转后的新数。

【数据范围】

$10000 \le n \le 99999$

::left::

```[输入样例1] {lines:false}
12300
```

```[输出样例1] {lines:false}
321
```

::right::

```[输入样例2] {lines:false}
12031
```
```[输出样例2] {lines:false}
13021
```


---
layout: cover
background: https://picsum.photos/1200/675
hideInToc: true
class: text-center
---

## 谢谢观看

---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第5节 char 类型及其转换
---

### char 类型

<br> 

- 字符包括字母、数字、运算符号、标点符号和其他符号，以及一些功能性符号。例如'A'。
- 字符串是由数字、字母、下划线组成的一串字符。示例如 "hello world"。
- 简单理解，单引号表示字符，双引号表示字符串

```cpp
char c = 'b';
cout << c << endl;

char a = 'a';
cout << a;
```

```text
b
a
```

- 注意区分字符与变量
- 变量是输出它表示的值，字符、字符串、数字原样输出。

---
layout: two-cols-header
---

### 3041：【例9.1】输出字符三角形

::left::

【题目描述】

现在给定一个字符，希望你用它构造一个底边长 5个字符，高 3 个字符的等腰字符三角形。

【输入】

输入为一个字符。

【输出】

该字符构成的等腰三角形，底边长 5个字符，高为3个字符。

```[输入样例] {lines:false}
*
```

```[输出样例] {lines:false}
  *
 ***
*****
```

::right::


<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    char c;
    cin >> c;
    cout << "  " << c << endl;
    cout << " "  << c << c << c << endl;
    cout <<c << c << c << c << c << endl;
    return 0;
}
```

</div>



---

### 类型转换

**在 C++ 中，下面几个数据类型 都是可以互相转换的。**

- int：整型 
- long long：长整型
- double：浮点型（小数）
- char：字符型 
- bool：布尔型 

<br>

#### 原因

- 以上类型，本质都是数字。
- char 类型是ASCII码 
- bool是0，1。

---

### ASCII 码

<Transform :scale="0.8" origin="top center">

<table style="table-layout:auto;border-collapse:collapse;width:100%;">
<colgroup>
<col style="background:#242a38"><col style="background:#242a38">
<col style="background:#2d3446"><col style="background:#2d3446">
<col style="background:#242a38"><col style="background:#242a38">
<col style="background:#2d3446"><col style="background:#2d3446">
<col style="background:#242a38"><col style="background:#242a38">
<col style="background:#2d3446"><col style="background:#2d3446">
<col style="background:#242a38"><col style="background:#242a38">
<col style="background:#2d3446"><col style="background:#2d3446">
<col style="background:#242a38"><col style="background:#242a38">
<col style="background:#2d3446"><col style="background:#2d3446">
<col style="background:#242a38"><col style="background:#242a38">
<col style="background:#2d3446"><col style="background:#2d3446">
</colgroup>
<tbody>
<tr>
<td>0</td><td>NUL</td><td>11</td><td>VT</td><td>22</td><td>SYN</td><td>33</td><td>!</td><td>44</td><td>,</td><td>55</td><td>7</td><td>66</td><td>B</td><td>77</td><td>M</td><td>88</td><td>X</td><td>99</td><td>c</td><td>110</td><td>n</td><td>121</td><td>y</td>
</tr>
<tr>
<td>1</td><td>SOH</td><td>12</td><td>FF</td><td>23</td><td>ETB</td><td>34</td><td>"</td><td>45</td><td>-</td><td>56</td><td>8</td><td>67</td><td>C</td><td>78</td><td>N</td><td>89</td><td>Y</td><td>100</td><td>d</td><td>111</td><td>o</td><td>122</td><td>z</td>
</tr>
<tr>
<td>2</td><td>STX</td><td>13</td><td>CR</td><td>24</td><td>CAN</td><td>35</td><td>#</td><td>46</td><td>.</td><td>57</td><td>9</td><td>68</td><td>D</td><td>79</td><td>O</td><td>90</td><td>Z</td><td>101</td><td>e</td><td>112</td><td>p</td><td>123</td><td>{</td>
</tr>
<tr>
<td>3</td><td>ETX</td><td>14</td><td>SO</td><td>25</td><td>EM</td><td>36</td><td>$</td><td>47</td><td>/</td><td>58</td><td>:</td><td>69</td><td>E</td><td>80</td><td>P</td><td>91</td><td>[</td><td>102</td><td>f</td><td>113</td><td>q</td><td>124</td><td>|</td>
</tr>
<tr>
<td>4</td><td>EOT</td><td>15</td><td>SI</td><td>26</td><td>SUB</td><td>37</td><td>%</td><td>48</td><td>0</td><td>59</td><td>;</td><td>70</td><td>F</td><td>81</td><td>Q</td><td>92</td><td>\</td><td>103</td><td>g</td><td>114</td><td>r</td><td>125</td><td>}</td>
</tr>
<tr>
<td>5</td><td>ENQ</td><td>16</td><td>DLE</td><td>27</td><td>ESC</td><td>38</td><td>&</td><td>49</td><td>1</td><td>60</td><td><</td><td>71</td><td>G</td><td>82</td><td>R</td><td>93</td><td>]</td><td>104</td><td>h</td><td>115</td><td>s</td><td>126</td><td>~</td>
</tr>
<tr>
<td>6</td><td>ACK</td><td>17</td><td>DC1</td><td>28</td><td>FS</td><td>39</td><td>'</td><td>50</td><td>2</td><td>61</td><td>=</td><td>72</td><td>H</td><td>83</td><td>S</td><td>94</td><td>^</td><td>105</td><td>i</td><td>116</td><td>t</td><td>127</td><td>DEL</td>
</tr>
<tr>
<td>7</td><td>BEL</td><td>18</td><td>DC2</td><td>29</td><td>GS</td><td>40</td><td>(</td><td>51</td><td>3</td><td>62</td><td>></td><td>73</td><td>I</td><td>84</td><td>T</td><td>95</td><td>_</td><td>106</td><td>j</td><td>117</td><td>u</td><td></td><td></td>
</tr>
<tr>
<td>8</td><td>BS</td><td>19</td><td>DC3</td><td>30</td><td>RS</td><td>41</td><td>)</td><td>52</td><td>4</td><td>63</td><td>?</td><td>74</td><td>J</td><td>85</td><td>U</td><td>96</td><td>`</td><td>107</td><td>k</td><td>118</td><td>v</td><td></td><td></td>
</tr>
<tr>
<td>9</td><td>TAB</td><td>20</td><td>DC4</td><td>31</td><td>US</td><td>42</td><td>*</td><td>53</td><td>5</td><td>64</td><td>@</td><td>75</td><td>K</td><td>86</td><td>V</td><td>97</td><td>a</td><td>108</td><td>l</td><td>119</td><td>w</td><td></td><td></td>
</tr>
<tr>
<td>10</td><td>LF</td><td>21</td><td>NAK</td><td>32</td><td>␣</td><td>43</td><td>+</td><td>54</td><td>6</td><td>65</td><td>A</td><td>76</td><td>L</td><td>87</td><td>W</td><td>98</td><td>b</td><td>109</td><td>m</td><td>120</td><td>x</td><td></td><td></td>
</tr>
</tbody>
</table>


</Transform>

---

### 用数字表示字母

<br>

<img src="/image/02/digit.png"  class="w-80/100"/>
<img src="/image/02/upper.png"  class="w-100/8"/>
<img src="/image/02/lower.png"  class="w-1/1"/>

<br>

- ASCII 码实际上就是用数字表示字符，例如用数字 65 表示 字符 A
- 只需要掌握数字、大写字母、小写字母
- 不需要记住他们所表示的ASCII码，只需要记住它们的顺序。数字——>小写字母——>大写字母
  



---

### 显示类型转换

之前在第三节中，已经学过了整数与浮点数之间的类型转换。包含两种转换方式

- 显示类型转换（强制类型转换）
- 隐式类型转换

其中，隐式类型转换又包含两种方式 通过赋值、计算。

现在，我们可以把以上转换方式推广到字符类型。


**显示类型转换**

```cpp
char(65); // ASCII 码为 65 表示的字符 'A'

int a = 66;
cout << char(a);  // 'B'

double b = 66.9;
cout << int(b); // 66
cout << b; // 66.9

bool(45678765678); // 1
```

---

### 隐式类型转换

- 赋值转换

```cpp
double a = 10.99;
int b = a;
cout << b << " " << a; //10 10.99 
```

特别注意：大类型赋值给小类型时，会损失数据。例如：浮点数赋值给整数，小数点后的会去掉。整数赋值给char类型，超过127，数值就会发生变化。赋值给一个bool类型，除了0以外，全部转化为1。

- 计算转换


```cpp
cout << 46.5 + 20; // 66.5 把后面的整数转化为浮点数，然后再跟前面的数进行计算
cout << 'A' + 2; // 67 把'A' 转换为整数，然后再给后面的数进行计算
cout << char('A' + 2) //'C' 括号内是隐式类型转换，转换成67。然后强制转换为char类型
cout << true + 3; // 4 把true转换为整数，然后再跟后面的数进行计算
```

转换规则

- 小类型向大类型转换
- double > float > long long > int > char > bool

---

### 选一选

  下列选项中，哪些是正确的？（）
   - A (int)5.2 + 3 的值是8
   - B (double)5 / 2 的值是2.5
   - C 1.0 * 2 / 5 的值是2.5
   - D 2/5 * 1.0 的值是 0
   - E 5.2 + (int)3 的值是 8
   - F 5/ (double)2的值是 2




---
layout: two-cols-header
---

### 3042：【例9.2】打印字符

::left::

【题目描述】

我们知道每个字符都有一个对应的 ASCII 码。现在输入一个 ASCII 码，要求你输出对应的字符。

【输入】

一个整数，即字符的 ASCII 码，保证对应的字符为可见字符。

【输出】

一行，包含相应的字符。

```[输入样例] {lines:false}
65
```

```[输出样例] {lines:false}
A
```

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int c;
    cin >> c;

    cout << char(c);
    return 0;
}
```

</div>


---

### 字符之间的转换

<br>

#### 大转小(大写字母转小写字母)


'A' + ('a' - 'A') : 当前的大写字符 + 大写字符跟小写 字符之间的距离 【'A' + (97-65)】

#### 小转大(小写字母转大字母)

'a' - ('a' - 'A'):  当前的小写字符 - 大写字符跟小写 字符之间的距离 【'a' - (97-65)】

#### 字符数字 转 数字

'1' - '0' : 当前的字符减去字符'0'，即可转换为相应的数字。 【'0' - 48】

<!--
<Arrow x1="50" y1="450" x2="750" y2="450" width="3" />
-->

<svg  width="800" height="150">

  
  <line x1="5" y1="100" x2="773" y2="100" stroke="green" stroke-width="2" />
  <circle cx="5" cy="100" r="5" fill="orange" />
  <circle cx="293" cy="100" r="5" fill="orange" />
  <circle cx="395" cy="100" r="5" fill="orange" />
  <circle cx="587" cy="100" r="5" fill="orange" />

  <text x="293" y="125" font-family="Arial" font-size="5" fill="white" text-anchor="middle">'0'</text>
  <text x="395" y="125" font-family="Arial" font-size="5" fill="white" text-anchor="middle">'A'</text>
  <text x="587" y="125" font-family="Arial" font-size="5" fill="white" text-anchor="middle">'a'</text>

  <text x="5" y="85" font-family="Arial" font-size="5" fill="white" text-anchor="middle">0</text>
  <text x="293" y="85" font-family="Arial" font-size="5" fill="white" text-anchor="middle">48</text>
  <text x="395" y="85" font-family="Arial" font-size="5" fill="white" text-anchor="middle">65</text>
  <text x="587" y="85" font-family="Arial" font-size="5" fill="white" text-anchor="middle">97</text>  

</svg>

---
layout: two-cols-header
---

### 3043：【例9.3】小写字母转大写字母

::left::

【题目描述】

输入一个小写字母，则变为大写输出。

【输入】

输入为一个小写字符。

【输出】

对应的大写字母。

```[输入样例] {lines:false}
a
```

```[输出样例] {lines:false}
A
```

::right::

<br>

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    char c;
    cin >> c;

    cout << char (c - ('a' - 'A'));
    return 0;
}
```

</div>




---
layout: two-cols
---

### 3046：练9.3 加四密码


【题目描述】

要将 China译成密码，译码规律是：用原来字母后面的第 4个字母代替原来的字母．例如，字母 A后面第 4个字母是 E。E代替 A。因此，China应译为 Glmre。

请编一程序，用赋初值的方法使 $c_1、c_2、c_3、c_4、c_5$五个变量的值分别为 C、h、i、n、a，经过运算，使$c_1、c_2、c_3、c_4、c_5$分别变为 G、l、m、r、e，并输出。

【输入】

输入长度为 5的字符串（保证字母后面的第 4个字符存在）。

【输出】

输出加密后的结果。

::right::


```[输入样例]{lines:false}
China
```

```[输出样例] {lines:false}
Glmre
```


**字符输入的时候，数据之间可以有空格，也可以没有空格。其他类型输入的时候，数据之间必须空格或者回车。**


<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    char c1, c2, c3, c4, c5;
    cin >> c1 >> c2 >> c3 >> c4 >> c5;

    cout << char(c1 + 4) <<  char(c2 + 4) << char(c3 + 4) << char(c4 + 4) << char(c5 + 4);
    return 0;
}
```

</div>



---
layout: cover
background: https://picsum.photos/1200/675
hideInToc: true
class: text-center
---

## 挑战
---

### 20211201输出整数部分

输入一个双精度浮点数f，输出其整数部分。

【输入】

一个双精度浮点数f（0 < f < 100000000）。

【输出】

一个整数，表示浮点数的整数部分。

<div class='w-1/2'>

```[输入样例] {lines:false}
3.8889
```

```[输出样例] {lines:false}
3
```

</div>


---
layout: cover
background: https://picsum.photos/1200/675
hideInToc: true
class: text-center
---

## 谢谢观看


---
layout: cover
class: text-center
background: https://cover.sli.dev

---

# 第二章 分支语句


---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第1节 关系运算符与逻辑值


---

### 关系运算符

关系运算符又叫做比较运算符。与数学不同，数学中的比较运算仅仅是表示两侧之间的关系；而在程序中，关系运算符是能够计算出结果的。它的作用是判断表达式两侧之间的关系的。

|数学中的符号|编程中的符号|名称|数学中的作用|程序中的作用|
|-----------|-----------|---|----|----|
|$=$|==|相等关系运算|表示符号两侧相等|判断符号两侧是否相等|
|$\ne$|!=|不相等关系运算|表示符号两侧不相等|判断符号两侧是否不相等|
|$>$|>|大于关系运算|表示左侧大于右侧|判断左侧是否大于右侧|
|$<$|<|小于关系运算|表示左侧小于右侧|判断左侧是否小于右侧|
|$\ge$|>=|大于等于关系运算|表示左侧大于或等于右侧|判断左侧是否大于或等于右侧|
|$\le$|<=|小于等于关系运算|表示左侧小于或等于右侧|判断左侧是否小于或等于右侧|

---

### 数学与程序中的不同

<br>

在数学中， 5 > 3 表示客观事实，即5是大于3的。在程序中，并非如此，而是再问程序 5 > 3是否成立。如果成立，它就计算出一个结果——true(真)，如果不成立，也会计算出一个结果——false(假)。试一试下面的程序。

```c
#include <bits/stdc++.h>
using namespace std;
int main(){
    cout << (3 == 5) << endl;
    cout << (3 != 5) << endl;
    cout << (3 > 5) << endl;
    cout << (3 < 5) << endl;
    cout << (3 >= 5) << endl;
    cout << (3 <= 5) << endl;
    cout << (5 >= 5) << endl;
    cout << (5 <= 5) << endl;
    return 0;
}
```

现在，你或许很疑惑。为什么数学中比较运算符与程序中的比较运算符有如此的差异？解开这个谜团，还需要学习到分支语句，你才能完全的领会。现在，只需要知道它们的不同，并且习惯它。另外，跟你说一个秘密**不要把 赋值号 当成 等于号**, 在写关系表达式的时候，尤其注意。

---

### 逻辑值

- 逻辑值就是刚才计算出的0，1。0 表示 false(假), 1 表示 true(真)。现在只需要知道比较运算的结果是逻辑值，只有真假两个。
- 逻辑值之间也可以进行运算，它们之间的运算在第5节中讲解。

|逻辑值|意义|
|---|---|
|true| 真|
|false| 假|

```cpp[逻辑变量的声明.cpp]
bool a = true;
bool b = false;
```
<br>

- 一般在程序中，用true跟false表示逻辑值，因为，可读性更强。
- 当输出逻辑值时，会变成其对应的数值。即 true 为1，false 为0。
- bool变量单独使用，一般是用来做标记变量。在第三章中，具体讲解。



---
layout: two-cols
---

### 挑战

<br>

1. 下列哪个运算符不是比较运算符（ ）
   
A. > B. =<  C. != D. >=

2. 下列程序运行后的结果是（ ）
   
int a = 1,  c= 0;

cout << (a >= c);

A. 1 B. 0 C. 程序出错 D. 无法判断

3. 比较运算符会返回下列哪些值（ ）

A. Wrong B. 0 C. 1 D. True

::right::

4. 以下哪些比较返回的结果为1（ ）

A. 3>3 B. 2<2*2 C. 3!=7 D. 1>=1

5. 5 == 5.0 返回的结果为False

对

错

6. 代码2+2>=2**2返回的结果是True

对

错




---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看



---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第2节 单分支语句

---

### 单分支

**格式**

```cpp {1|2|all}
if (关系表达式){
    语句块;
}
```

当关系表达式成立时，执行语句块。当关系表达式不成立时，不执行语句块。


```cpp {1|3|4|7|9|13|14|all}
int score = 79;

if (score >= 60){
    cout << "恭喜你，及格了！";
}

score = 47;

if (score >= 60){
    cout << "恭喜你，及格了！"；
}

if (score  < 60){
    cout << "下次努力呦！"；
}
```

---

### 关系表达式与变量

**关系表达式:** 由关系运算符组成的式子叫做关系表达式

一般不会直接比较两个数值的大小，例如 5 > 3, 4 < 5。关系表达式都会使用变量


```cpp [成绩判断.cpp]
int a;
cin >> a;

if (a >= 60){
    cout << "及格"; 
}

if (a < 60){
    cout << "不及格";
}
```

以上程序，输入对于不同的数值，输出的结果也不同。大于等于60的数值，会输出及格，小于60的数值，输出不及格。这是数值之间的比较所不能实现，只有用变量才能实现。也就是说变量可以表示任意输入的值，而程序都能做出判断。


---

### 关系运算符与算术运算符的混合运算

仅仅让变量与其他数值比较，或者变量之间进行比较，应用的范围还是比较小，也可以将算术运算符加入进来。这里需要注意的是：算术运算符的**优先级**高于关系运算符。因此，做混合运算时，要先算算术运算符；然后，再进行关系运算。

```cpp
int a;
cin >> a;

if (a % 2 == 0){
    cout << "偶数";
}

```

- 第4行，先做算术运算符的计算, a%2
- 计算完毕之后，再与 0 做相等判断
- 以上计算结果正确，输出 "偶数"， 否则，什么也不输出。

<br>

#### 思考

根据取余的规律 ———— 周期性。当余数为0时，除数与被除数是什么关系？ <v-click>  倍数 </v-click>

---
layout: two-cols-header
---

### 3081：【例15.2】 偶数

::left::

【题目描述】

读入一个正整数a，如果a为偶数输出yes。

【输入】

一个正整数a。

【输出】

偶数输出yes，否则什么也不输出。

```[输入样例] {lines:false}
12
```

```[输出样例] {lines:false}
yes
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int a;
    cin >> a;
    if (a % 2 == 0){
      cout << "yes";
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3084：练15.2 智商问题

::left::
【题目描述】

智商（IQ）反映人的聪明程度，它是法国心理学家比奈提出的。他将一般人的平均智商定为100
。分数越高，表示越聪明，智商就越高，140
分以上者称为天才。

试编一程序，输出一个200
以内的整数作为IQ值，判断是不是天才。

【输入】一行一个整数，表示IQ的值。

【输出】输出“天才”或不输出。

```[输入样例] {lines:false}
150
```

```[输出样例] {lines:false}
天才
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bits/stdc++.h>
using namespace std;
int main(){
	
    int q;
    cin >> q;
    if (q > 140){
      cout << "天才";
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3087：【例16.2】 开灯

::left::

【题目描述】

小蓝家的灯是线型开关的，拉一次灯开，再拉一次灯关，未拉之前是熄灭状态。

输入一个正整数 M(1<M<100)，作为小蓝拉灯的次数，判断拉灯 M次后，灯是点亮状态还是熄灭状态。

【输入】
输入一个正整数 M作为拉灯的次数（1<M<100）。

【输出】
如果灯是点亮状态输出整数 1，如果灯是熄灭状态输出整数 0。

```[输入样例] {lines:false}
5
```

```[输出样例] {lines:false}
1
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int m;
    cin >> m;

    if(m%2 == 0){
        cout << 0;
    }

    if(m%2 != 0){
        cout << 1;
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3089：练16.1 跳绳达人

::left::

【题目描述】

风之巅小学每学期都会举行跳绳比赛，比赛规定一分钟跳200次及以上就能被评为“跳绳达人”。尼克和格莱尔都是跳绳高手，每个学期都能评为“跳绳达人”。

试编一程序，输入一分钟跳绳的次数，若大于等于200次，输出“跳绳达人！”，否则输出“继续努力！”。

【输入】
一行一个整数，表示跳绳次数的值。

【输出】
一行一句话，表示跳绳的程度。

```[输入样例] {lines:false}
220
```

```[输出样例] {lines:false}
跳绳达人！
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
      int n;
      cin >> n;
      if (n >= 200){
          cout << "跳绳达人！             ";
      } 
      
      if (n < 200) {
          cout << "继续努力！              ";
      }
      
    return 0;
}
```

</div>




---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战

---

### 今天会下雨吗？

气象学家小乐认为当相对空气湿度大于55.4时，就属于“很可能会下雨”的天气。请根据今天的相对湿度，判断今天是否时“很可能会下雨”的天气。

【输入格式】

输入一个实数，表示相对空气湿度 $H (0.0 \le H \le 100.0)$

【输出格式】

如果 H > 55.4，则输出YES。否则，什么也不输出。

<div class='w-1/2'>

```[输入样例]{lines:false}
66.66
```

```[输出样例] {lines:false}
YES
```

</div>

---
layout: two-cols-header
---


### 小乐当裁判

小乐在某个比赛中当裁判。比赛规则比较奇怪，要求选手写出一个两位数，如果选手写出一个个位数和一个十位数相同的整数。例如55，那么就判定他胜利了，并输出 win。如果失败了，什么都不输出。

【输入格式】

一个整数 $n(10 \le n \le 99)$， 表示小乐拿到的纸条上写的整数。

【输出格式】

按照规则输出 win.

::left::

```[输入样例1]{lines:false}
77
```

```[输出样例1]{lines:false}
win
```

::right::

```[输入样例2]{lines:false}
10
```

```[输出样例2]{lines:false}
   
```



---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看

---
layout: cover
background: ./image/yuxiongzhang.jpg
class: text-left
---

## 第3节 双分支语句

鱼我所欲也，熊掌亦我所欲也，二者不可兼得，舍鱼而取熊掌也。——【战国·孟子】

---

### 双分支

**格式**

```cpp
if (关系表达式){
    语句块1;
} else{
    语句块2;
}
```
<br>
<br>

- 当关系表达式成立时，执行语句块；
- 关系表达式不成立时，执行语句块2。
- if--else 两个条件为互斥关系【有你没我，或者有我没你】二者只能选择一个，不能共存。

---

### 判断奇偶数

```cpp[判断奇偶数.cpp] {3-10|11-17}
int a;
cin >> a;
// 方法1
if (a % 2 == 0){
    cout << "偶数"; 
}
if (a % 2 != 0){
    cout << "奇数";
}

// 方法2
if (a % 2 == 0){
    cout << "偶数";
} else{
    cout << "奇数";
}
```
<v-clicks>

- 单分支，每一个if语句都是并列关系。if语句依次执行。
- 双分支，互斥关系。if语句成立执行，内部代码。不成立执行else语句的代码。
- 具有互斥关系的应该优先选择双分支语句。
- 双分支语句，else后面没有条件【易错点】

</v-clicks>



---
layout: two-cols-header
---

### 3087：【例16.2】 开灯

::left::

【题目描述】

小蓝家的灯是线型开关的，拉一次灯开，再拉一次灯关，未拉之前是熄灭状态。

输入一个正整数 M(1<M<100)，作为小蓝拉灯的次数，判断拉灯 M次后，灯是点亮状态还是熄灭状态。

【输入】
输入一个正整数 M作为拉灯的次数（1<M<100）。

【输出】
如果灯是点亮状态输出整数 1，如果灯是熄灭状态输出整数 0。

```[输入样例] {lines:false}
5
```

```[输出样例] {lines:false}
1
```

::right::

**使用双分支语句**

<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int m;
    cin >> m;

    if(m%2 == 0){
        cout << 0;
    }else{
        cout << 1;
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3089：练16.1 跳绳达人

::left::

【题目描述】

风之巅小学每学期都会举行跳绳比赛，比赛规定一分钟跳200次及以上就能被评为“跳绳达人”。尼克和格莱尔都是跳绳高手，每个学期都能评为“跳绳达人”。

试编一程序，输入一分钟跳绳的次数，若大于等于200次，输出“跳绳达人！”，否则输出“继续努力！”。

【输入】
一行一个整数，表示跳绳次数的值。

【输出】
一行一句话，表示跳绳的程度。

```[输入样例]{lines:false}
220
```

```[输出样例]{lines:false}
跳绳达人！
```


::right::

**使用双分支语句**

<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
      int n;
      cin >> n;
      if (n >= 200){
          cout << "跳绳达人！             ";
      }else{
          cout << "继续努力！              ";
      }
      
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3088：【例16.3】 收费

::left::

【题目描述】
乘坐飞机时，当乘客行李小于等于20公斤时，按每公斤1.68元收费，大于20公斤时，按每公斤1.98元收费，编程计算收费(保留2位小数)。

【输入】

行李重量。

【输出】

费用（保留2位小数）。

```[输入样例]{lines:false}
20.00
```

```[输出样例]{lines:false}
33.60
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    double a;
    cin >> a;
    if (a <= 20){
      printf("%.2f", 1.68 * a);
    } else{
      printf("%.2f", 1.98 * a);
    }
      
    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 3092：【例17.1】 双面打印

::left::

为了方便小蓝的学习，妈妈会把老师发放的材料打印出来。而为了环保，妈妈一般都进行双面打印，也就是一张纸的正反面都打印出相应的内容。举个例子来说：如果一份电子材料有 3 页，那么需要 2张纸进行打印；如果一份电子材料有 4页，那么还是需要 2张纸进行打印。现在已经知道了一份电子版的学习材料的页数 N，你能帮小蓝计算一下需要几张纸吗？

【输入】
整数 N(0≤N≤1000)，代表一份电子版的学习材料的页数。

【输出】
双面打印所需纸的张数。

```[输入样例] {lines:false}
7
```

```[输出样例] {lines:false}
4
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int n;
    cin >> n;
    if (n % 2 == 0){
        cout << n/2;
    } else{
        cout << n / 2 + 1;
    }
      
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3098：【例18.1】 睡眠

::left::

一个人只有每天睡眠时间到达 8小时才算是睡够的。现在统计出某个人的中午睡觉时间 x分钟，晚上睡觉时间 y小时，请你计算他是否睡眠充足。

已知，中午睡觉 1分钟相当于晚上睡觉 3分钟， 8小时是以晚上睡觉时间为标准。

【输入】两个整数 x (0≤x≤1000),y(0≤y≤7)，分别表示中午睡觉的分钟数和晚上睡觉的小时数。

【输出】如果睡眠时间充足，输出"Yes"；否则输出"No"。

```[输入样例] {lines:false}
40 6
```

```[输出样例] {lines:false}
Yes
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int x, y, s;

    cin >> x >> y;
    s = 3*x / 60 + y;

    if (s >= 8){
        cout << "Yes";
    } else{
        cout << "No";
    }
      
    return 0;
}
```

</div>




---
layout: two-cols-header
---

### 3100：【例18.3】 卡牌游戏

::left::

有一种卡牌游戏，玩家有无数张卡牌，每张卡片都写着一个正整数 a 表示这张卡牌能对敌人造成的伤害值，即打出这张卡牌会使敌人的血量减少 a 。已知敌人的血量为 b
，当敌人的血量小于等于 0时，玩家就取得了胜利。请问玩家至少要使用多少张卡牌，才能取得胜利。

【输入】
输入有两个空格隔开的正整数 $a, b(a \le a, b \le 10^9)$。

【输出】
输出一行，包含一个整数，表示该玩家至少要使用的牌数。

```[输入样例] {lines:false}
3 7
```

```[输出样例] {lines:false}
3
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    if (b % a == 0){
        cout << b/a;
    } else{
        cout << b/a + 1;
    }
      
    return 0;
}
```

</div>


---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战
---
layout: two-cols-header
---

### [GESP202406 一级] 立方数

::left::

小杨有一个正整数 n，他想知道 n 是否是一个立方数。一个正整数 n 是立方数当且仅当存在一个正整数 $x$ 满足 $x \times x \times x = n$

【输入格式】第一行包含一个正整数 n。

【输出格式】如果正整数 n 是一个立方数，输出 Yes，否则输出 No。

```[输入样例1] {lines:false}
8
```
```[输出样例1] {lines:false}
yes
```

```[输入样例2] {lines:false}
9
```
```[输出样例] {lines:false}
no
```

::right::

说明/提示

对于样例 1，存在正整数 2 使得 $8=2 \times 2 \times 2$，因此 8 为立方数。

对于样例 2，不存在满足条件的正整数，因此 9 不为立方数。

对于全部数据，保证有 1≤n≤1000。



---

### 20220902成绩判定 
 
给定一门课的考试分数，如果分数大于等于60，则该门课成绩合格，记为"P", 否者成绩不合格，记为"F"。 

【输入】

一个整数s，表示这门课的分数.(0 ≤ s ≤ 100)

【输出】

如果成绩合格，输出字母P，否者输出字母F。 

<div class='w-1/2'>

```[输入样例] {lines:false} 
59
```

```[输出样例] {lines:false}
F  
```
</div>

---

### 3101：练18.1 还要等多久

【题目描述】

晶晶又想打电话给贝贝，可是这次他碰到了另一个问题。晶晶不想打扰贝贝课，也不想才刚打通电话她就要上课去了，因此他决定一定要在刚好 25分钟的时候打电话给她。给你现在的时间的分钟，请你帮他算算看还要等多久才能打电话给贝贝？

【输入】
输入只有一行，包含现在时间的分钟 m(0≤m≤59)。

【输出】

输出还要等几分钟晶晶才能打电话。

<div class='w-1/2'>

```[输入样例] {lines:false} 
20
```

```[输出样例] {lines:false}
5 
```
</div>


---
layout: two-cols-header
---

::left::

### 莱西2023402装苹果

【题目描述】

已知每个篮子可以装 b个苹果，问装下a 个苹果至少需要多少个篮子。

例如：14 个苹果，每个篮子能装 3 个苹果，则需要 5 个篮子。每个篮子能装 2 个苹果，则需要 7 个篮子。

【输入格式】

输入两个正整数 a, b ，分别表示苹果总数和每篮能装的苹果数，以空格隔开。

【输出格式】

输出一个数，表示需要的篮子数量。

【数据范围】

对于 30% 的数据， $1 \le a,b \le100$；对于100%的数据，  $1\le a, b \le100000$；

::right::

```[输入样例] {lines:false}
16 3
```
```[输出样例] {lines:false}
6
2
```

---
layout: two-cols-header
---

### 莱西2025402秋游

::left::

四年级五班的老师和学生集体去森林公园秋游，森林公园的摆渡车每车可以坐8个人，请输入老师和学生的总人数，计算需要多少辆摆渡车。

【输入格式】

一行一个整数N（10 < N < 50），代表人数。

【输出格式】

输出一行一个整数，表示摆渡车的数量。

::right::

```[输入样例] {lines:false} 
40
```

```[输出样例] {lines:false}
5
```

```[输入样例] {lines:false} 
42
```

```[输出样例] {lines:false}
6
```




---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看

---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第4节 多分支语句

---

### 多分支

**格式**


```cpp
if(关系表达式1){
	  语句块1;
} else if (关系表达式2){
	  语句块2;
} else if(关系表达式3){
	  语句块3;
} else if(关系表达式4){
	  语句块4;
} else{
	  语句块5;
}
```
<br>

- 关系表达式1成立，执行语句块1；后续关系表达式不再判断，多分支语句结束。
- 关系表达式1不成立，关系表达式2成立，执行语句块2；后续关系表达式不再判断，多分支语句结束。
- 关系表达式1，2不成立，关系表达式3成立，执行语句块3；后续关系表达式不再判断，多分支语句结束。
- 关系表达式1，2，3不成立，关系表达式4成立，执行语句块4；后续关系表达式不再判断，多分支语句结束。
- 关系表达式1，2，3，4不成立，执行语句块5，多分支语句结束。



---
layout: two-cols
---
### 分支语句比较

<br>

- 单分支语句：每一个判断都是独立，互不影响，是并列关系，按照从上到下执行。
- 双分支语句：两个判断互为对立面，是互斥关系。一个存在，另一个一定不存在。只能执行其中一个。
- 多分支语句：多个分支为互斥关系，不可能同时执行两个判断，一旦一个判断成立，后续判断不再执行，语句结束。

::right::

```cpp
if (条件){
	  语句块；
}

if(条件){
	  语句块;
} else{
	  语句块;
}

if(条件){
	  语句;
} else if (条件){
	  语句;
} else if(条件){
	  语句;
} else if(条件){
	  语句;
} else{
	  语句;
}

```



---
layout: two-cols-header
---

###  3108：练19.1  整数大小比较

::left::

【题目描述】

输入两个整数，比较它们的大小。若x>y，输出`>`；若x=y，输出`=`；若x<y，输出`<`。

【输入】

一行，包含两个整数x和y，中间用单个空格隔开。

【输出】

一个字符。若x>y，输出 > ；若x=y，输出 = ；若x<y，输出 <。

```[输入样例]{lines:false}
1000 100
```

```[输出样例]{lines:false}
>
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){

    int x, y;
    cin >> x >> y;

    if (x > y) cout << ">";
    else if (x == y) cout << "=";
    else cout << "<";
    
    return 0;
}
```

</div>




---
layout: two-cols-header
---

### 按要求输出  

::left::

你的程序将接收到 'a', 'b', 'c' 中的一个字符。接受字符 'a' 时，输出 "It is good", 接收到字符 'b' 时，输出 "OMG", 接收到字符 'c' 时，输出 "Yes!"

【输入格式】

输入包含一个字符 c (必然是 'a'、'b' 或 'c' 中的一个)

【输出格式】

- 输入的字符是 'a'， 输出 "It is good";
- 输入的字符是 'b'， 输出 "OMG";
- 输入的字符是 'a'， 输出 "YES";


```[输入样例1]{lines:false}
a
```

```[输出样例1]{lines:false}
It is good
```

::right::

```[输入样例2]{lines:false}
c
```

```[输出样例2]{lines:false}
Yes!
```


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){ 
    char c;
    cin >> c;

    if (c == 'a'){
        cout << "It is good";
    } else if (c == 'b'){
        cout << "OMG";
    } else{
        cout << "Yes";
    }
    
    return 0;
}
```

</div>




---
layout: two-cols-header
---

### 3110：练19.3  比大小

::left::


输入一个正方形的边长（a）及一个长方形的长与宽（b、c），然后比较两个图形的面积。如果长方形面积大，输出 "RECTANGLE"；如果正方形面积大，输出 "SQUARE"，如果一样大，输出 "SAME"。

【输入】输入正整数 a,b,c(0<a,b,c≤1000)，分别代表正方形的边长和长方形的长与宽。

【输出】

如果长方形面积大，输出 "RECTANGLE"。

如果正方形面积大，输出 "SQUARE"。

如果一样大，输出 "SAME"。



```[输入样例] {lines:false}
5 4 6
```

::right::

```[输出样例] {lines:false}
SQUARE
```


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int a, b, c;
    cin >> a >> b >> c;
    int s1 = a * a;
    int s2 = b * c;

    if(s1 > s2){
        cout << "SQUARE";
    } else if (s1 < s2){
        cout << "RECTANGLE";
    } else{
        cout << "SAME";
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

::left::

### 3111：练19.4  骑车与走路

在清华校园里，没有自行车，上课办事会很不方便。但实际上。并非去办任何事情都是骑车快,因为骑车总要找车、开锁、停车、锁车等,这要耽误一些时间。假设找到自行车，开锁并骑上自行车的时间为27秒；停车锁车的时间为23秒；步行每秒行走1.2米，骑车每秒行走3.0米。请判断走不同的距离去办事,是骑车快还是走路快。如果骑车快，输出一行"Bike"；如果走路快，输出一行"Walk"；如果一样快，输出一行"All"。

【输入】

输入一行，包含一个整数，表示一次办事要行走的距离,单位为米。

【输出】

输出一行,如果骑车快,输出一行"Bike";如果走路快,输出一行"Walk";如果一样快,输出一行"All"。

::right::

```[输入样例] {lines:false}
120
```

```[输出样例] {lines:false}
Bike
```


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int s;
    cin >> s; 
    double t1 = 27 + 23 + s/3.0; // 自行车的是时间
    double t2 = s/1.2;  // 走路的时间

    if (t1 < t2){
        cout << "Bike";
    } else if (t1 > t2){
        cout << "Walk";
    } else{
        cout << "All";
    }
	
    return 0;
}
```

</div>



---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战

---

### 20221203判断是否存在重复的数 


给定3个数，判断是否存在2个数相等，如果存在输出"YES", 否者输出"NO"。 

【输入】

1 行，包含3个整数，以空格分隔。 

【输出】

按照题目要求输出结果

<div class='w-1/2'>

```[输入样例] {lines:false} 
2 7 2
```

```[输出样例] {lines:false}
YES
```
</div>

---

### 3104：练18.4 计算邮资

【题目描述】

根据邮件的重量和用户是否选择加急计算邮费。计算规则：重量在1000克以内(包括1000克), 基本费8元。超过1000克的部分，每500克加收超重费4元，不足500克部分按500克计算；如果用户选择加急，多收5元。

【输入】

输入一行，包含整数和一个字符，以一个空格分开，分别表示重量（单位为克）和是否加急。如果字符是y，说明选择加急；如果字符是n，说明不加急。

【输出】

输出一行，包含一个整数，表示邮费。

<div class='w-1/2'>

```[输入样例] {lines:false} 
1200 y
```

```[输出样例] {lines:false}
17  
```
</div>

---
layout: two-cols-header
---

### 20230303. 成绩等级转换

::left::

小明想将自己的百分制成绩转换为等级制，请你帮他完成这样的转换。转换规则为：

A.90-100 B.77-89 C.67-76 D.60-66 E.0-59

【输入】

一个0 - 100 的整数

【输出】

输出转换后的等级，一个A-E的大写字母。


::right::

```[输入样例1] {lines:false} 
85
```

```[输出样例1] {lines:false}
B 
```

```[输入样例1=2] {lines:false} 
62
```

```[输出样例2] {lines:false}
D
```

---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看


--- 
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 第5节 条件之间的关系——逻辑运算符


---

### 逻辑运算符

**逻辑值**: true 、false

**逻辑运算符**: 关于真假的运算。即关于逻辑值【true 和 false】的运算。

```cpp
// 声明bool变量
bool t1 = true, t2 = true, f1 = false, f2 = false;

// 与运算
cout << t1 && t2 << endl;
cout << t1 && f1 << endl;
cout << f1 && t1 << endl;
cout << f1 && f1 << endl;

// 或运算
cout << t1 || t2 << endl;
cout << t1 || f1 << endl;
cout << f1 || t1 << endl;
cout << f1 || f1 << endl;

// 非运算
cout << !t1 << endl;
cout << !f1 << endl;
```

---

### 逻辑运算真值表

|<kbd>P</kbd>|<kbd>Q</kbd>|<kbd>P&&Q</kbd>|<kbd>P\|\|Q</kbd> | <kbd>!P</kbd> |
|---|---|--|----|---|
|true|true|true|true|false|
|true|false|false|true|false|
|false|true|false|true|true|
|false|false|false|false|true|

**与运算**: 两个条件都是真的，才是真的。

**或运算**: 其中有一个条件是真的，就是真的。

**非运算**: 取反运算。原来是真的，取反后是假的；原来是假的，取反后是真的。

---

### 逻辑运算使用场景

一般不会直接使用逻辑值之间的逻辑运算，通常是结合关系表达式进行逻辑运算。换句话说，就是通常是关系表达式之间的逻辑运算。

- 判断一个数是否在某个范围内
- 字母的大小写判断
- 同时满足某个条件 或满足几个条件 等

<br>

```cpp[判断一个数是否是两位数.cpp]
int a;
cin >> a;

if (a >= 10 && a <= 99){
    cout << "yes";
}else {
    cout << "no";
}
```
---

### 运算符的优先级


最常用到的运算符包括三类：算术运算符、比较运算符、逻辑运算符。它们之间是可以进行混合运算的，在混合运算时，并不是从左向右依次运算的；而是按照优先级从高向底运算。

1. ()
2. !
3. *、/、%
4. +、-
5. \>、<、>=、<=
6. ==、!=
7. &&
8. ||
9. =

- 如果忘记优先级的次序，对于先运算的可以加括号，后运算的不加括号。因为括号内部的优先级最高。
- 赋值号的优先级最低，做完其他运算以后，最后赋值。

---

### 选一选

我们已经学习了⼀些 C++ 语⾔中 与 或 非 的运算，请选择下面逻辑运算的结果为true的运算。

A、2 > 1 && true 

B、1 >= 1 || false

C、1 >= 1 && false

D、1 < 3 && (2 > 3 || 1 < 2)

F、1 <= 3 && 2 > 3 && 1 < 2


---

### 判断字符的类别

<svg  width="800" height="80">

  <line x1="5" y1="50" x2="773" y2="50" stroke="green" stroke-width="2" />
  <circle cx="5" cy="50" r="5" fill="black" />
  <circle cx="293" cy="50" r="5" fill="red" />
  <circle cx="347" cy="50" r="5" fill="red" />
  <circle cx="395" cy="50" r="5" fill="orange" />
  <circle cx="545" cy="50" r="5" fill="orange" />
  <circle cx="587" cy="50" r="5" fill="blue" />
  <circle cx="737" cy="50" r="5" fill="blue" />

  <text x="293" y="75" font-family="Arial" font-size="5" fill="red" text-anchor="middle">'0'</text>
  <text x="347" y="75" font-family="Arial" font-size="5" fill="red" text-anchor="middle">'9'</text>
  <text x="395" y="75" font-family="Arial" font-size="5" fill="orange" text-anchor="middle">'A'</text>
  <text x="545" y="75" font-family="Arial" font-size="5" fill="orange" text-anchor="middle">'Z'</text>
  <text x="587" y="75" font-family="Arial" font-size="5" fill="blue" text-anchor="middle">'a'</text>
  <text x="737" y="75" font-family="Arial" font-size="5" fill="blue" text-anchor="middle">'z'</text>

  <text x="5" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">0</text>
  <text x="293" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">48</text>
  <text x="347" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">57</text>
  <text x="395" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">65</text>
  <text x="545" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">90</text>
  <text x="587" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">97</text>
  <text x="737" y="35" font-family="Arial" font-size="5" fill="purple" text-anchor="middle">122</text>  

</svg>


**核心思想** ：判断字符是否在某个范围内。例如判断一个字符c是否是大写字母，可以判断字符c的ASCII码是否在65~90之间。 

```cpp
char c;
cin >> c;
// 判断是否是大写字母
if (c >= 'A' && c <= 'Z') cout << "大写字母";
// 判断是否是小写字母
if (c >= 'a' && c <= 'z') cout << "小写字母";
//  判断是否是数字
if (c >= '0' && c <= '9') cout << "数字";
```
<br>

- 一般不直接使用ASCII码进行比较，不容易记忆，可读性也差。
- 字符可以进行比较运算，因为本质是数字。
- 判断条件要写成c >= 'A' && c <= 'Z'， 不要直接写成 'A' <= c <= 'Z', C++不支持此语法。

---
layout: two-cols-header
---

::left::

### 判断字符的类别


**标准库\<cctype>库**

|函数| 作用|
|---|---|
|isalpha( c )|判断是否为英文字母（大写或小写）|
|isdigit( c )|判断是否为数字（0 ~ 9）|
|isalnum( c )|判断是否为字母或数字|
|islower( c )|判断是否为小写字母|
|isupper( c )|判断是否为大写字母|


::right::

<br>

```c [使用库函数，判断字符类型.cpp]
char c;
cin >> c;

// 判断大写字母

if(isupper(c)){
    cout << "大写字母";
}

// 判断小写字母
if(islower(c)){
    cout << "小写字母";
}

// 判断数字
if(isdigit(c)){
    cout << "数字";
}
```
<br>

- **注意** 由于使用了万能头文件\<bits\stdc++.h>，因此，无需包含 \<cctype> 头文件。

---
layout: two-cols-header
---

###  20210905 数字判断

::left::

输入一个字符，如果输入的字符是数字，输出yes,否则输出no 

【输入】 一个字符

【输出】如果输入的字符是数字，输出yes，否则输出no 
 
```[输入样例1]{lines:false}
5
```

```[输出样例1]{lines:false}
A
```

```[输入样例2]{lines:false}
yes
```

```[输出样例2]{lines:false}
no
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){

    char a;
    cin >> a;
    if (a >= '0' && a <= '9'){
      cout << "yes";
    }else{
      cout << "no";
    }
    
    
    return 0;
}
```

</div>



---
layout: two-cols
---


###  20211203字符判断 


对于给定的字符，如果该字符是大小写字母或者数字，输出YES, 否则输出NO 

【输入】 一个字符

【输出】 按照题目要求输出YES或者NO 


<table>
<tbody>

<tr>
<td>

```[输入样例1]{lines:false}
A
```

</td>

<td>

```[输出样例1]{lines:false}
YES
```

</td>

</tr>

<tr>
<td>

```[输入样例2]{lines:false}
a
```

</td>

<td>

```[输出样例2]{lines:false}
YES
```

</td>


</tr>

<tr>
<td>

```[输入样例3]{lines:false}
1
```

</td>

<td>

```[输出样例3]{lines:false}
YES
```

</td>

</tr>
</tbody>
</table>


::right::


<table>
<tbody>

<tr>
<td>

```[输入样例4]{lines:false}
*
```

</td>

<td>

```[输出样例4]{lines:false}
NO
```

</td>

</tr>


</tbody>

</table>


<v-click>

```c [题解1]
char a;
cin >> a;

if (c >= 'A' && c <= 'Z' || c >= 'a' && c <= 'z' || c >= '0' && c <= '9'){
    cout << "YES";
} else{
    cout << "NO";
}
```

</v-click>

<v-click>

```c [题解2] {|4|}
char a;
cin >> a;

if (isalnum(a)){
    cout << "YES";
} else{
    cout << "NO";
}
```

</v-click>


---
layout: two-cols-header
---

###  20220303小写字母的判断

::left::

输入一个字符，判断是否是英文小写字母，即是否是a-z中的一个。

【输入】 

一个字符。

【输出】 

如果是英文小写字母，则输出yes，否者输出no。 

```[输入样例] {lines:false}
k 
```
```[输出样例] {lines:false} 
Yes 
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    char c;
    cin >> c;

    if (c >= 'a' && c <= 'z'){
      cout << "yes";
    }else{
      cout << "no";
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

###  20230603大写字母的判断

::left::

输入一个字符，判断是否是英文大写字母，即是否是A-Z中的一个。 

【输入】 一个字符。 

【输出】 如果是英文大写字母，则输出YES，否者输出NO。 


```[输入样例] {lines:false}
K 
```
```[输出样例] {lines:false} 
YES 
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    char c;
    cin >> c;
    
    if (isupper(c)){
      cout << "YES";
    }else{
      cout << "NO";
    }
      
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 20230903有一门课不及格的学生

::left::

给出一名学生的语文和数学成绩，判断他是否恰好有一门课不及格（成绩小于60分）。 

【输入】 

一行，包含两个在0到100之间的整数，分别是该生的语文成绩和数学成绩。 

【输出】

若该生恰好有一门课不及格，输出1；否则输出0。 


```[输入样例] {lines:false}
50 80
```
```[输出样例] {lines:false} 
 1
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int a, b;
    cin >> a >> b;
    if ((a < 60 && b >= 60) || (a >= 60 && b < 60)){
      cout << 1;
    }else {
      cout << 0;
    }
    
    return 0;
}
```

</div>



---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战

---

### 3135：练22.4  三角形判断

【题目描述】

现在有三个正整数，分别表示三条线段的长度，请判断这三条线段能否构成一个三角形。

【输入】
输入共一行，包含三个正整数 a,b,c (1≤a,b,c≤100)，分别表示三条线段的长度，数与数之间以一个空格分开。

【输出】

如果能构成三角形，则输出"yes"，否则输出"no"。

<div class='w-1/2'>

```[输入样例] {lines:false}
3 4 5
```
```[输出样例] {lines:false} 
 yes
```

</div>

---

### 3112：练19.5  判断生肖

【题目描述】

我们中国人对老鼠的感情可不一般，鼠是中国传统十二生肖之首。那么 2020年出生的“20后”是否都是“鼠宝宝"呢？其实不是，2020年 1月 1日 ～ 1月 24日出生的“20后”，仍然是“猪宝宝"，因为他们出生在农历己亥猪年；大年初一（1月 25日）及之后出生的“20后”才是“鼠宝宝”。那么接下来请你判断一下，以下生日的宝宝是“猪宝宝”还是“鼠宝宝”？

【输入】

符合常识的两个空格分隔的整数 month,day，分别代表宝宝出生的月份及日子。(1≤month≤12,1≤day≤31)

【输出】

若是“猪宝宝”请输出 "Pig"；若是“鼠宝宝”请输出 "Mouse"。

<div class='w-1/2'>

```[输入样例] {lines:false}
1 1
```
```[输出样例] {lines:false} 
Pig 
```

</div>


---
layout: two-cols-header
---

### 四位数有偶数位吗？

请你设计一个程序，判断对于任意一个给定的四位正整数，其中是否存在一个数位上是偶数。（提示：偶数是除以2余数为0的数）

【输出格式】

输入包含一个四位正整数$n (0 \le n \le 9999)$

【输出格式】

输出为一行，如果n的千位、百位、十位、个位中的任何一个为偶数，则输出YES, 否则输出NO。

::left::

```[输入样例] {lines:false}
9999
```
```[输出样例] {lines:false} 
No
```

::right::

```[输入样例] {lines:false}
1234
```
```[输出样例] {lines:false} 
YES
```


---
layout: cover
class: text-center
background: https://cover.sli.dev
---

## 第6节 算法
---

### 最值

<br>

- 最大值： 首先设第一个数为最大值；然后，最大值跟第二个数比较，如果第二个数比最大值大，那么，第二个数为最大值；再将最大值跟第三个数比较，如果第三个数比最大值大，那么第三个数为最大值。
- 最小值： 首先设第一个数为最小值；然后，最小值跟第二个数比较，如果第二个数比最小值小，那么，第二个数为最小值；再将最大值跟第三个数比较，如果第三个数比最小值小，那么第三个数为最小值。

<MinMaxFinder />

---
layout: two-cols-header
---

### 20220603最小的数

::left::

依次输入3个整数a、b、c,将a、b、c中的最小值输出。

【输入】一行3个整数a、b、c，以空格分隔。 $0 < a,b,c <10^8$  

【输出】1个整数，即3个整数的最小值。


```[输入样例] {lines:false}
2 3 2
```
```[输出样例] {lines:false} 
2
```

::right::

<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int a, b, c, min_v;
    cin >> a >> b >> c;

    min_v = a;

    if (min_v > b) min_v = b;
    if (min_v > c) min_v = c;
    
    cout << min_v;
      
    return 0;
}
```

</div>



---

### 排序

**核心思想** : 找到最值放到最后面

- 从大到小排序：
  - 比较第一个数跟第二个数，如果第一个数大于第二个数，互换位置。 第二个数就是前两个数的最大值。
  - 比较第二个数跟第三个数，如果第二个数大于第三个数，互换位置。 第三个数就是前三个数的最大值。
  - 一直比较完最后一个数。最后一个数就是最大的数。
  - 对剩余序列，即出去最后一个数。进行以上步骤，当剩余序列的长度为0时，排序完成。


以上排序的步骤，实际是冒泡排序。 


---

### 冒泡排序

<div class="mt-6 flex justify-center">
  <!-- 自定义初始数字数组和动画间隔时间(毫秒) -->
  <SortVisualizer 
    :initialData="[88, 12, 55]" 
    :speed="200" 
  />
</div>

---
layout: two-cols-header
---

### 20220903简单排序

::left::

依次输入3个整数a、b、c,将他们从小到大的顺序输出。

【输入】

一行3个整数a、b、c，以空格分隔。 $0 < a,b,c < 10^8$

【输出】

一行3个整数，即将a、b、c从小到大排序的3个整数，整数之间以一个空格分隔。


```[输入样例] {lines:false}
10 5 20
```
```[输出样例] {lines:false} 
5 10 20
```

::right::

<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int a, b, c;
    cin >> a >> b >> c;

    if (a > b) swap(a, b);
    if (b > c) swap(b, c);
    if (a > b) swap(a, b);

    cout << a << " " << b << " " << c;
      
    return 0;
}
```

</div>



---

### 计费问题

<br>

1. 超额累进（分段累加 / 切蛋糕式）

- 核心解释：把总量按区间切分成几段，每一段只用自己所在区间的单价计算，最后把各段的费用加起来。哪怕总量涨得再高，前面低档位的部分依然享受原来的单价，不会受到影响。
- 数学逻辑：总费用 = 第1段用量×单价1 + 第2段用量×单价2 + ...
- 常见场景：个人所得税、阶梯水电费、出租车里程费、快递超重费。

<br>

2. 整体跳档（全量算 / 一刀切式）

- 核心解释：也叫“全额累进”。只看总量最终落在了哪个区间，一旦跨过分界线，全部数量（包括前面原本在低区间的部分）统一按新档位的单价重新计算。
- 数学逻辑：总费用 = 总用量 × 最终所在档位的单价
- 常见场景：批发阶梯报价、团购折扣、景区团体票、部分航空行李收费。



---
layout: two-cols-header
---

::left::

### 3104：练18.4 计算邮资

根据邮件的重量和用户是否选择加急计算邮费。计算规则：重量在1000克以内(包括1000克), 基本费8元。超过1000克的部分，每500克加收超重费4元，不足500克部分按500克计算；如果用户选择加急，多收5元。

【输入】输入一行，包含整数和一个字符，以一个空格分开，分别表示重量（单位为克）和是否加急。如果字符是y，说明选择加急；如果字符是n，说明不加急。

【输出】输出一行，包含一个整数，表示邮费。

```[输入样例]{lines:false}
1200 y
```
```[输出样例]{lines:false}
17
```

::right::

<div v-click>

```c [题解.cpp] {maxHeight:'480px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int a, s;
    char c;
    cin >> a >> c;
    
    if (a <= 1000){
        s = 8;
    } else if((a-1000)%500 == 0){
        s = 8 + ((a-1000)/500) * 4;
    } else{
        s = 8 + ((a-1000)/500 + 1) * 4;
    }
    /*
    if (a <= 1000){
        s = 8;
    } else{
        s = 8 + ceil((a-1000)/500.0) * 4;
    }
    */
    if (c == 'y'){
        s = s + 5;
    } 
    cout << s;
    
    return 0;
}
```

</div>


---
layout: two-cols
---

###  3125：练21.2  邮寄包裹


邮局对邮寄包裹有如下规定：若包裹的重量超过 30千克，不予邮寄，对可以邮寄的包裹每件收手续费 0.2元，再加上根据下表按重量 x 计算的结果。

|重量(千克)	| 收费标准(元/公斤)|
|-----------|----------------|
|x≤10 |0.80 |
|10<x≤20|0.75|
|20<x≤30|0.70|

请你编写一个程序，输入包裹重量，输出所需费用或"Fail"表示无法邮寄。

【输入】输入一个整数 x，表示包裹的重量（单位：千克）。(0<x≤100)

::right::

【输出】输出对应的费用（答案保留 2位小数）或"Fail"表示无法邮寄。

```[输入样例]{lines:false}
7
```
```[输出样例]{lines:false}
5.80
```


<div v-click>

```c [题解.cpp]
int x;

cin >> x;

if (x > 30){
    cout << "Fail";
} else if (x > 20){
    printf("%.2f", (x-20) * 0.70 + 10*0.75 + 10 *0.80 +0.2);
} else if (x > 10){
    printf("%.2f", (x-10) * 0.75 + 10 *0.80 + 0.2);
} else {
    printf("%.2f", x *0.80 + 0.2);
}
```

</div>



---
layout: two-cols-header
---

::left::

###  3128：练21.5  打车费用

周末，格莱尔和爸爸打车到游乐园玩。打车计价方案为：2千米以内起步是6元；超过2千米后按1.8元/千米计价；超过10千米后在1.8元/千米的基础上加价50%。此外，停车等候则按时间计费：每3分钟加收1元（注：不满3分钟不计费）。

【输入】

2个整数，分别表示行车路程和停车时间。

【输出】

1个数，表示费用。


```[输入样例]{lines:false}
1 3
```
```[输出样例]{lines:false}
7
```


::right::


<div v-click>

```c [题解.cpp]
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int a, b;
    double c;
    cin >> a >> b;

    if (a <= 2){
        c = 6;
    } else if (a <= 10){
        c = 6 + (a-2)*1.8;
    } else{
        c = 6 + (10-2)*1.8 + (a-10)*(1.8+1.8*0.5);
    }

    if (b < 3){
        cout << c;
    } else {
        cout << c + (b/3);
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

###  3088：【例16.3】 收费

::left::

乘坐飞机时，当乘客行李小于等于20公斤时，按每公斤1.68元收费，大于20公斤时，按每公斤1.98
元收费，编程计算收费(保留2位小数)。

【输入】

行李重量。

【输出】

费用（保留2位小数）。


```[输入样例]{lines:false}
20.00
```
```[输出样例]{lines:false}
33.60
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    double a;
    cin >> a;
    if (a <= 20){
      printf("%.2f", 1.68 * a);
    } else{
      printf("%.2f", 1.98 * a);
    }
      
    return 0;
}
```

</div>



---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看



---
layout: cover
class: text-center
background: https://cover.sli.dev
---


# 第三章 循环语句

---
layout: cover
class: text-center
background: https://cover.sli.dev
---

## 第1节 for循环
---
layout: two-cols
---

### for 循环执行格式


<br>

<div class="w-3/4 mx-auto">

```cpp
for (头部【初始化】; 判断部分; 结尾部分){
    循环主体;
}

for (int i = 0; i < 3; i++){
    cout << "hello" << endl;
}
```

</div>

::right::

**第一次循环**

- 初始条件
- 判断部分
- 循环主体
- 结尾部分

**第二次循环**

- 判断部分
- 循环主体
- 结尾部分




---

### for 循环执行顺序

<br>
<ForLoopVisualizer />

<!--
1: 正常演示
2：改变数字
3：倒序演示

-->


---

### 循环输出

<br>

你能用for循环，输出10行 "hello world" 吗？

<br>

<v-click>

```cpp {5-7|all}
#include <bits/stdc++.h>
using namespace std;
int main(){

    for (int i = 0; i < 10; i++){
        cout << "hello world";
    }

    return 0;
}
```

</v-click>

---
layout: two-cols-header
---

###  3143：【例24.1】 重要的话说 n 遍

::left::

输入一个整数 n，然后输出 n遍"I'm gonna WIN!"。

【输入】

输入只有一行，其中含有一个正整数n(1≤n≤10)。

【输出】

输出 n 行"I'm gonna WIN!"。


```[输入样例]{lines:false}
2
```
```[输出样例]{lines:false}
I`m gonna WIN!
I`m gonna WIN!
```


::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int n;
    cin >> n;

    for (int i = 0; i < n; i++){
        cout << "I'm gonna WIN!" << endl;
    }
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

###  3148练24.3 循环输出

::left::

输入一个正整数n(1≤n≤100000)。输出1, 2, 3, ..., n。
每行一个数字。

【输入】

输入一行，一个正整数n。

【输出】

输出共n行，每行一个数字，第i行包含一个整数i。

```[输入样例]{lines:false}
2
```
```[输出样例]{lines:false}
1
2
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int n;

    cin >> n;

    for(int i = 1; i <= n; i++){
        printf("%d\n", i);
    }
      
    return 0;
}
```

</div>


---
layout: two-cols-header
---

###  3149：【例25.1】 不说脏话

::left::

有一天小明说脏话时被老师听到了，结果被罚在黑板上写 n 遍"I don't say swear words!"。

【输入】

输入只有一行，其中含有一个正整数 (1≤n≤10)，代表被罚写的次数。

【输出】

输出 n 行"I don't say swear words!"。


```[输入样例]{lines:false}
2
```
```[输出样例]{lines:false}
I don`t say swear words!
I don`t say swear words!
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int n;
    cin >> n;

    for (int i = 0; i < n; i++){
        cout << "I don't say swear words!" << endl;
    }
      
    return 0;
}
```

</div>


---

### 字符与循环

<svg  width="800" height="80">

  <line x1="5" y1="50" x2="773" y2="50" stroke="green" stroke-width="2" />
  <circle cx="5" cy="50" r="5" fill="orange" />
 
  <circle cx="395" cy="50" r="5" fill="orange" />
  <circle cx="545" cy="50" r="5" fill="orange" />


  
  <text x="395" y="75" font-family="Arial" font-size="5" fill="orange" text-anchor="middle">'A'</text>
  <text x="545" y="75" font-family="Arial" font-size="5" fill="orange" text-anchor="middle">'Z'</text>
 
  <text x="5" y="35" font-family="Arial" font-size="5" fill="white" text-anchor="middle">0</text>

  <text x="395" y="35" font-family="Arial" font-size="5" fill="white" text-anchor="middle">65</text>
  <text x="545" y="35" font-family="Arial" font-size="5" fill="white" text-anchor="middle">90</text>

</svg>

<v-click> cout  << (char)('A' + 1) << endl; </v-click>
<br>
<v-click> cout  << char('A' + 1) << endl; </v-click>

<v-click>

```cpp [方法1.cpp]
for (int i = 0; i < 26; i++){
    cout << (char)('A' + i) << endl;
}
```

</v-click>

<v-click>

**char类型与int类型相加，首先将char类型转换为int类型，然后再相加。结果为int类型，因此需要将结果转化为char类型，然后输出。**

</v-click>

<v-click>

```cpp [方法2.cpp]
for (char i = 'A'; i <= 'Z'; i++){
    cout << i << endl;
}
```

</v-click>

---
layout: two-cols-header
---

###  3144【例24.2】 26个兄弟姐妹1

::left::

26个字母26枝花，26个兄弟姐妹是一家。

试编一程序，按字典顺序输出26个小写英文字母。

说明：字典顺序指A B C D......X Y Z a b c d......x y z。

【输入】

无

【输出】

一行，按字典顺序输出26个小写英文字母。


```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
a b c d e f g h i j k l m n o p q r s t u v w x y z
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    for (char a = 'a'; a <= 'z'; a++){
        cout << a << " ";
    }
      
    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 3150【例25.2】 26个兄弟姐妹2

::left::

26个字母26枝花，26个兄弟姐妹是一家，大写字母与小写字母不分家。试编一程序，按顺序输出26个小写英文字母，再按逆序输出26个大写字母。

【输入】

无

【输出】

2行，第一行按顺序输出26个小写英文字母。第二行按逆序输出26个大写字母。


```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
a b c d e f g h i j k l m n o p q r s t u v w x y z
Z Y X W V U T S R Q P O N M L K J I H G F E D C B A
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    for (int i = 0; i < 26; i++){
        cout << (char)(i + 'a') << " ";
    }

    cout << endl;

    for (int i = 25; i >= 0; i--){
        cout << (char)(i + 'A') << " ";
    }
     
    return 0;
}
```

</div>



---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战
---

### 3152：练25.1 打老虎

一二三四五，上山打老虎；老虎不在家，打只小松鼠；松鼠有几只？一二三四五。

在屏幕上输出1∼5这几个数字。

【输入】

无。

【输出】

输出为5行，每行一个数。

<div class='w-1/2'>

```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
1
2
3
4
5
```

</div>
---

### 3155：【例26.1】 人类的本质

人类的本质是复读机，人类的本质是复读机，人类的本质是复读机.......现在给定一个小写字母和次数，请输出这个字母指定次数。

【输入】

第一行一个小写字母。

第二行一个数字 n，表示次数。

【输出】

输出这个字母 n次。


<div class='w-1/2'>

```[输入样例]{lines:false}
a
2
```
```[输出样例]{lines:false}
aa
```

</div>

---

### 输出n到m之间所有的字符

一天小乐想测试你，是否可以输出第n个到第m之间的所有小写字母

【输入格式】

输入两个整数 $n, m (1\le n < m \le 26)$.

【输出格式】

输出 n 到 m 之间所有的字符。（输出一行）


<div class='w-1/2'>

```[输入样例]{lines:false}
1 4
```
```[输出样例]{lines:false}
abcd
```

</div>


---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看

---
layout: cover
class: text-center
background: https://cover.sli.dev
---

## 第2节 统计
---

### 累加求和动画

<SumVisualizer />
<!--<ForLoopVisualizer />-->

---
layout: two-cols-header
---

### 累加求和

::left::
<br> 

```cpp [1~10求和.cpp]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int sum = 0;
    for (int i = 0; i <= 10; i++){
        sum = sum + i;
    }

    cout << sum;

}
```

::right::

<br>

```cpp [输入n个数求和.cpp]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n, sum = 0;
    cin >> n;
    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        sum = sum + temp;
    }

    cout << sum;

}
```



---

### 平均数

**平均数 = 总数/个数**

```cpp [输入n个数求平均值、保留三位小数.cpp]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n, sum = 0;
    cin >> n;
    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        sum = sum + temp;
    }

    printf("%.3f", 1.0*sum/n);
}
```

---
layout: two-cols-header
---

### 3147：练24.2 for循环求和

::left::

利用for循环。计算输出1+2+3+...+n的和。

【输入】

输入n。对于100%的数据，1≤n≤100。

【输出】

如题述，之和。


```[输入样例]{lines:false}
10
```
```[输出样例]{lines:false}
55
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int n, sum = 0;
    cin >> n;
    
    for (int i = 1; i <= n; i++){
        sum = sum + i;
    }

    cout << sum;
     
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3159：练26.2 分苹果

::left::

把一堆苹果分给n个小朋友，要使每个人都能拿到苹果，而且每个人拿到的苹果数都不同的话，这堆苹果至少应该有多少个？

【输入】

一个不大于1000的正整数n，代表小朋友人数。

【输出】

一个整数，表示满足条件的最少苹果个数。


```[输入样例]{lines:false}
8
```
```[输出样例]{lines:false}
36
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int n, sum = 0;
    cin >> n;

    for (int i = 1; i <= n; i++){
        sum = sum + i;
    }
    cout << sum;    
     
    return 0;
}
```

</div>




---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战
---
layout: two-cols-header
---

::left::

### 3153：练25.2 订餐时间

小明在组织高中同学的聚会。现在他要从家里面出发，按照顺序去 n 家火锅店看一下哪家更适合进行大规模的聚餐。当从第 n 家火锅店离开后，他会立刻决定聚餐的地点。

现在他想知道从家里出发到第 n家火锅店离开总共花了多少时间（忽略掉他在火锅店里面停留的时间）。

【输入】

第一行一个整数 n(1≤n≤1000)。

第二行 n 个用空格分隔的整数  $a_i ( 1 \le a_i \le 10^3)$，其中第一个整数是小明家到第一家火锅店需要花费的时间；然后第 i个整数是第 i−1家火锅店到第 i
家火锅店需要花的时间。

输入的所有数都是正整数且满足 x≤n。


【输出】一个整数，表示最后总共花了多少时间。

::right::

```[输入样例] {lines:false}
4
1 2 3 4
```
```[输出样例] {lines:false}
10
```

---

### 3160：练26.3 求平均年龄

班上有学生若干名，给出每名学生的年龄（整数），求班上所有学生的平均年龄，保留到小数点后两位。

【输入】

第一行有一个整数n（1≤n≤100），表示学生的人数。其后n行每行有1个整数，表示每个学生的年龄，取值为15到25。

【输出】

输出一行，该行包含一个浮点数，为要求的平均年龄，保留到小数点后两位。


<div class='w-1/2'>

```[输入样例]{lines:false}
2
18
17
```
```[输出样例]{lines:false}
17.50
```

</div>

---

### 3161：【例27.1】 求整数的和与均值

读入n(1≤n≤10000)个整数，求它们的和与均值。

【输入】

输入第一行是一个整数n，表示有n个整数。第2∼n+1行每行包含1个整数。每个整数的绝对值均不超过10000。

【输出】

输出一行，先输出和，再输出平均值(保留到小数点后5位)，两个数间用单个空格分隔。


<div class='w-1/2'>

```[输入样例]{lines:false}
4
344
222
343
222
```
```[输出样例]{lines:false}
1131 282.75000

```

</div>


---
layout: cover
image: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看
---
layout: cover
class: text-left
background: ./image/qiantaowanlu.jpg
---

## 第3节 循环中的判断

千淘万漉虽辛苦，吹尽狂沙始到金。——【唐·刘禹锡】
---

### 循环判断

没有循环时，只能判断一次。例如，在不使用循环的程序中判断偶数，运行一次程序，只能判断一个数字是否是偶数。如果使用循环，就可以对多个数字进行判断。如此以来，就大大的简化了程序。

```cpp [判断奇偶数.cpp]
int a;
cin >> a;
if (a % 2 == 0){
    cout << "偶数";
} else {
    cout << "奇数";
}
```

```cpp [使用循环判断10个数奇偶数.cpp]
int a;
for (int i = 0; i < 10; i++){
    cin >> a;
    if (a % 2 == 0){
        cout << "偶数";
    } else {
        cout << "奇数";
    }
}
```

---

### 判断n个数是偶数

之前的程序，只能判断10个数。那么n个数怎么判断？我们可以通过输入一个数值来表示n个数，这样就可以判断n个数了。

```cpp [判断n个数是偶数.cpp]
int n, a;
cin >> n;
// 如果是偶数就输出该数，否则什么也不输出。
for (int i = 0; i < n; i++){
    cin >> a;
    if (a % 2 == 0){
        cout << a; 
    }
}
```
<br>

- n表示循环的次数
- for 循环中每输入一个数，都做一次判断
- 如果输入的数是偶数，那么输出这个数。

---
layout: two-cols-header
---

::left::

### 3156：【例26.2】 循环判断输出

输入一个正整数n(3≤n≤100000)输出3,6,9,...，即输出所有小于等于n的，3的倍数。从小到大依次输出，只考虑3的正整数倍。每行一个数字。

【输入】输入一行，一个正整数n。

【输出】输出若干行，每行一个3的倍数。

```[输入样例]{lines:false}
10
```
```[输出样例]{lines:false}
3
6
9
```

::right::

<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){

    int n;
    cin >> n;

    for (int i = 3; i <= n; i++){
        if(i%3 == 0){
            cout << i << endl;
        }
    }
     
    return 0;
}
```

</div>



---
layout: two-cols-header
---

### 3158：练26.1 输出偶数

::left::

按照由小到大的顺序，输出1∼n之间的所有偶数。

【输入】

输入n。

【输出】

输出为一行，各个偶数之间用一个空格隔开。


```[输入样例]{lines:false}
10
```
```[输出样例]{lines:false}
2 4 6 8 10
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int n; 
    cin >> n;

    for (int i = 1; i <= n; i++){
        if (i%2 == 0){
            cout << i << " ";
        }
    }
     
    return 0;
}
```

</div>


---
layout: two-cols-header
---

::left::

### 3164：练27.1 叮叮当当

松鼠老师和尼克玩报数游戏。松鼠老师数到2的倍数时，尼克就说“叮叮”；松鼠老师数到3的倍数时，尼克就说“当当”；松鼠老师数到2和3的倍数时，尼克就说“叮叮当当”。

试编一程序，模拟1∼20的报数游戏。

【输入】

无

【输出】

输出每个数，说“叮叮”或“当当”时换行。

【输入样例】

无

::right::

```text [输出样例] 
1 2 叮叮
3 当当
4 叮叮
5 6 叮叮当当
7 8 叮叮
9 当当
10 叮叮
11 12 叮叮当当
13 14 叮叮
15 当当
16 叮叮
17 18 叮叮当当
19 20 叮叮
```


<div v-click>

```c [题解.cpp] 
for (int i = 1; i <= 20; i++){
    cout << i << " ";
    if (i % 6 == 0){
        cout << "叮叮当当" << endl;
    } else if (i % 2 == 0){
        cout << "叮叮" << endl;
    } else if (i % 3 == 0){
        cout << "当当" << endl;
    }
}
```

</div>


---

### 计数

所谓的计数就是对符合条件的数值或者字母统计它的数量。通常需要以下方式来统计。

- 计数变量
- 符合条件时，计数变量增加1

```cpp [统计偶数的数量.cpp]
int n, cnt = 0; // cnt为计数变量
cin >> n;

for (int i = 0; i < n; i++){
    int a;
    cin >> a;
    if (a % 2 == 0){ // 满足条件，计数变量增加1
        cnt = cnt + 1;
    }
}
cout << cnt;
```
- 第1行，cnt为计数变量，用来统计数量的
- 第8行，判断是否是偶数
- 第9行，当第8行的条件成立时，计数变量增加1

---
layout: two-cols-header
---

::left::

###  20220604计算成绩优秀的人数 
 
现有一个班一门课程考试的分数，请统计其中成绩为优秀的人数。成绩为优秀的要求是分数大于等于85。 

【输入】

第一行1个整数n，表示分数的个数。（0 < n ≤ 100, ） 第二行n个正整数，表示每一个分数，每个分数小于等于100。 

【输出】 

输出一个整数，表示成绩为优秀的人数。 

```[输入样例]{lines:false}
10
85 70 99 90 78 55 100 62 88 84
```
```[输出样例]{lines:false}
5
```
::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    int n, cnt = 0;

    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        if (temp >= 85){
            cnt = cnt + 1;
        }
    }

    cout << cnt;

    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 20231204统计数 

::left::

给定一个数的序列S，以及一个区间[L, R], 求序列中介于该区间的数的个数，即序列中大于等于L且小于等于R的数的个数。 

【输入】

第一行3个整数n、L、R，分别表示序列的长度，区间的左端点，区间的右端点。（0 < n ≤ 10000, 1 ≤ L ≤ R ≤ 1000000） 第二行 n 个正整数，表示序列里的每一个数，每个数小于等于10000000 

【输出】

输出一个整数，表示序列中大于等于L且小于等于R的数的个数。 

::right::

```[输入样例] {lines:false}
5 1 10 
11 8 1 10 16 
```
```[输出样例] {lines:false}
3
```

<div v-click>

```c [题解.cpp] 
#include <bit/stdc++.h>
using namespace std;
int main(){
    int n, L, R, cnt = 0;
    cin >> n >> L >> R;

    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        if (temp >= L && temp <= R) cnt = cnt + 1;
    }

    cout << cnt;
    return 0;
}
```
</div>

---

### 求和

除了满足条件计数以外，还有满足条件求和。与计数的程序结构是一样的。

- 求和变量
- 符合条件时，求和变量将输入的值增加

```cpp [偶数求和.cpp]
int n, sum = 0; // sum为求和变量
cin >> n;

for (int i = 0; i < n; i++){
    int a;
    cin >> a;
    if (a % 2 == 0){ // 满足条件, 将输入的值加到sum中。
        sum = sum + a;
    }
}
cout << sum;
```
- 第1行，sum为求和变量，用来求和
- 第8行，判断是否是偶数
- 第9行，当第8行的条件成立时，将输入的值加到sum中
  

---
layout: two-cols
---

### 3145：【例24.3】 奇数求和

计算非负整数 m到 n（包括 m 和 n）之间的所有奇数的和，其中，m不大于 n，且 n不大于 300。例如 m=3，n=12，其和则为：3+5+7+9+11=35。

【输入】

两个数 m 和 n，两个数以一个空格分开，其中 0≤m≤n≤300。

【输出】

输出一行，包含一个整数，表示 m 到 n（包括 m 和 n）之间的所有奇数的和。


```[输入样例]{lines:false}
7 15
```
```[输出样例]{lines:false}
55
```

::right::


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){
    
    int m, n, sum = 0;
    cin >> m >> n;

    for (int i = m; i <= n; i++){
        if (i % 2 == 1) sum += i;
    }

    cout << sum;

    return 0;
}
```

</div>


---
layout: two-cols-header
---

### 3151：【例25.3】 输出奇偶数之和

::left::

【题目描述】

利用for循环，分别输出1∼n之间的所有奇数的和、偶数的和。

【输入】

输入n(1≤n≤100)。

【输出】

输出为一行，两个数(用一个空格隔开)，偶数之和与奇数之和。


```[输入样例]{lines:false}
10
```
```[输出样例]{lines:false}
30 25
```

::right::

<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){

    int n, sum1 = 0, sum2 = 0;

    cin >> n;

    for (int i = 1; i <= n; i++){
        if (i%2 == 0) sum1 = sum1 + i;
        else sum2 = sum2 + i;
    }

    cout << sum1 << " " << sum2;
    
    return 0;
}
```

</div>



---
layout: two-cols-header
---

::left::

### 字符串中字符'A'的数量


输入一个字符串，统计其中字符 'A' 的数量并且输出。

【输入格式】

输入共有两行，第一行为一个整数 n， 表示字符串的长度。

第二行，为一个不带空格长度为n的字符串（其中字符串不超过100）。

【输出格式】

输出一行，包含一个整数，为输入字符串中'A'的数量

```[输入样例1]{lines:false}
12 AabdkeaokktA
```
```[输出样例1]{lines:false}
2
```

::right::

```[输入样例2]{lines:false}
sdaopjsapojr
```
```[输出样例2]{lines:false}
0
```


<div v-click>

```c [题解.cpp] {maxHeight:'450px'}
#include <bit/stdc++.h>
using namespace std;
int main(){

    int n, cnt = 0;
    cin >> n;

    for (int i = 0; i < n; i++){
        char c;
        cin >> c;
        if (c == 'A') cnt++;
    }
    
    cout << cnt;
    
    return 0;
}
```

</div>


---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 挑战
---

### 3171：练28.2 满足条件的数累加

【题目描述】

编程求解：正整数 m 和 n之间（包括 m 和 n）能被 17 整除的数累加的结果是多少。其中，0<m<n<1000。

【输入】

一行，包含两个整数 m 和 n，以一个空格间隔。

【输出】

输出一行，包行一个整数，表示累加的结果。

```[输入样例]{lines:false}
50 85
```

```[输出样例]{lines:false}
204
```

---

### 20210904满足条件的数的累加

现有n个整数，将其中个位数为k的数进行累加求和。 

【输入】

第一 行两个整数n、k，以空格分隔。(0<n<1000, ） 

第二行n个非负整数，以空格分隔，每个数不大于100000。 

【输出】 

输出满足题目要求的累加和。 

```[输入样例] {lines:false}
10 7 
2 5 7 17 11 18 4 27 1 7 
```

```[输出样例] {lines:false}
58
```

---

### 20220904 数字求和 

给定一个正整数a，以及另外的5个正整数，问题是：这5个整数中，小于a的整数的和是多少？ 

【输入】

输入一行，只包括6个小于100的正整数，其中第一个正整数就是a。 

【输出】

输出一行，给出一个正整数，是5个数中小于a的数的和。 

<div class='w-1/2'>

```[输入样例]{lines:false}
10 1 2 3 4 11
```
```[输出样例]{lines:false}
10
```

</div>

---

### 20230904 特殊求和

如果一个数能够被7整除或者十进制表示中含有数字7，那么我们称这个数为幻数，比如17，21，73是幻数，而6，59不是。 

对于给定的N，求出1~N中所有幻数的和。 

【输入】

一个整数N（1 < N < 10000）。 

【输出】

一个整数，表示1~N中所有幻数的和。 


<div class='w-1/2'>

```[输入样例]{lines:false}
14
```
```[输出样例]{lines:false}
21
```

</div>

---

### 20240304整数的个数 

给定k（1 < k < 100）个正整数，其中每个数都是大于等于1，小于等于10的数。写程序计算给定的k个正整数中，1，5和10出现的次数。 

【输入】 

输入有两行：第一行包含一个正整数k，第二行包含k个正整数，每两个正整数用一个空格分开。 

【输出】

输出有三行，第一行为1出现的次数，，第二行为5出现的次数，第三行为10出现的次数。 


<div class='w-1/2'>

```[输入样例]{lines:false}
5
1 5 8 10 5
```
```[输出样例]{lines:false}
1
2
1
```

</div>

---
layout: two-cols-header
---

### 字符串中含有字母的数量


输入一个字符串，统计其中字母的数量并且输出。

【输入格式】

输入共有两行，第一行为一个整数 n， 表示字符串的长度。

第二行，为一个不带空格长度为n的字符串（其中字符串不超过100）。

【输出格式】

输出一行，包含一个整数，为输入字符串含有字母的数量

::left::


```[输入样例]{lines:false}
12 AbcdeF12348N
```
```[输出样例]{lines:false}
7
```

::right::



```[输入样例]{lines:false}
12 &nbsp; #*(-ABC87548)
```
```[输出样例]{lines:false}
3
```



---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看
---
layout: cover
class: text-center
background: ./image/top.jpg
---

## 第4节 极值

会当凌绝顶，一览众山小。——【唐·杜甫】
---

### 极值

极值包含两个：最大值，最小值。

<MinMaxFinder />

---

### 算法思想——擂台法（假设法）

“擂台法”（假设法）：

先假设第一个数既是最大值也是最小值。

依次遍历剩下的数，如果遇到比当前最大值还大的数，就更新最大值；如果遇到比当前最小值还小的数，就更新最小值。

<div v-click>

- 就像诗人刚来到泰山脚下，抬眼望去，第一座山峰, 就是他当前的“最高点”。

- for 循环遍历：
  
沿着山路一路攀登，如果发现前面的山峰比脚下还高，就果断跨过去，登上更高的山峰。

- 得出结果 （凌绝顶）：

当把所有的山峰都比较完毕后，最终站在了最高处。此时俯瞰全貌，其余所有的山峰与当前的山峰，相比都显得微不足道——这就是所谓的“一览众山小”！

</div>

---
layout : two-cols-header
---

### 代码

::left::

<br>

<div v-click class="w-100 mx-auto rounded shadow">

```c [最大值]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n, max_v;
    cin >> n;
    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        if (temp > max_v || i == 0){
            max_v = temp;
        }
    }
    cout << max_v;
    return 0;
}
```
</div>

::right::


<br>

<div v-click class="w-100 mx-auto rounded shadow">

```c [最小值]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n, min_v;
    cin >> n;
    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        if (temp < min_v || i == 0){
            min_v = temp;
        }
    }
    cout << min_v;
    return 0;
}
```
</div>


---
layout: two-cols-header
---

::left::

### P5718 【深基4.例2】找最小值


给出 $n$ 和 $n$ 个整数 $a_i$，求这 $n$ 个整数中最小值是什么。

【输入格式】

第一行输入一个正整数 $n$，表示数字个数。

第二行输入 $n$ 个非负整数，表示 $a_1,a_2 \dots a_n$，以空格隔开。

【输出格式】

输出一个非负整数，表示这 $n$ 个非负整数中的最小值。



```[输入] {lines:false}
5
5 7 4 2 6
```

```[输出] {lines:false} 
2
```
::right::

**说明/提示** 数据保证，$n\le100$ 且 $0\le a_i \le 1000$。



<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n, min_v;
    cin >> n;
    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        if (temp > min_v || i == 0){
            min_v = temp;
        }
    }

    cout << min_v;

    return 0;
}

```

</div>


---
layout: two-cols-header
---

::left::

###  P5724 【深基4.习5】求极差


给出 $n$ 和 $n$ 个整数 $a_i$，求这 $n$ 个整数中的极差是什么。极差的意思是一组数中的最大值减去最小值的差。

【输入格式】

第一行输入一个正整数 $n$，表示整数个数。

第二行输入 $n$ 个整数 $a_1,a_2 \dots a_n$，以空格隔开。

输出格式

输出一个整数，表示这 $n$ 个整数的极差。

```[输入] {lines:false}
6
4 1 5 1 4 1
```

```[输出] {lines:false}
4
```
::right::

【说明/提示】

数据保证，$1 \leq n\leq 100$，$0\le a_i \le 1000$。



<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n, min_v, max_v;
    cin >> n;

    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;

        if (temp > max_v || i == 0) max_v = temp;
        if (temp < min_v || i == 0) min_v = temp;
    }

    cout << max_v - min_v;
    return 0;
}
```

</div>


---
layout: two-cols-header
---

::left::

### P1085 不高兴的津津

津津上初中了。妈妈认为津津应该更加用功学习，所以津津除了上学之外，还要参加妈妈为她报名的各科复习班。另外每天还有兴趣班。如果津津一天上课超过八个小时就会不高兴，而且上得越久就会越不高兴。假设津津不会因为其它事不高兴，并且她的不高兴不会持续到第二天。请你帮忙检查一下津津下周的日程安排，看看下周她会不会不高兴；如果会的话，哪天最不高兴。

【输入格式】输入包括 $7$ 行数据，分别表示周一到周日的日程安排。每行包括两个小于 $10$ 的非负整数，用空格隔开，分别表示津津在学校上课的时间和妈妈安排她上课的时间。

【输出格式】一个数字。如果不会不高兴则输出 $0$，如果会则输出最不高兴的是周几（用 $1, 2, 3, 4, 5, 6, 7$ 分别表示周一，周二，周三，周四，周五，周六，周日）。如果有两天或两天以上不高兴的程度相当，则输出时间最靠前的一天。

::right::

```text [输入] {lines:false}
5 3
6 2
7 2
5 3
5 4
0 4
0 6
```

```text [输出] {lines:false}
3
```

<div v-click>

```c [题解]
int max_v, day;
for (int i = 1; i <= 7; i++){
    int a, b;
    cin >> a >> b;
    if (a + b > max_v || i == 1){
        max_v = a + b;
        day = i;
    }
}
if (max_v > 8) cout << day;
else cout << 0;
```

</div>


---
layout: two-cols-header
---

::left::

### 202502 7~9年级组 (莱西)


军训后进行了一次考试，考试内容包含了专业课，常规课以及选修课，现在给你 N 位考生的姓名和三门课的成绩，请你设计程序输出总分最高的学生姓名（总分不会相同）。

【输入格式】

共两行，第一行包含一个整数 N （0 < N < 50），考生人数。

接下来的 N 行，每一行包含一个姓名字符串和三个整数数据，表示考试的三门课成绩ai（0 ≤ ai ≤ 100）。

【输出格式】

输出一行，总分最高考生的姓名。

::right::

```text [输入] {lines:false}
3
xiaoming 88 67 92
zhang 69 95 77
wang 98 95 100
```

```text [输出] {lines:false} 
wang
```
<div v-click>

```c [题解.cpp]
int n, max_v;
string name;
cin >> n;
for (int i = 0; i < n; i++){
    string name_;
    int a, b, c;
    cin >> name_ >> a >> b >> c;
    if (i == 0 || a + b + c > max_v){
        max_v = a + b + c;
        name = name_;
    }
}

cout << name;
```

</div>

---
layout: two-cols-header
---

::left::

### B2057 最高的分数

孙老师讲授的《计算概论》这门课期中考试刚刚结束，他想知道考试中取得的最高分数。因为人数比较多，他觉得这件事情交给计算机来做比较方便。你能帮孙老师解决这个问题吗？

【输入格式】

输入两行，第一行为整数 $n$（$1 \le n<100$），表示参加这次考试的人数。第二行是这 $n$ 个学生的成绩，相邻两个数之间用单个空格隔开。所有成绩均为 $0$ 到 $100$ 之间的整数。

【输出格式】

输出一个整数，即最高的成绩。

::right::

```[输入样例]{lines:false}
5
85 78 90 99 60
```

```[输出样例] {lines:false}
99
```


<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){
    int n, max_v;
    cin >> n;
    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;
        if (temp > max_v || i == 0) max_v = temp;
    }
    cout << temp;
    return 0;
}

```

</div>


---
layout: two-cols-header
---

### 整数序列的元素最大跨度值

::left::

给定一个长度为n的非负整数序列，请计算序列的最大跨度值（最大跨度值 = 最大值减去最小值）。

【输入】

一共2行，第一行为序列的个数n（1 <= n <= 1000)，第二行为序列的n个不超过1000的非负整数，整数之间以一个空格分隔。

【输出】

输出一行，表示序列的最大跨度值。

```[输入样例] {lines:false}
6
3 0 8 7 5 9
```

```[输出样例] {lines:false}
9
```


::right::

<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){
    int n, min_v, max_v;
    cin >> n;

    for (int i = 0; i < n; i++){
        int temp;
        cin >> temp;

        if (temp > max_v || i == 0) max_v = temp;
        if (temp < min_v || i == 0) min_v = temp;
    }

    cout << max_v - min_v;
    return 0;
}

```

</div>


---
layout: cover
background: ./image/shudaonan.jpg
class: text-center
hideInToc: true
---

## 挑战

上有六龙回日之高标，下有冲波逆折之回川。——【唐·李白】


---

### 泰山登顶


你正在攀登一座由 $N$ 座山峰组成的连绵山脉。每当你翻过一座山峰，山神就会报出它的海拔高度。

请你用最简洁的方法，找出这趟旅程中的最高峰。

【输入】

第一行输入一个正整数 $N$（表示山峰的总数）。

第二行依次输入 $N$ 个正整数，代表每座山峰的海拔高度。

【输出】

输出一个整数，即所有山峰中的最高峰高度。

```[输入样例] {lines:false}
6
1500 3200 4500 2800 4100 3900
```
```[输出样例] {lines:false}
泰山绝顶高度为: 4500
```

---

### 蜀道烽火台

在险峻的蜀道沿线，设置了 $N$ 座烽火台。由于古代通信限制， 传令兵无法一次性将所有烽火台的高度记录在竹简上，只能一座接一座地测量并报出高度。当传令兵报出一个高度时，守将必须更新当前的最高和最低纪录。

给定正整数 $N$（表示烽火台的总数），随后输入 $N$ 个正整数，分别代表各个烽火台的海拔高度。

请你编写程序，计算并输出：整个蜀道中的最高峰高度（六龙回日之高标）；整个蜀道中的最深谷底高度（冲波逆折之回川）；最终的天地总落差（即 最高峰 - 最深谷底）。

```[输入样例] {lines:false}
5
1500 3800 900 4200 2100
```

```[输出样例] {lines:false}
最高峰: 4200
最深谷底: 900
天地总落差: 3300

```

---

### 202402莱西小学提高组 天气

炎热的夏日，KK非常的不开心。他宁可忍受寒冷，也不愿忍受高温天。最近，他开始研究天气的变化。他收集了N(1≤N≤50)天的气温数据。他想知道这N天的最高气温是多少？

【输入格式】
第一行：一个整数N。

第二行：N个空格隔开的数字，表示N天的气温。（20≤气温≤45）。

【输出格式】

一行，代表最高气温。

```[输入样例] {lines:false}
7
30.0 35.7 29.9 33.8 28.5 38.4 31.7
```
```[输出样例] {lines:false}
38.4
```

**注意** 输入的温度为浮点数，最高气温也是浮点数。

---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看


---
layout: cover
class: text-left
background: ./image/naren.jpg
---

## 第5节 枚举法 很暴力

众里寻他千百度，蓦然回首，那人却在，灯火阑珊处。——【宋·辛弃疾】

---

### 什么是枚举法？

<br> 

#### 定义：

枚举法是指在解题时，把问题所有可能的解（候选答案）一一列举出来，然后根据问题给定的条件，逐个检验每一个候选解是否满足要求：

- 如果满足，就保留下来作为正确答案；

- 如果不满足，就舍弃。

#### 核心特点：

- 简单直观：不需要复杂的数学推导，只要能把所有可能性写出来就行。

- “不重不漏”：枚举时必须确保覆盖所有可能的情况，不能漏掉正确答案，也不能重复计算。

- 依赖算力：它的时间复杂度通常与候选解的数量成正比。如果数据规模较小，它是最高效、最不容易出错的解法；但如果数据规模太大，就会超时（Time Limit Exceeded）。

---
layout: two-cols-header
---

::left::

### 巧解数字谜

<br>

小哼在数学课上遇到了一道有趣的数学题，<mdi-checkbox-blank-outline />  $3 \times 6528 = 3$ <mdi-checkbox-blank-outline /> $\times 8256$, 在两个 <mdi-checkbox-blank-outline />  内填入相同的数字使的数字等式成立。问这个数字数多少？



<br>

<v-click>

#### 步骤

</v-click>


<v-clicks>

- 确定枚举范围
- 逐项检验
  - 满足保留
  - 不满足舍弃

</v-clicks>


<v-click>

#### 思考

</v-click>

<v-clicks>

1. 枚举范围是多少？

2. 检验条件是什么？

</v-clicks>


::right::

<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;
int main(){

    for (int i = 0; i <= 9; i++){
        if ((i*10 + 3)  * 6528 == (30+i) * 8256){
            cout << i << " ";
        }
    }

    return 0;
}
```
</div>

<br>

<div v-click>

**另一个简单的问题**

<mdi-checkbox-blank-outline /> <mdi-checkbox-blank-outline /> <mdi-checkbox-blank-outline /> +
<mdi-checkbox-blank-outline /> <mdi-checkbox-blank-outline /> <mdi-checkbox-blank-outline /> = 
<mdi-checkbox-blank-outline /> <mdi-checkbox-blank-outline /> <mdi-checkbox-blank-outline /> ?


将数字1~9分别填入9个 <mdi-checkbox-blank-outline /> 中，每个数字只使用一次使得等式成立。例如 173 + 286 = 459 就是一个合理的组合，请问一共有多少种合理的组合呢？注意：173 + 286 = 459 与 286 + 173 = 459 是一种组合！

</div>


---
layout : two-cols-header
---

::left::

### 爸爸的年龄

小乐说：“我的年龄是个两位数，我比儿子大27岁，如果把我的年龄的两位数字交换位置，刚好就是我儿子的年龄”

请你计算：小乐的年龄有多少种可能?

<br>

<v-click>

#### 步骤

</v-click>


<v-clicks>

- 确定枚举范围
- 逐项检验
  - 满足保留
  - 不满足舍弃

</v-clicks>


<v-click>

#### 思考

</v-click>

<v-clicks>

1. 枚举范围是多少？

2. 检验条件是什么？

</v-clicks>


::right::

<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){
    int total = 0; // 记录可能解的个数

    for (int age = 10; age <= 99; age++){
        if (age - (age % 10 * 10 + age / 10) == 27){
            total++;
        }
    }

    cout << total;

    return 0;
}

```

</div>


---
layout: two-cols-header
---

::left::

### 水仙花数

尼克在学习了“水仙花数”这一课后，想找出所有的“水仙花数”，但他没有足够的时间去做这件事。所以，请你试编一程序，求出所有的“水仙花数”。

说明：如果一个三位数等于它各个数位上的数字的立方和，那么这个数就是“水仙花数”。

【输入】

无

【输出】

一行，若干个整数，表示所有的“水仙花数”，两数之间以一个空格隔开。

::right::

```[输入样例] {lines:false}
无
```

```[输出样例] {lines:false}
153 370 371 407
```

<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){

    for (int i = 100; i <= 999; i++){
        int a = i % 10;
        int b = i / 10 % 10;
        int c = i / 100 % 10;
        if (a*a*a + b*b*b + c*c*c == i){
            cout << i << " ";
        }
    }


    return 0;
}
```

</div>


---
layout : two-cols
---

### 合数

<br>

输入一个数，判读这个数是否是合数。

- 合数： 除了1和自身以外，有其他因数的数。

- 枚举范围： $[2, n-1]$

- 判断条件： 对 $[2, n-1]$ 的数，依次判断是否是 n 的因数。

::right::

<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0) cout << "合数";
    }
    return 0;
}
```

</div>

<div v-click>

```c [改进版]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
    bool flag = true;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0) flag = false;
    }
    if (flag == false) cout << "合数";
    return 0;
}
```

</div>



---
layout : two-cols-header
---

### 质数

::left::

输入一个数，判断这个数是否是质数。

- 质数： 除了1和自身以外没有其他因数。

- 质数与合数： 如同一个硬币的两面，正好相反。

思路：

将所有的2~n之间的数逐一 **遍历**， 如果有能够被整数的数，就是合数。如果一个也没有就是质数。


::right::


<v-click>

````md magic-move

```c [题解]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n;
    bool flag = true;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0) flag = false;
    }
    if (flag == false) cout << "合数";
    else cout << "质数";

    return 0;
}
```

```c [只求质数] {|12|}
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n;
    bool flag = true;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0) flag = false;
    }
    if (flag == true) cout << "质数";
    
    return 0;
}
```

````

</v-click>



---
layout : two-cols
---

### 众里寻他千百度

<br>
<br>

<img src="/image/naren.jpg"  class="w-100 mx-auto rounded shadow"/>


::right::

1. “千百度” $\rightarrow$ 循环与解空间
  
对应代码中的 for 循环。面对浩瀚的“众里”（庞大的数据集），计算机不知疲倦地一次次迭代、对比，尝试成百上千种可能。

<br>

2. “蓦然回首” $\rightarrow$ 条件触发与命中
  
对应代码中的 if (crowd[i].is_the_one == true)。在漫长的**遍历**中，突然遇到了满足特定条件的瞬间，状态发生突变。

<br>

3. “那人却在，灯火阑珊处” $\rightarrow$ 终止与输出
  
对应代码中的 break 与结果输出。一旦在“灯火阑珊”（条件最深处/角落）找到了正确的目标，算法便立刻停止无谓的搜索，圆满结束。


---
layout: cover
background: ./image/fanchuan.jpg
class: text-center
hideInToc: true
---

## 挑战

过尽千帆皆不是，斜晖脉脉水悠悠。——【唐·温庭筠】


---

### 奇怪的乘法算式


小哈在翻阅一本古老的数学典籍时，发现了一个残缺不全的乘法竖式：$3 \square 5 \times 2 =  7 \square 0$ 算式中的两个方框 $\square$ 代表同一个未知数字（即 $0 \sim 9$ 之间的某个十进制数字）。

小哈一时想不到答案，决定请你编写一个程序，找到能使这个乘法算式成立的数字。

【输入格式】

无

【输出格式】

输出一行，包含两个整数，中间用一个空格隔开：第一位数：方框 $\square$ 中应该填入的数字；第二位数：算式成立时的最终乘积。


<div class='w-1/2'>

```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
9 790
```

</div>

---

### 特殊的三位数

请找出所有满足以下条件的三位数 $\overline{abc}$（即百位为 $a$，十位为 $b$，个位为 $c$）：该三位数是一个奇数；百位数字 $a$、十位数字 $b$、个位数字 $c$ 互不相同；三个数字之和 $a + b + c$ 等于给定的目标值 $S$。

请按从小到大的顺序输出所有满足条件的三位数。

【输入格式】输入一行，包含一个正整数 $S$ ($1 \le S \le 27$)。

【输出格式】按从小到大的顺序输出所有满足条件的三位数，中间用空格隔开。如果没有满足条件的三位数，则不输出任何内容。

<div class='w-1/2'>

```[输入样例]{lines:false}
6
```
```[输出样例]{lines:false}
123 201 303
```

</div>

(注意：303 由于百位和个位重复，不符合互不相同，实际输出中只包含百/十/个互不相等的奇数，如 105、123、201，具体由程序穷举计算)数据规模与约定对于 $100\%$ 的数据，$1 \le S \le 27$。


---
layout: two-cols-header
---

::left::

### 4002：【GESP2303一级】长方形面积

小明刚刚学习了如何计算长方形面积。他发现，如果一个长方形的长和宽都是整数，它的面积一定也是整数。现在，小明想知道如果给定长方形的面积，有多少种可能的长方形，满足长和宽都是整数？

如果两个长方形的长相等、宽也相等，则认为是同一种长方形。约定长方形的长大于等于宽。正方形是长方形的特例，即长方形的长和宽可以相等。

【输入】输入一行，包含一个整数A，表示长方形的面积。约定2≤A≤1000。

【输出】输出一行，包含一个整数C，表示有C种可能的长方形。

``` [输入样例1] {lines:false}
4
```
``` [输出样例2] {lines:false}
2
```

::right::

``` [输入样例2] {lines:false}
6
```

```[输出样例] {lines:false}
2
```


**提示**

【样例解释 1】2种长方形面积为 4，它们的长宽分别为2×2、4×1。

【样例解释 2】2 种长方形面积为 6，它们的长宽分别为3×2、6×1。


---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看
---
layout: cover
class: text-left
background: ./image/weilian.jpg
---

<div class="flex flex-col justify-start items-start h-full pt-16 pl-10">

## 第6节 循环控制语句 

Where's Wally? 那个穿着红白条纹的衬衫并戴着一个绒球帽


</div>

---
layout: two-cols-header
---

### break

::left::


<br>



<v-click>

<img src="/image/xiaomao.jpg"  class="w-1/2 mx-auto shadow"/>

</v-click>

<br>

<v-click> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 头上有闪电的小猫，你能找到吗？ </v-click>


:: right ::

<br>

<v-click>

<img src="/image/yusan.jpg"  class="w-2/3 mx-auto shadow"/>

</v-click>

<br>

<v-click> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;这里面有一把雨伞，你能找到吗？ </v-click>


<br>
<br>

<v-click> 寻找的过程，就像break语句一样，一旦找到就会停止。 </v-click>


---

### break

break 语句常常用于跳出一个循环。

例如下面的例子就是当 i 等于 4 的时候，跳出循环。

```c
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    break;
  }
  cout << i << "\n";
}

```

<br>

尝试一下代码吧！

---
layout: two-cols-header
---

::left::

### 韩信点兵 

大将韩信带兵 100000 余人，打完胜仗后准备清点人数。他让士兵排队：如果 3 人一排多 $a$ 人，5 人一排多 $b$ 人，7 人一排多 $c$ 人。聪明的韩信只需看一眼队伍的残余人数，就能立刻报出总数。

现在，请你写一个 C++ 程序，帮韩信自动计算出满足条件的最少士兵人数。

【输入格式】

输入一行，包含三个正整数 $a, b, c$，分别表示 3 人、5 人、7 人一排时的余数（$0 \le a < 3$，$0 \le b < 5$，$0 \le c < 7$）。


【输出格式】

输出一个正整数，表示满足条件的最少士兵总人数。

::right::

```[输入样例] {lines:false}
2 3 2
```

```[输出样例] {lines:false}
23
```


<v-click>

````md magic-move

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){

    int a, b, c;
    cin >> a >> b >> c;

    // 【枚举核心】从 1 开始依次尝试每一种可能的总人数
    //  在 1 到 100000 之间必定能找到解

    for (int i = 1; i <= 100000; i++) {
        if (i % 3 == a && i % 5 == b && i % 7 == c) {
            cout << i << "\n";
            break; // 找到最小的解（第一个满足的数）立刻退出
        }
    }

    return 0;
}
```

```c {|10-11|}
#include <bits/stdc++.h>
using namespace std;
int main(){

    int a, b, c;
    cin >> a >> b >> c;

    // 【枚举核心】从 1 开始依次尝试每一种可能的总人数
    //  在 1 到 100000 之间必定能找到解
    // 求最大，从最大的开始，第一个找到的就是最大的。
    for (int i = 100000; i > 0; i--) { 
        if (i % 3 == a && i % 5 == b && i % 7 == c) {
            cout << i << "\n";
            break; // 找到最小的解（第一个满足的数）立刻退出
        }
    }

    return 0;
}
```
````
</v-click>

---
layout: two-cols-header
---

::left::

### 合数 break

输入一个数，判读这个数是否是合数。

- 合数： 除了1和自身以外，有其他因数的数。

- 枚举范围： $[2, n-1]$

- 判断条件： 对 $[2, n-1]$ 的数，依次判断是否是 n 的因数。

- 思考： 是不是只要有一个是因数，就是合数。因此当第一个判断成立时，直接跳出循环就可以了。这样可以有效的减少判断次数。

::right::

<div v-click>

```c [题解]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0) cout << "合数";
    }
    return 0;
}
```

</div>

<div v-click>

```c [改进版]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
    bool flag = true;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0) flag = false;
    }
    if (flag == false) cout << "合数";
    return 0;
}
```

</div>





---
layout: two-cols-header
---

### 合数最终版

<br>

```c [最终版]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
    bool flag = true;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0){
            flag = false;
            break;
        } 
    }

    if (flag == false) cout << "合数";
    return 0;
}
```

<br> 你现在可能还没有意识到break的伟大之处，接下来见证奇迹的时刻到了。


---
layout: two-cols-header
---

### 合数奇迹

<br>

以下两个程序唯一的区别是否使用了break, 另外注意，程序中使用的是 long long 类型。 现在你输入 **9223372036854775807**，看一下他们的运行时间是否相同，差别有多大？

::left::

```c [没有使用break]{|8-9|}{at:1}
#include <bits/stdc++.h>
using namespace std;
int main(){
    long long n;
    bool flag = true;
    cin >> n;
    for (long long i = 2; i < n; i++){
        if (n % i == 0){
            flag = false;
        } 
    }

    if (flag == false) cout << "合数";
    return 0;
}

```


::right::

```c [使用break]{|8-10|}{at:1}
#include <bits/stdc++.h>
using namespace std;
int main(){
    long long n;
    bool flag = true;
    cin >> n;
    for (long long i = 2; i < n; i++){
        if (n % i == 0){
            flag = false;
            break;
        } 
    }

    if (flag == false) cout << "合数";
    return 0;
}

```







---
layout : two-cols-header
---

::left::

### 质数 break


输入一个数，判断这个数是否是质数。

- 质数： 除了1和自身以外没有其他因数。

- 质数与合数： 如同一个硬币的两面，正好相反。

思路：

将所有的2~n之间的数逐一 **遍历**， 如果有能够被整数的数，就是合数。如果一个也没有就是质数。


**与合数一样，将break放到程序中，也可以节省时间**

你可以尝试 **2147483647** 这个数，分别比较使用break与不使用break是否有差异。


<v-click>

**结论**： break 可以有效的减小循环的次数，从而减少程序的运行时间。

</v-click>

::right::


```c [质数]
#include <bits/stdc++.h>
using namespace std;

int main(){

    int n;
    bool flag = true;
    cin >> n;
    for (int i = 2; i < n; i++){
        if (n % i == 0){
          flag = false;
          break;
        }
    }
    if (flag == false) cout << "合数";
    else cout << "质数";

    return 0;
}

```







---
layout: two-cols-header
---


### 解空间【了解】

<br>

::left::


<img src="/image/jiekongjian.png"  class="w-7/8 mx-auto shadow"/>


::right::

- 解空间（搜索空间）：所有可能被考虑的候选方案。
- 可行解：满足题目约束条件的候选方案。
- 最优解：在所有可行解中，最符合优化目标的解。

<br>

<img src="/image/jugelizi.gif" class="w-1/8" />

假设题目是：
在 1～100 中，找出能被 7 整除的数。

那么：
1. 解空间：1～100，共 100 个候选数。
2. 可行解：7、14、21、28……98，共 14 个。
3. 目标结果：如果要求找出最大的数，答案就是 98。


---
layout: two-cols
---

### 剪枝与约束【了解】

<br>
<br>

<img src="/image/meiju.png" class="w-7/8">


::right::

假设要从 1～100 中找出最大的、能被 7 整除的数。
1. 约束：候选数字必须能被 7 整除。
2. 剪枝：不检查不能被 7 整除的数字。
3. 更聪明的搜索方法：从 100 开始向下搜索，找到第一个能被 7 整除的数，就可以停止，答案是 98。

这里有一个值得注意的区别：

约束不等于剪枝。
- 约束是题目本身给出的规则，例如“数字必须是 7 的倍数”。
- 剪枝是利用这些规则，在搜索过程中排除不可能的分支。
- 更聪明的搜索方法则是从整体上改进搜索策略，例如二分查找、贪心算法、动态规划等。

---
layout: two-cols-header
---

::left::

### 剪枝与约束【了解】

<br>

<img src="/image/yueshujianzhi.png" class="w-7/8" />

::right::

<img src="/image/jugelizi.gif" class="w-1/8"/>

1. 约束：题目规定的规则
题目有三个要求：
- 只能从 1～10 中选数字。
- 必须选 3 个不同的数字。
- 这 3 个数字的和必须等于 15。
这些是题目给定的规则，不管程序怎么搜索，它们都不会改变。
2. 剪枝：搜索过程中提前停止
假设程序正在尝试：
- 第一个数字选 8。
- 第二个数字选 9。
此时，两个数字的和已经是 17。

**剪枝与约束是一种思想，没有具体的方法。需要在做题的时候，有意识的去使用。更聪明的方法则是我们以后课程要学习的。**

---
layout: two-cols-header
---


### 合数与剪枝

<br>


::left::

如果一个数是2的倍数，那么肯定是合数，后续数就不需要判断了。如果不是2的倍数，也不可能是2的倍数的倍数，即不是2的倍数，也不可能是4，6，8，10的倍数。

将2的倍数事先去掉（注意不包含2），就是将不可能的解从可能解去掉。相当于从可能解中剪掉了。

<img src="/image/heshujianzhi.jpg" />

::right::

```c [剪枝]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n;
    bool flag = true;
    cin >> n;
    if (n % 2 == 0){
      cout << "合数";
      return 0; // 直接结束程序。
    }
    for (int i = 3; i < n; i=i+2){
        if (n % i == 0){
            flag = false;
            break;
        } 
    }
    if (flag == false) cout << "合数";
    return 0;
}
```






---
layout: two-cols-header
---


### 质数——缩小枚举范围

::left::

<br>
<br>

缩小枚举范围就是缩小可能解的范围。之前的算法是从2一直枚举到n-1，实际上不需要枚举到n-1。只需要枚举到 $\sqrt{n}$ 即可。

<br>

<img src="/image/jugelizi.gif" class="w-1/8">

例如，判断997是否是质数，用之前的方法需要从2枚举到996，但是用新的方法，只需要枚举到 $\sqrt{996}$(即31.56，取整31)，也就是到31就可以了。那么为什么是这样的呢？


::right::

<v-click> 假设我们要判断 36 是否是质数。我们36看作一个长方形的面积，把它所有的可能的组合写出来。 </v-click>

<v-click>

|长|宽|乘积|
|--|--|--|
|1|36|36|
|2|18|36|
|3|12|36|
|4|9|36|
|6|6|36|

</v-click>

<v-click> 

- 当长边小于 6 时，短边大于 6。
- 当长边等于 6 时，两边相等。
- 当长边超过 6 时，只是在重复之前的配对。


</v-click>








---
layout: two-cols-header
---

::left::

### 重要结论

对于面积为36的长方形，组成它的面积只需要枚举到6就可以了。而6正好是 $\sqrt{36} = 6$。这是巧合吗？

<v-click>

#### 证明

假设一个数 $n$ 是合数，那么一定可以写成：


$$n=a\times b$$ 

我们只需要考虑两种情况：

情况一：两个因数都大于根号 n

$$a>\sqrt n,\quad b>\sqrt n$$

那么：

$$a\times b>n$$

这与 $a\times b=n$ 矛盾。(不可能)

</v-click>

::right::

<v-click>

情况二：两个因数都小于根号 n

$$a<\sqrt n,\quad b<\sqrt n$$

那么：

$$a\times b<n$$

同样矛盾。(不可能)

所以必然存在：

$$a\leq\sqrt n\leq b$$

</v-click>

<v-click>

也就是说要么 a、b相等，都等于 $\sqrt{n}$ , 要么一个大于 $\sqrt{n}$ ，一个小于$\sqrt{n}$，不可能同时大于或同时小于$\sqrt{n}$。

</v-click>

<br>

<v-click>

**结论**：对于任意一个合数，一定能找到一个不大于(小于等于）根号 n 的因数。

</v-click>



---
layout: two-cols-header
---

### 质数

<br>

输入 **2147483647** ， 比较以下两种方法哪种方法更快。

::left::

```c [原始方法]{|7|}{at:1}
#include <bits/stdc++.h>
using namespace std;
int main(){
  long long n;
  bool flag = true;
  cin >> n;
  for (int i = 2; i < n; i++){
      if (n % i == 0){
        flag = false;
        break;
      }
  }
  if (flag == true) cout << "质数";
  else cout << "合数";

  return 0;
}
```


::right::

```c [高级方法]{|7|}{at:1}
#include <bits/stdc++.h>
using namespace std;
int main(){
  long long n;
  bool flag = true;
  cin >> n;
  for (int i = 2; i <= sqrt(n); i++){
      if (n % i == 0){
        flag = false;
        break;
      }
  }
  if (flag == true) cout << "质数";
  else cout << "合数";
  
  return 0;
}
```


---
layout: two-cols-header

---

::left::

### 输出最小因数

<br>

对于给定的 n， 计算 n 最小的大于1的因数。

【输入格式】 

输入包括一行，为一个正整数 $n(1 < n < 1000)$

【输出格式】

输出一个数，表示n的最小因数（大于1）


```[输入样例]{lines:false}
8
```
```[输出样例]{lines:false}
2
```

::right::

<div v-click>

```c [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){

    /* 
    判断到sqrt(n)即可，如果是合数，输出因数，跳出循环。
    如果是质数，循环之后，直接输出质数。
    */
    int n;
    cin >> n;

    bool flag = true;

    for (int i = 2; i <= sqrt(n); i++){
        if (n % 2 == 0){ 
            cout << i << endl;
            flag = false;
            break;
        }
    }

    if (flag) cout << n;

    return 0;
}
```

</div>








---

### continue


如果条件成立，将跳过此次循环，从循环开头重新开始。

例如：下面的语句，当 i 等于 4 时，跳过这次循环。从循环重新开始。

```c
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    continue;
  }
  cout << i << "\n";
}
```

<br>

尝试一下代码吧！

---
layout: two-cols-header
---

### 报数游戏

<br>

::left::

小乐想实现一个特殊的报数程序，从1报数到n，**要求**如果这个数的个位或者十位为7就跳过不报。

请编写程序，帮助小乐完成。

【输入格式】 

输入共一行，为一个整数 n, $1\le n \le 99$

【输出格式】 

共有m行， $m \le n \le 99$, 每行为一个符合报数要求的整数。


::right::

```c [方法1.cpp]
int n;
cin >> n;
for (int i = 0; i < n; i++){
    if (i%10==7 || i/10%10==7){
      continue;
    }
    cout << i;
}
```

``` c [方法2.cpp] {|4-8|all}
int n;
cin >> n;
for (int i = 0; i < n; i++){
    if (i%10==7 || i/10%10==7){

    } else{
        cout << i;
    }  
}
```

---
layout: two-cols-header
---

::left::

### 有效成绩统计

在教务系统的期末成绩汇总中，原始录入由于误操作，会输入一些错误信息。现在给出某班级 $N$ 条原始成绩记录 $A_1, A_2, \dots, A_N$。

请你编写一个程序，过滤掉所有无效数据（即小于 $0$ 或大于 $100$ 的分数），仅统计合法成绩（满足 $0 \le A_i \le 100$）的总人数、总分以及平均分。

【输入格式】

第一行包含一个正整数 $N$，表示录入的成绩数量

第二行包含 $N$ 个整数 $A_1, A_2, \dots, A_N$，以空格分隔，表示每条原始成绩的数值。

::right::

【输出格式】

一行，依次表示：有效成绩总人数、有效成绩总分、有效成绩平均分（保留 $2$ 位小数）。

如果没有有效数据，输出 no


```[输入样例] {lines:false}
10
88 -12 95 105 76 59 0 -5 100 102
```

```[输出样例] {lines:false}
5 318 63.60
```


---
layout: two-cols-header
---

### 有效成绩

::left::

```c [有效成绩.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){

    int n;
    cin >> n;
    int sum = 0, cnt = 0;
    for (int i = 0; i < n; i++){
        int t;
        cin >> t;
        if (t > 100 || t < 0) {
            continue;
        }
        sum = sum + t;
        cnt++;
    }

    printf("%d %d %.2f", cnt, sum, 1.0*sum/cnt);

    return 0;
}
```

::right::


```c [有效成绩.cpp]{|11-13|all}{lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){

    int n;
    cin >> n;
    int sum = 0, cnt = 0;
    for (int i = 0; i < n; i++){
        int t;
        cin >> t;
        if (t >= 0 && t <= 100) {
            sum = sum + t;
            cnt++;
        } 
    }

    printf("%d %d %.2f", cnt, sum, 1.0*sum/cnt);

    return 0;
}
```

---
layout: two-cols
---

### 登录密码

::left::

<br>

<img src="/image/login.png"  class="w-6/8"/>

在软件的登录界面中，往往也会使用continue语句，用来简化逻辑。尽管不用continue也能完成程序的编写，但是使用continue，程序的逻辑会更加清晰。因此，在写程序时，要合理的使用continue.

::right::

```c [login.cpp]{85-101|all}{maxHeight:'480px'}
#include "raylib.h"

#define RAYGUI_IMPLEMENTATION
#include "raygui.h"

#include <iostream>
#include <vector>
#include <string>

// 定义一个结构体用于存储用户凭证
struct Credentials {
	std::string username;
	std::string password;
};

int main() {
	// 1. 初始化更大的窗口参数 (1000x750)
	const int screenWidth = 1000;
	const int screenHeight = 750;
	InitWindow(screenWidth, screenHeight, "Shutdown System");
	SetTargetFPS(60);
	
	// 2. 使用 Raylib 原装自带的默认字体
	Font font = GetFontDefault();
	GuiSetFont(font);
	
	// 文本输入缓冲区（用于 Raygui 文本框接收输入）
	char usernameBuf[64] = "\0";
	char passwordBuf[64] = "\0";
	
	// 文本框编辑状态标记
	bool editModeName = false;
	bool editModePass = false;
	
	// 界面状态与辨识度高的英文提示信息
	std::string statusMessage = "Please enter your credentials to login.";
	Color statusColor = LIGHTGRAY;
	bool shutdownTriggered = false;
	
	// 【注意】：此处已设为 false，登录成功后将【真实触发电脑关机】！请注意保存工作。
	bool testMode = false; 
	
	// 模拟后台数据库：存储合法的用户凭证列表
	std::vector<Credentials> validDatabase = {
		{"", ""},                 // 异常测试数据：空账号密码（将被 continue 跳过）
		{"admin", "123456"},      // 合法账号 1
		{"operator", "pass999"},  // 合法账号 2
		{"root", "rootsecure"}    // 合法账号 3
	};
	
	// 主循环：维持窗口运行直到用户关闭
	while (!WindowShouldClose()) {
		
		// --- 3. 画面渲染与 GUI 控件交互 ---
		BeginDrawing();
		ClearBackground(GetColor(0x181818FF)); // 绘制深色现代风格背景
		
		// 绘制放大后的英文界面标题
		DrawTextEx(font, "SYSTEM SECURITY LOGIN", (Vector2){ 260, 90 }, 32, 2, RAYWHITE);
		
		// 绘制放大后的输入框标签
		DrawTextEx(font, "Username:", (Vector2){ 180, 235 }, 22, 1, LIGHTGRAY);
		DrawTextEx(font, "Password:", (Vector2){ 180, 325 }, 22, 1, LIGHTGRAY);
		
		// 设置 Raygui 全局控件的文本字号，使其整体变大
		GuiSetStyle(DEFAULT, TEXT_SIZE, 20);
		
		// 渲染放大后的 Raygui 用户名文本框
		if (GuiTextBox((Rectangle){ 300, 220, 460, 55 }, usernameBuf, 64, editModeName)) {
			editModeName = !editModeName; // 切换编辑状态
		}
		
		// 渲染放大后的 Raygui 密码文本框
		if (GuiTextBox((Rectangle){ 300, 310, 460, 55 }, passwordBuf, 64, editModePass)) {
			editModePass = !editModePass; // 切换编辑状态
		}
		
		// 渲染放大后的登录按钮，并监听点击事件
		if (GuiButton((Rectangle){ 380, 415, 240, 60 }, "LOGIN")) {
			std::string inputUser(usernameBuf);
			std::string inputPass(passwordBuf);
			
			bool loginSuccess = false;
			
			// --- 4. 核心逻辑：使用循环与 continue 遍历和过滤数据库记录 ---
			for (const auto& userRecord : validDatabase) {
				
				// 使用 continue 跳过数据库中不合法的空数据记录
				if (userRecord.username.empty() || userRecord.password.empty()) {
					continue; 
				}
				
				// 检查当前记录是否与用户输入匹配
				if (userRecord.username == inputUser && userRecord.password == inputPass) {
					loginSuccess = true;
					break; // 匹配成功，直接跳出循环
				} else {
					// 若不匹配，使用 continue 继续对比数据库中的下一条记录
					continue; 
				}
			}
			
			// 根据验证结果更新提示状态（使用清晰的英文提示）
			if (loginSuccess) {
				statusMessage = "Access Granted! Shutting down computer now...";
				statusColor = GREEN;
				shutdownTriggered = true; // 触发关机标志
			} else {
				statusMessage = "Access Denied: Invalid username or password.";
				statusColor = RED;
			}
		}
		
		// 渲染底部的状态反馈信息（加大字号）
		DrawTextEx(font, statusMessage.c_str(), (Vector2){ 220, 510 }, 20, 1, statusColor);
		
		// 渲染测试账号提示信息
		DrawTextEx(font, "Available Test Accounts:", (Vector2){ 350, 580 }, 18, 1, GRAY);
		DrawTextEx(font, "1. admin / 123456", (Vector2){ 370, 610 }, 18, 1, DARKGRAY);
		DrawTextEx(font, "2. operator / pass999", (Vector2){ 370, 635 }, 18, 1, DARKGRAY);
		
		// 醒目提示当前为【真实关机模式】
		DrawTextEx(font, "[WARNING: Real Shutdown Mode Active!]", (Vector2){ 315, 690 }, 18, 1, RED);
		
		EndDrawing();
		
		// --- 5. 真实关机动作处理 ---
		if (shutdownTriggered) {
			if (testMode) {
				std::cout << "[Safe Test] Shutdown simulated.\n";
			} else {
				#if defined(_WIN32)
					// Windows 系统立即关机命令（真实执行）
					system("shutdown /s /t 0");
				#elif defined(__APPLE__) || defined(__MACH__) || defined(__linux__)
					// Linux / macOS 系统关机命令（真实执行，通常需要 root 权限）
					system("sudo shutdown now");
				#endif
			}
			break; // 退出主循环并关闭程序
		}
	}
	
	CloseWindow();
	return 0;
}
```

---
layout : two-cols-header
---

### break 与 continue 在 while 循环中【了解】

::left::

<br><br>

```c [Break Example]
int i = 0;
while (i < 10) {
  cout << i << "\n";
  i++;
  if (i == 4) {
    break;
  }
}
```

::right::

<br><br>

```c [Continue Example]
int i = 0;
while (i < 10) {
  if (i == 4) {
    i++;
    continue;
  }
  cout << i << "\n";
  i++;
}
```


---
layout: two-cols-header
---

### 第几项

::left::

对于正整数 n, m, 求 s= 1 + 2 + 3 +...+n, 当加到第几项时，s的值会超过m?

【输入格式】

输入整数 m

【输出格式】

输出整数 n

【数据范围】

$1 \le m \le 40000$


```[输入样例]{lines:false}
1000
```
```[输出样例]{lines:false}
45
```

::right::

<div v-click>

```c  [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int m, sum = 0;
    cin >> m;
    for (int i = 1; i < m; i++){
      sum = sum + i;
      if (sum > m){
          cout << i;
          break;
      }
    }

    return 0;
}
```
</div>



---
layout: two-cols-header
---

::left::

### 最大公约数

【输入格式】

输入 n, m

【输出格式】

输出n, m 的最大公约数

【数据范围】

$1 < n, m < 4000000$

**最大公约数：两个数的最大公共的约数。可以从最小的那个数开始，从大到小依次判断是否是两个数的公共约数，如果是就是最大公约数，跳出循环。**

::right::

```c[题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
  int n, m;
  cin >> n >> m;
  if (n > m) swap(n, m);  // 确保第一个数是两个数的最小数。

  for (int i = n; i >= 1; i--){
      if (n % i == 0 && m % i === 0){
          cout << i;
          break;
      }
  }

  return 0;
}
```


---
layout: cover
background: 
class: text-center
hideInToc: true
---

## 挑战

---

### 质数判定

输入一个整数 n, 判断n是否是质数，若n是质数，输出 "Yes", 否则输出 "No".

【输入格式】

输入一个正整数 $n(2 \le n \le 2 \times 10^7)$

【输出格式】

如果n是质数输出 "Yes", 否则输出 "No"


<div class='w-1/2'>

```[输入样例]{lines:false}
97
```
```[输出样例]{lines:false}
Yes
```

</div>

---

### 3199：【例33.2】 两位数

现在有一个两位数，这个两位数十位上的数与个位上的数和为 a，十位上的数与个位上的数差（大减小）为 b ，那你知道这个两位数是多少吗？

【输入】

第一行两个整数a,b(1≤a≤18,0≤b≤9)。

【输出】

输出一行，包含一个整数，表示这个两位数，如果有多种解，输出最小的一个。


<div class='w-1/2'>

```[输入样例]{lines:false}
3 1
```
```[输出样例]{lines:false}
12 
```

</div>

<!--
#include <bits/stdc++.h>
using namespace std;
int main(){

    int a, b;

    cin >> a >> b;

    for (int i = 10; i <= 99; i++){
        int x = i % 10;
        int y = i / 10;
        if (x < y) swap(x, y);
        if (x + y == a && x - y == b){
            cout << i;
            break;
        }

    }

    return 0;
}
-->

---

### 3200：【例33.3】 凑数

【题目描述】

现有两个正整数 x,y，请问在 1000 以内最大既不是 x 的倍数，也不是 y的倍数的正整数是多少？

【输入】

只有两个整数 x,y(2≤x,y≤1000)。

【输出】

一个正整数表示答案。


<div class='w-1/2'>

```[输入样例]{lines:false}
2 3
```
```[输出样例]{lines:false}
997
```

</div>

<!--
#include <bits/stdc++.h>
using namespace std;

int main(){

    int x, y;
    cin >> x >> y;

    for (int i = 1000; i >= 2; i--){
        if (i % x != 0 && i% y != 0){
            cout << i;
            break;
        }
    }

    return 0;
}
-->

---

### 3201：练33.1 3721数

【题目描述】

格莱尔发现了一个有趣的现象：8除以3余2，8除以7余1，她把这种除以3余2同时除以7余1的数成为“3721”数。

试编一程序，输出200以内所有的“3721”数。

【输入】

无

【输出】

一行，1~200所有的“3721”的数


<div class='w-1/2'>

```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
8 29 50 71 92 113 134 155 176 197
```

</div>

<!--
#include <bits/stdc++.h>
using namespace std;

int main(){

    for (int i = 1; i < 200; i++){
        if (i%3 == 2 && i%7 == 1){
            cout << i << " ";
        }
    }

    return 0;
}
-->

---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看
---

### B2081 与 7 无关的数


一个正整数，如果它能被 $7$ 整除，或者它的十进制表示法中某一位上的数字为 $7$，则称其为与 $7$ 相关的数。现求所有小于等于 $n(n<100)$ 与 $7$ 无关的正整数的平方和。

【输入格式】

输入为一行，正整数 $n(n<100)$。

【输出格式】

输出一行，包含一个整数，即小于等于 $n$ 的所有与 $7$ 无关的正整数的平方和。


<div class='w-1/2'>

```[输入样例]{lines:false}
21
```
```[输出样例]{lines:false}
2336
```

</div>

**提示** 如果是7的倍数或者个位是7或者十位是7，就跳过。否则，将这个数的平方累加起来.

<!--
答案

#include <bits/stdc++.h>
using namespace std;
int main(){
    int n, sum = 0;
    cin >> n;

    for (int i = 1; i <= n; i++){
        if (i%7 == 0) continue;
        if (i%10 == 7 || i/10%10== 7) continue;
        sum = sum + i*i;
    }

    cout << sum;

    return 0;
}
-->

---
layout: cover
class: text-left
background: ./image/while1.jpeg
---

## 第7节 while 循环

黄沙百战穿金甲，不破楼兰终不还。【唐·王昌龄】

---
layout: two-cols-header
---

### while 循环

::left::

只要条件一直满足，就一直执行。

只要楼兰不破，就永远不回来！


```c [格式]
while (条件){
    需要执行的语句块
}
```

while循环可以像for循环一样，执行确定次数的循环。

```c
int i = 0;
while (i < 5){
    cout << i << endl;
    i++;
}

for (int i = 0; i < 5; i++){
    cout << i << endl;
}
```

::right::

> 千万不要忘记，在循环中使用递增变量(i++)，否则程序将一直执行下去。


**你有没有想过，为什么我们用字母 i 作为变量名？**

它是一个计数器变量，也是简单循环中的常见选择，因为它简短、传统，并且代表“索引（index）”或“迭代器（iterator）”。

```c
int i = 3;

while (i > 0) {
  cout << i << "\n";
  i--;
}

cout << "Good luck!";
```

---
layout: two-cols-header
---

### break 与 continue 在 while 循环中

break 与 continue 在while循环中的作用跟在for循环中的作用是一样的。

break: 跳出当前循环

continue: 继续循环

::left::


```c [Break Example]
int i = 0;
while (i < 10) {
  cout << i << "\n";
  i++;
  if (i == 4) {
    break;
  }
}
```

::right::


```c [Continue Example]
int i = 0;
while (i < 10) {
  if (i == 4) {
    i++;
    continue;
  }
  cout << i << "\n";
  i++;
}
```





---
layout: two-cols-header
---

### 与for循环的比较

通常使用for循环时，确定的知道了程序需要执行多少次。所以 for 循环也叫做计数循环。使用while循环通常是不确定要执行多少次，但是知道循环结束的条件。

尽管在C++中，for循环也可以像while循环一样运行，同样 while循环也可以如同for循环一样实现计数循环。但是，我们通常不这样做，因为这样做的可读性太差。

::left::

```c [for循环实现有限次数的循环]
for (int i = 0; i < 10; i++){
    cout << i;
}
```

::right::

```c [while循环实现有限次数的循环]
int i = 0;
while (i < 10){
    cout << i;
    i++;
}

```





---
layout: two-cols
---

### 取数位2.0

<br>

**取个位**

x % 10

**取十位**

x / 10 % 10

**取百位**

x / 100 % 10

**取千位**

x / 1000 % 10

::right::

```cpp {5-15|all}
#include <bitsc++.h>
using namespace std;
int main(){

    int x;

    cin >> x;

    int a = x % 10;
    int b = x / 10 % 10;
    int c = x / 100 % 10;
    int d = x / 1000 % 10;

    cout << a << " " << b << " " << c << " " << d;

    return 0;
}
```

在第一章中，我们已经学习了取数位。对于位数是固定的数，用这种方法是没有问题的。但是一旦位数是不固定的该怎么办呢？


---
layout: two-cols-header
---

### 取数位2.0


::left::


观察一下程序，计算每一步的结果，你能够得到什么结论？

```c[取数位.cpp]
int n = 1024;

cout << n % 10;
n = n / 10;

cout << n % 10;
n = n / 10;

cout << n % 10;
n = n / 10;

cout << n % 10;
n = n / 10;
```

<br>

```text [输出]{lines:false}
4201
```

::right::

<v-clicks>

- 第3行输出 4，即 n 的个位
- 第4行，新 n 变为 102
- 第6行输出 2，即上次 n 的个位
- 第7行，新 n 变为 10
- 第9行输出 0，即上次n的个位
- 第10行，新 n 变为 1
- 第12行输出1，即上次n的个位
- 第13行，新 n 变为 0
- 结束

</v-clicks>

<v-click>

**结论**

1. 每次取数位的代码都是一样的。--> 循环
2. 当n变成 0 时，结束取数位。

</v-click>



---
layout: two-cols-header
---

### 取数位2.0

::left::

利用我们得到的两个结论，以及本节所学的内容。我们就可以大大的简化我们之前的程序。

```c[原始版取数位.cpp]
int n = 1024;

cout << n % 10;
n = n / 10;

cout << n % 10;
n = n / 10;

cout << n % 10;
n = n / 10;

cout << n % 10;
n = n / 10;
```

::right::

```c[高手版取数位.cpp]
int n;
cin >> n;

while(n!=0){
  cout << n % 10;
  n = n / 10;
}
```

<br>

高手版的程序，不仅可以处理4位数的**取数位**，只要在int范围内的所有正整数都可以取出来，我们不需要关注它有几位数。

如果不相信，试一下 **2147483647**，看一下能不能取出来。

> 取数位的程序，很重要！不仅可以运用在这里，在后面所学的进制转换还会发挥很大的威力。





---
layout: two-cols-header
---


### 3208：【例35.1】 分离整数的各个数位

::left::

【题目描述】

给你一个整数，要求从个位开始分离出它的每一位数字。

【输入】

输入一个整数，整数在 $1$ 到 $10^8$ 之间。

【输出】

从个位开始按照从低位到高位的顺序依次输出每一位数字。数字之间以一个空格分开。


```[输入样例]{lines:false}
123
```
```[输出样例]{lines:false}
3 2 1
```

::right::

<div v-click>

```c [参考答案.cpp]
#include <bits/stdc++.h>
using namespace std;

int main(){
	int n;
    cin >> n;

    while (n > 0){
        cout << n % 10 << " ";
        n = n / 10;
    }
	
	return 0;
}
```

</div>



---
layout: two-cols-header
---

::left::

### 3194：【例32.3】 数位积

给出一个非负整数,请求出n中各个数位上的数字之积。

【输入】

一开始有一个整数 T(1≤T≤100)，表示共有几组测试数据。接下来有T
个整数n(0≤n<2147483648)。

【输出】 输出数位数字乘积的结果。

【输入样例】

```text {lines: false}
3
356
123
9999
```

【输出样例】
```text {lines: false}
90
6
6561
```

::right::

<div v-click>

```c [题解.cpp]
int t;
cin >> t;
for (int i = 0; i < t; i++){
  long long n, s = 1;
  cin >> n;
  // 特殊情况 n为0， 如果是0，数位积不能是1
  if(n == 0) {
      cout << 0 << endl;
      continue;
  }
  while (n > 0){
      s = s * (n % 10);
      n = n / 10;
  }
  cout << s << endl;
}
```

> 注意： 在题目中，开始一行输入的T，是表示有多少行数据。因此需要for循环T次。在循环中，每次输入一个数，都要将这个数把数位分解出来，累乘，然后输出累乘结果。


> 这是for循环中套了一个while循环，这玩意叫做循环嵌套。
> 不要把两个循环关联起来，理解内层循环时，去掉外层循环。


</div>

---
layout: two-cols-header
---

### 3216：【例36.2】 计数问题

::left::

试计算在区间1到n的所有整数中，数字x(0≤x≤9)共出现了多少次？例如，在1到11中,即在1,2,3,4,5,6,7,8,9,10,11中，数字1出现了 4 次。

【输入】

2个整数 n, x，之间用一个空格隔开。对于 100% 的数据，1≤n≤1,000,000, 0≤x≤9。

【输出】

1个整数，表示 x 出现的次数。

【输入样例】

```text {lines:false}
11 1
```

【输出样例】
```text {lines:false}
4
```

::right::

<div v-click>

```c
int n, x, cnt = 0;

cin >> n >> x;
for (int i = 1; i <= n; i++){
  int temp = i;
  while(temp){
      if (temp % 10 == x) cnt++;
      temp = temp / 10;
  }
}
cout << cnt;
```

</div>


---
layout: two-cols-header
---

::left::

### 永真循环（死循环）

- 条件永远为真，永远执行的循环。也叫死循环。
- 死循环不能单独使用，必须配合break使用，满足一定条件，跳出这个循环。
> 死循环一般用于游戏开发的主循环中，在后面的游戏开发中，我们会一直使用它。
```c[格式]
while(true){
    需要执行的语句块
}
```

因此，死循环通常有两种方式

- 第一种方式是跳出循环的条件在中间。
- 第二种方式是跳出循环的条件在头部，因此**编程高手**通常也会将判断条件直接写在while循环的判断中。

:: right::

```c [方式1]
适合在循环中途判断退出
while(true){
    // 代码块

    if (条件){  // 条件一旦满足就跳出循环
        break;
    }

    // 代码块

}
```

```c [方式2]
while(true){
   if (条件成立){ // 当跳出循环的条件成立时，跳出循环。
      break;
   }
}
```
```c [方式2的另一种写法]
// 条件明确且在循环头部判断时，可直接写进 while
while (!条件) { // 当条件不成立时，跳出循环
    // 循环体
}
```
---
layout: two-cols-header
---

### 第几项

::left::

对于正整数 n, m, 求 s= 1 + 2 + 3 +...+n, 当加到第几项时，s的值会超过m?

【输入格式】

输入整数 m

【输出格式】

输出整数 n

【数据范围】

$1 \le m \le 40000$

```[输入样例] {lines:false}
1000
```
```[输出样例] {lines:false}
45
```

::right::


```c  [题解.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int m, s = 0;
    cin >> m;
    for (int i = 1; i < m; i++){
      s = s + i;
      if (s > m){
          cout << i;
          break;
      }
    }

    return 0;
}
```

这道题之前用for循环去做，是因为我们清楚的知道，i的值不可能超过 m。 

这道题，我们也可以用while循环去做，不用管循环多少次。只要超过m，结束循环就可以了。

---
layout: two-cols-header
---

### while循环版 —— 第几项 

::left::

<div v-click>

```c[方法1]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int m, s = 0;
    cin >> m;
    
    int i = 1;
    while (true){
        s = s + i;
        if (s > m){
          break;
        }
        i++;
    }
    cout << i;
    return 0;
}
```

</div>

::right::

<div v-click>

```c[方法2]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int m, s = 0;
    cin >> m;

    int i = 1;
    while (s <= m){
        s = s + i;
        i++;
    }
    cout << i-1; // 最后一次循环 s 大于 m, i 多加了1次。
    return 0;
}
```

</div>

<div v-click>

```[输入样例] {lines:false}
1000
```
```[输出样例] {lines:false}
45
```

</div>

---
layout: two-cols-header
---

::left::

### 多个数的和

这是一道简单的题，给你多个数字，计算这些数字的和。具体多少个，我也不清楚，只知道最后以0结束。

【输入格式】

输入多行数字，每行一个，最后以0为结束。

【输出格式】

输出一个整数，表示所有数字的和

【数据范围】

所有数字都在int范围内。

```[输入样例]{lines:false}
3
2
1
0
```

::right::

```[输出样例]{lines:false}
6
```

<br> <br>

<div v-click>

```c [题解]
long long s = 0;
int n;
while(true){
  cin >> n;
  if (n == 0) break;
  s = s + n;
}
cout << s;
```

</div>

---
layout: two-cols-header
---

::left::

### 3237：练39.2 蜗牛爬树

有一棵光滑的葡萄树高17分米，一只蜗牛从底部向上爬，每分钟爬3分米，但每爬一分钟后都要休息一分钟，休息期间又要滑下1分米。该蜗牛需要多少分钟才能爬到树顶？

【输入】

无。

【输出】

输出一个整数，表示蜗牛需要多少分钟才能爬到树顶。


```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
需要15分钟
```

::right::

<div v-click>

```c[方法1]
int n = 0, sum = 0;
while(sum < 17){
    if (n %2 == 0){
        sum = sum + 3;
    } else{
        sum = sum - 1;
    }
    n++;
}

cout << "需要" << n << "分钟";
```

</div>

<div v-click>

```c[方法2]
int n = 0, sum = 0;
while(true){
    if (sum >= 17) break;
    if (n %2 == 0){
        sum = sum + 3;
    } else{
        sum = sum - 1;
    }
    n++;
}
cout << "需要" << n << "分钟";
```

</div>

---
layout: two-cols-header
---

::left::

### 3214：练35.4 奶牛的数字游戏

奶牛们又在玩一种无聊的数字游戏。输得很郁闷的贝茜想请你写个程序来帮她在开局时预测结果。在游戏的开始，每头牛都会得到一个数 N。此时奶牛们的分数均为 0。如果 N是奇数，那么奶牛就会把它乘以 3后再加 1。如果 N是偶数，那么这个数就会被除以 2。数字每变动一次，这头奶牛就得到 1分。当 N的值等于 1时，游戏结束，此时的分数就是这头奶牛在这局游戏中的最终得分。

以下是 N的初始值为 5时，一局游戏的完整过程：

5→16→8→4→2→1。

【输入】

输入一个整数，整数在 1到 $10^6$ 之间。

【输出】

输出一个整数 N，即奶牛在这局游戏中的最终得分。数据保证每次数字变动后不会超过int范围。

::right::

```[输入样例]{lines:false}
112
```
```[输出样例]{lines:false}
20
```

<div v-click>

```c[方法1]
int n, cnt = 0;
cin >> n;
while(n != 1){
    if (n % 2 == 1) n = 3*n + 1;
    else n = n/2;
    cnt++;
}
cout << cnt;
```

</div>

<div v-click>

```c[方法2]{maxHeight:'170px'}
int n, cnt = 0;
cin >> n;
while (true){
    if (n == 1) break;
    if (n % 2 == 1) n = 3*n + 1;
    else n = n / 2;
    cnt++;
}
cout << cnt;
```
</div>

---
layout: two-cols-header
---
::left::

### 3207：练34.1 学习加法

在学习加法时，我发现“进位”特别容易出错。你的任务是计算两个三位数在相加时需要多少次进位。你编制的程序应当可以连续处理多组数据，直到读到两个 0（这是输入结束标记）。

【输入】输入两个正整数 m,n( m,n都是三位数)。

【输出】输出 m,n，相加时需要进位多少次。

```[输入样例] {lines:false}
123 456
555 555
123 594
0 0
```


```[输出样例] {lines:false}
0
3
1
```

::right::

<div v-click>

```c [题解] 
int m, n;
while (true){
    int cnt = 0;
    cin >> m >> n;
    if (m == 0 && n == 0) break;
    int a, b, c, x, y, z;
    a = m % 10;
    b = m / 10 % 10;
    c = m / 100;
    x = n % 10;
    y = n / 10 %10;
    z = n / 100;
    if (a + x >= 10){
        cnt++;
        b++;
    }
    if (b + y >= 10){
        cnt++;
        c++;
    }
    if (c + z >= 10){
        cnt++;
    }
    cout << cnt << endl;
}
```

</div>

---

### 循环次数未知

<br>

```c [格式]
int n;
while (cin >> n){
    代码块
}
```

<br>

C++ 中的多组输入（EOF 结束）写法：每次循环读取一个整数 n，直到遇到文件结束符（EOF）或输入非法字符（如字母）导致 cin >> n 失败为止。

**工作原理与结束方式**

cin >> n 会返回 cin 流的引用，在 while 条件中会隐式转换为 bool：读取成功为 true，失败或到末尾为 false。


---
layout: two-cols
---


### 3204：【例34.1】 计分程序 

电脑严老师，这学期正在教学生写 C++ 程序。评分标准是依照每一位学生在 OJ 上解出的题数，去计算出对应的得分。为了不让分数落差太大，因此他并不是采取每一题固定得分的方式，而是随着题数增加而调整每题的得分。规则如下：

答对题数在 0~ 10者，每题给 6分。题数在 11 ~ 20者，从第 11题开始，每题给 2 分。(前 10题还是每题给 6分)题数在 21~ 40者，从第 21题开始，每题给 1分。题数在 40以上者，一律 100分。

如此一来，只要写 10 题，就可以得到 60分，写 20题，就可以得到 80分，不过要得到满分 100分，则是要写到 40题，所以同学们分数的差距就大大地减少了。

不过问题来了，虽然学生们因为这样的计分程序而大大地提升了及格率，但因为严老师有 600多位学生，一个一个去计算真的是一件很吃力的

::right::

工作，所以现在想请你帮他写个程序解决这个问题。

【输入】
一个测试点包含多组测试数据，一共不超过 10组。每组测试数据只有一个整数 N(0≤N≤100)，代表学生在 OJ 上解出的题数。

【输出】
输出该位同学的得分。

```text [输入样例] {lines:false}
10
40
```
```text [输出样例] {lines:false}
60
100
```

<div v-click>

```c 
int n;
while(cin >> n){
  if (n <= 10) cout << 6*n << endl;
  else if (n <= 20) cout << 6*10 + (n-10)*2 << endl;
  else if(n <= 40) cout << 6*10 + 2*10 + (n-20) << endl;
  else cout << 100 << endl;
}
```

</div>

---
layout: two-cols-header
---

::left::

### 3205：【例34.2】 配对碱基链

脱氧核糖核酸（DNA）由两条互补的碱基链以双螺旋的方式结合而成。而构成 DNA 的碱基共有4种，分别为腺瞟呤（A）、鸟嘌呤（G）、胸腺嘧啶（T）和胞嘧啶（C）。我们知道，在两条互补碱基链的对应位置上，腺瞟呤总是和胸腺嘧啶配对，鸟嘌呤总是和胞嘧啶配对。你的任务就是根据一条单链上的碱基序列，给出对应的互补链上的碱基序列。

【输入】

一个字符串，表示一条碱基链。这个字符串只含有大写字母 A、T、G、C，分别表示腺瞟呤、胸腺嘧啶、鸟嘌呤和胞嘧啶。字符串长度不超过 255。

【输出】

一个只含有大写字母 A、T、G、C的字符串，为与输入的碱基链互补的碱基链。

::right::

```[输入样例] {lines:false}
ATATGGATGGTGTTTGGCTCTG
```
```[输出样例] {lines:false}
TATACCTACCACAAACCGAGAC
```

<div v-click>

```c
char c;
	
while(cin >> c){
  if (c == 'A'){
    cout << 'T';
  } else if (c == 'G'){
    cout << 'C';
  } else if (c == 'T'){
    cout << 'A';
  } else if (c == 'C'){
    cout << 'G';
  }
}
```

</div>



---
layout: cover
background: 
class: text-center
hideInToc: true
---

## 挑战

---

### 含 k 个 3的数

输入两个正整数m和k， 其中 1 < m < 100000, 1 < k < 5, 判断m是否能被19整除，且恰好含有k个3，如果满足条件，则输出YES，否则输出NO。 例如，输入：43833 3， 满足条件，输出 YES。 如果输入 39331 3， 尽管含有3个3，但不能被19整除，不满足条件，输出 NO。

【输入格式】

m 和 k 的值，中间用单个空格隔开

【输出格式】

满足条件时，输出YES, 不满足输出 NO。

<div class='w-1/2'>

```[输入样例] {lines:false}
43833 3
```
```[输出样例] {lines:false}
YES
```
</div>

**提示：** 先取数位，统计数位中含有3的数量，然后判断含3的数量与19的倍数是否同时成立。

---

### 最小值

编写一个程序求满足不等式 $1 + \frac{1}{2} + \frac{1}{3} + .... + \frac{1}{n} \ge m$ 的最小值。

其中 n, m 为正整数。

【输入格式】

输入 m

【输出格式】

输出 n

【数据范围】

$m\le11$

<div class='w-1/2'>

```[输入样例]{lines:false}
3
```
```[输出样例]{lines:false}
11
```

</div>

<!--

#include <bits/stdc++.h>
using namespace std;
int main(){
	int m;
	double s = 0;
	cin >> m;
	
	int n = 1;
	while (s < m){
		s = s + 1.0/n;
		n++;
	}
	cout << n-1;
	return 0;
}
-->

---

### 3236：练39.1 书香阁座位

风之巅小学的书香阁有312个座位，已知第一排有15个座位，以后每排比上一排增加2个座位，最后一排有几个座位？一共有几排？

试编一程序算一算。

【输入】

无。

【输出】

对于倒数第二行，输出最后一排的座位数。

对于最后一行，输出排数。


<div class='w-1/2'>

```[输入样例]{lines:false}
无
```
```[输出样例]{lines:false}
最后一排的座位数：37
排数：12
```

</div>

<!--

#include <bits/stdc++.h>
using namespace std;

int main(){
	int sum = 0, a = 15,  cnt = 0;
	while (sum < 312){
		sum = sum + a;
		a = a + 2;
		cnt++;
	}
	
	cout << "最后一排的座位数：" << a-2 << endl;
	cout << "排数：" << cnt;
	return 0;
}
-->

---

### 3206：【例34.3】 统计数字字符个数

输入一行字符，统计出其中数字字符的个数。

【输入】

一行字符串，总长度不超过 255。

【输出】

输出为 1 行，输出字符串里面数字字符的个数。

<div class='w-1/2'>

```[输入样例] {lines:false}
Peking University is set up at 1898.
```
```[输入样例] {lines:false}
4
```

</div>

<!--
#include<bits/stdc++.h>
using namespace std;

int main(){

    char c;
    int cnt = 0;
    while (cin >> c){
        if (c >= '0' && c <= '9') cnt++;
    }

    cout << cnt;


    return 0;
}
-->

---
layout: two-cols-header
---

### 角谷猜想

::left::

所谓角谷猜想，是指对于任意一个正整数，如果是奇数，则乘 3加 1，如果是偶数，则除以 2，得到的结果再按照上述规则重复处理，最终总能够得到 1。如，假定初始整数为 5，计算过程分别为

5→16→8→4→2→1。

【输入】

一个正整数N(N≤2,000,000)。

【输出】

从输入整数到 1的步骤，每一步为一行，每一部中描述计算过程。最后一行输出"End"。如果输入为 1，直接输出"End"。数据保证每次数字变动后不会超过int范围。

::right::

```[输入样例] {lines:false}
5
```
```[输出样例] {lines:false}
5*3+1=16
16/2=8
8/2=4
4/2=2
2/2=1
End
```

**小历史**

角谷猜想（又称考拉兹猜想、3n+1猜想或冰雹猜想）由德国数学家洛萨·考拉兹（Lothar Collatz）于 1937 年提出，后因日本数学家角谷静夫在 20 世纪 60 年代前后于美国高校传播而得名。它规则极简，却至今仍是数论中的未解难题。

---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看

---
layout: cover
class: text-left
background: ./image/3-8/1.jpg
---

## 第8节 循环嵌套

嵌套就是大肠包小肠

---
layout: two-cols-header
---

### 嵌套无所不在

::left::

在我们听过的故事中有从前有座山，山里有个庙，庙里有个老和尚，老和尚正在给小和尚讲故事，故事讲的是....。

在数学中，我们计算的算式括号套着括号。

在英语中，还有种语法叫做从句，就是句子里面套着一个句子。从句里面也可以再套一个从句...

台湾有种食物叫做 大肠包小肠。

你家里的电视正在播放电视剧，电视剧的人物的家里的电视也播放着电视剧···

在编程中的嵌套就循环中套着一个循环。不仅循环可以嵌套，之前我们学的分支语句也可以嵌套，甚至以后学的函数也有嵌套，不过它有个高大上的名字叫做——递归。

::right::

<br>
<br>

<img src="/image/3-8/2.jpg"  class="w-8/8" style="display: block; margin: 0 auto;"/>


---
layout: two-cols-header
---

### 梦中梦

进入第一层梦境，然后再进入第二层梦境，然后再进入第三层梦境。如果你想醒来，必须先结束第三层梦境，返回到第二层，然后结束第二层梦境，再返回第一层梦境，最后醒来。

这与循环嵌套的执行结构是一样的，先进入第一层，然后进入第二层；第二层执行完毕后，再回到第一层。

::left::

<img src='/image/dream.webp'>


::right::

```c [嵌套循环]
for (int i = 0; i < 2; i++){
    cout << "你真是个小天才" << endl;
    for (int j = 0; j < 2; j++){
        cout << "你说的没错！" << endl;
    }
    cout << endl;
}
```

<v-click>

```{lines:false}
你真是个小天才
你说的没错！
你说的没错！

你真是个小天才
你说的没错！
你说的没错！
```
</v-click>

---
layout: two-cols
---

### 循环嵌套的层级

<br>

````md magic-move

```cpp [循环嵌套] {|1,7|2-6|3,5|4|} 
for (int i = 0; i < 2; i++){
    cout << "你真是个小天才" << endl;
    for (int j = 0; j < 2; j++){
        cout << "你说的没错！" << endl;
    }
    cout << endl;
}
```

```cpp [缩进混乱]
    for (int i = 0; i < 2; i++){
cout << "你真是个小天才" << endl;
for (int j = 0; j < 2; j++){
cout << "你说的没错！" << endl;
}
cout << endl;
}
```

````


::right::

- 由第1行与第7行构成外层循环的边界
- 2-6行便是循环的内部，缩进一次，表示为循环内部。
- 3-4行是循环中的循环，也就是内层循环。再缩进一次，表示为内层循环的循环内部
- 循环嵌套：循环内部套一个循环。
- 外层循环：外部的循环
- 内层循环：内部的循环
  

> 缩进在嵌套循环中特别重要。尽管在C++中，缩进并非是必须的，但是没有缩进或者缩进错乱的代码是难以区分循环嵌套的。
> 在我们的程序中，正是因为有了缩进，才能清晰区分内层循环与外层循环。



---
layout: two-cols
---

### 嵌套循环执行详解

<br>

```c [嵌套循环] {|1|2|3|4|3|4|6|1|2|3|4|3|4|6|}
for (int i = 0; i < 2; i++){
    cout << "你真是个小天才" << endl;
    for (int j = 0; j < 2; j++){
        cout << "你说的没错！" << endl;
    }
    cout << endl;
}
```

```[输出] {lines:false}
你真是个小天才
你说的没错！
你说的没错！

你真是个小天才
你说的没错！
你说的没错！
```

::right::

1. 执行第1行，外层循环开始。
2. 执行第2行，进入外层循环。输出“你真是个小天才”
3. 执行第3行，内层循环开始。
4. 执行第4行，进入内层循环。输出“你说的没错！”
5. 回到第3行，第2次内层循环执行。
6. 执行第4行，进入内层循环。输出“你说的没错！”
7. 回到第3行。j<2条件不成立，内层循环结束，执行内层循环之后的语句。
8. 执行第6行，输出换行。
9. **回到第1行，开始第2次外层循环执行。**
10. 执行过程同2——8
11. **回到第1行，i<2不成立，外侧循环结束。**


---
layout: two-cols
---

### 星光防御矩阵

“报告指挥官，星际陨石带即将撞击前哨站！”
紧急时刻，防御系统需要激活能量护盾。护盾由一排紧挨着的星光发生器组成，每个发生器启动时都会在控制台的雷达屏幕上亮起一颗闪耀的星号 *。
雷达屏幕非常狭窄，所有亮起的星光必须紧密连成一行，中间不能有任何空格，也不能换行。


【题目描述】

给定一个正整数 n，表示需要激活的星光发生器数量。请你控制控制台，连续输出 n 个字符 *。

【输入格式】

输入共一行，包含一个正整数 n。

【输出格式】

输出共一行，包含连续的 n 个 *（中间无空格）。

```[输入样例]{lines:false}
5
```

```[输出样例] {lines:false}
*****
```

::right::

<img src="/image/3-8/3.jpg"  class ='w-3/4 mx-auto shadow' />

<br>

<v-click>

```c
int n;
cin >> n;

for (int i = 0; i < n; i++){
    cout << '*';
}
```

</v-click>


---
layout: two-cols
---

### 星光防御矩阵 II：全向护盾

“警报！单排能量护盾无法抵挡全方位覆盖的小行星群！”
指挥中心决定升级防御系统，开启 全向立体护盾矩阵。护盾网格一共分为 n 行，每一行都由 m 个紧密排列的星光发生器组成。
只有当全部 n 行、每行 m 颗星号 * 依次点亮并换行对齐时，立体矩阵护盾才能成功合拢。


【题目描述】

给定两个正整数 n 和 m，请你输出一个 n 行 m 列的字符 * 矩阵（每行连续输出 m 个 *，共输出 n 行）。

【输入格式】

输入共一行，包含两个正整数 n 和 m，中间用空格隔开。

【输出格式】

输出共 n 行，每行包含连续的 m 个 *。

<div class="grid grid-cols-2 gap-4 mt-3">
<div>

```text [输入样例] {lines:false}
3 5
```
</div>
<div>

```text [输出样例] {lines:false}
*****
*****
*****
```
</div>
</div>

::right::

<img src="/image/3-8/4.jpg"  class ='w-3/4 mx-auto shadow' />


<br>

````md magic-move

```cpp
for (int i = 0; i < m; i++){
    cout << '*';
}
cout << endl;
```

```cpp
for (int j = 0; j < n; j++){
    for (int i = 0; i < m; i++){
        cout << '*';
    }
    cout << endl;
}
```

```cpp
for (int i = 0; i < n; j++){
    for (int j = 0; j < m; i++){
        cout << '*';
    }
    cout << endl;
}
```
```cpp
int n, m;
cin >> n >> m;
for (int i = 0; i < n; j++){
    for (int j = 0; j < m; i++){
        cout << '*';
    }
    cout << endl;
}
```

````

<v-clicks>

- 先写内层循环，把完整的一行写出来
- 然后，再写外层循环，把完整的行数写出来

</v-clicks>

<v-click>

> 写外层循环时，注意内层循环缩进；每一行结束后，要换行；外层循环的变量不能与内层循环变量一样 

</v-click>

---
layout: two-cols
---

### 3230：练38.1 宇宙大爆炸

现在宇宙从第 0秒开始膨胀，每秒会膨胀一圈。第 1 秒时，宇宙的形状为

``` {lines:false}
*
```

第 2 秒时，宇宙的形状为

``` {lines:false}
***
***
***
````
………………

现在请你输出宇宙大爆炸后第 n 秒的形状。

【输入】

一个整数 n(1≤n≤100)。

【输出】

输出宇宙在第 n 秒的形状。

::right::

<div class="grid grid-cols-2 gap-3 items-start">

```[输入样例] {lines:false}
3
```

```[输出样例] {lines:false}
*****
*****
*****
*****
*****
```
</div>

> 找秒数与行、列之间的关系。在第1秒，行1，列1； 第2秒，行3，列3；第3秒，行5列5。想一想他们之间有什么规律?


<v-click>

``` cpp [题解]
int n;
cin >> n;

for (int i = 0; i < 2*n-1; i++){
    for (int j = 0; j < 2*n-1; j++){
        cout << '*';
    }
    cout << endl;
}
```

</v-click>


---
layout: two-cols
---

### 循环嵌套中变量的变化

<br>

```cpp
for (int hour = 0; hour < 12; hour++){
    cout << hour << "时" << endl;
    for (int minute = 0; minute < 60; minute++){
        cout << minute << " ";
    }
    cout << endl;
}
```
<br>

``` [输出] {lines:false, maxHeight:'250px'}
0时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
1时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
2时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
3时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
4时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
5时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
6时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
7时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
8时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
9时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
10时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
11时
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59
```

::right::

- 外层循环就像时针：走得慢，每跳 1 格（执行 1 次）。
- 内层循环就像分针：走得快，时针每走 1 格，分针就要完整地走完一整圈（执行全部次数）。

<br>

<div class="flex flex-col items-center justify-center gap-6">
  <div class="transform scale-90">
    <clock  />
  </div>
</div>


---
layout: two-cols-header
---

### 时分秒三层循环

<br>

::left::

``` cpp [时分秒]
for (int hour = 0; hour < 12; hour++){
    cout << hour << "时" << endl;
    for (int minute = 0; minute < 60; minute++){
        cout << minute << " " endl;
        for (int second = 0; second < 60; second++){
            cout << second << " ";
        }
        cout << endl;
    }
    cout << endl;
}
```

::right::

<div class="flex flex-col items-center justify-center gap-6">
  <div class="transform scale-100">
    <clock  />
  </div>
</div>

---
layout: two-cols
---

### 数字序列阵列

【题目描述】

小蓝正在学习程序设计中的双重循环结构。

老师给他布置了一个基础的排版任务：请在屏幕上输出一个由数字组成的矩形阵列。这个阵列共有 $n$ 行，每一行都按顺序输出从 0 到 6 的连续整数，数字之间不加空格。

【输入格式】

输入一行n。

【输出格式】输出共 $n$ 行，每行包含 $7$ 个连续的数字 0123456。

```[输入样例]
4
```

```[输出样例]
0123456
0123456
0123456
0123456
```

::right::

- 先写内层循环
- 再写外层循环

<v-click>

```cpp [题解]
int n;
cin >> n;

for (int i = 0; i < n; i++){
    for (int j = 0; j < 7; j++){
        cout << j;
    }
    cout << endl;
}
```

</v-click>

<br>

<v-click>

> 熟练以后，可以先写外层循环。按照 **外层控制行，内层控制列** 的思路来写。

</v-click>

---
layout: two-cols
---

### 数字方阵

给定一个正整数 $n$（$1 \le n \le 9$），请使用双层循环输出一个由数字组成的 $n \times n$ 方阵。

要求如下：

一共有 $n$ 行；

每行有 $n$ 个数字；

第 $i$ 行（$1 \le i \le n$）全部由数字 $i$ 组成，数字之间不加空格，每行结束后换行。

【输入格式】

输入一行，包含一个正整数 $n$。

【输出格式】

输出 $n$ 行，每行包含 $n$ 个相同的数字，表示对应的数字方阵。

```cpp [样例输入] {lines:false}
4
```

::right::

```cpp [样例输出] {lines:false}
1111
2222
3333
4444
```

<v-click>

```c
int n;

cin >> n;

for (int i = 1; i <= n; ++i) {       // 控制行
    for (int j = 1; j <= n; ++j) {   // 控制列
        cout << i;                   // 关键：同一行数字相同，输出外层变量 i
    }
    cout << '\n';
}
```

</v-click>

---
layout: two-cols
---


### 竖纹交替装饰墙

学校编程社团继续完善“数字与符号墙”的布局设计。在固定 $3$ 行的竖纹方案基础上，社团希望把行数也做成可输入的参数：给定任意 $n$ 行、$m$ 列的格子规格，每一行都按列号 c 的奇偶性交替排列 * 和 #，从而生成可灵活伸缩的竖向条纹墙面。

【题目描述】

给定两个正整数 $n$ 和 $m$（$1 \le n, m \le 20$），请使用双层嵌套循环输出一个 $n$ 行、每行 $m$ 个字符的竖纹图案。
图案规则如下：

共有 $n$ 行，每行有 $m$ 个字符；

每一行都从第 $1$ 列开始，按 *、#、*、#……的顺序交替输出；

符号仅与列号有关，各行对应同一列的字符完全相同。

【输入格式】

输入一行，包含两个正整数 $n$ 和 $m$，中间用空格分隔。

::right::

【输出格式】

输出 $n$ 行，每行包含 $m$ 个字符（* 或 #），字符之间无空格，每行结束后换行。

<div class="grid grid-cols-2 gap-6 items-start">
<div>

```[输入样例]{lines:false}
3 6
```
</div>

<div>

```[输入样例] {lines:false}
*#*#*#
*#*#*#
*#*#*#
```

</div>

</div>

<v-click>

```cpp [题解]
int n, m;
cin >> n >> m;

for (int i = 0; i < n; i++) { // 外层控制行：共 n 行
    for (int j = 0; j < m; c++) { // 内层控制列：每行 m 列，仅随列号 j 变化
        if (j % 2 == 0) {
            cout << "*";
        } else {
            cout << "#";
        }
    }
    cout << endl; // 当前行结束后换行
}
```

</v-click>

---
layout: two-cols
---

### 交错棋盘阵

给定两个正整数 $n$ 和 $m$（$1 \le n, m \le 20$），请使用双层嵌套循环输出一个 $n$ 行、每行 $m$ 个字符的交替符号方阵。

符号由 * 和 # 组成，规则如下：

从第 $1$ 行第 $1$ 列开始，第 $1$ 行以 * 开头，随后相邻字符交替为 * 和 #；

从第 $2$ 行起，每一行的开头符号与上一行的开头符号相反（即第 $2$ 行以 # 开头，第 $3$ 行以 * 开头，以此类推），同一行内
相邻字符依然交替出现。

【输入格式】

输入一行，包含两个正整数 $n$ 和 $m$，中间用空格分隔。

【输出格式】

输出 $n$ 行，每行包含 $m$ 个字符（* 或 #），字符之间无空格，每行结束后换行。

::right::

<div class="grid grid-cols-2 gap-6 items-start">
<div>

```[输入样例] {lines:false}
3 6
```
</div>

<div>

```[输出样例] {lines:false}
*#*#*#
#*#*#*
*#*#*#
```

</div>
</div>

>  把行跟列相加，看一下有什么规律。

<v-click>

```cpp [题解] 
int n, m;
cin >> n >> m;

for (int i = 0; i < n; i++){
    for (int j = 0; j < m; j++){
        if ((i + j) % 2 == 0){
            cout << "*";
        } else{
            cout << "#";
        }
    }
    cout << endl;
}
```

</v-click>

---
layout: two-cols
---


### 3215：【例36.1】 计算矩阵边缘元素之和

【题目描述】
输入一个整数矩阵，计算位于矩阵边缘的元素之和。所谓矩阵边缘的元素，就是第一行和最后一行的元素以及第一列和最后一列的元素。

【输入】

第一行分别为矩阵的行数 m 和列数 n（m<100，n<100），两者之间以一个空格分开;接下来输入的m行数据中，每行包含n个整数（取值范围为 [0, 9]），整数之间以一个空格分开。

【输出】

输出对应矩阵的边缘元素和。

```[输入样例] {lines:false}
3 3
3 4 1
3 7 1
2 0 1
```
```[输出样例] {lines:false}
15
```

::right::

<v-click>

```cpp [题解]
int m, n, sum = 0;
cin >> m >> n;
for (int i = 0; i < m; i++){
    for (int j = 0; j < n; j++){
        int a;
        cin >> a;
        if (i==0 || i == m-1 || j == 0 || j == n-1){
            sum = sum + a;
        }
    }
}

cout << sum;
```

</v-click>

---
layout: two-cols
---

### 3218：练36.1 矩阵对角线元素之和

给定一个 3×3 的矩阵，请你求出对角线元素之和。

【输入】

按照行优先顺序输入一个 3×3 矩阵，每个矩阵元素均为整数且取值范围为 [1,9]。

【输出】

输出从左下角到右上角这条对角线上的元素之和。

```[输入样例] {lines:false}
1 2 3
3 4 5
6 0 1
```

```[输出样例] {lines:false}
13
```

::right::

<v-click>

``` cpp [题解]
int sum = 0;
for (int i = 0; i < 3; i++){
    for (int j = 0; j < 3; j++){
        int a;
        cin >> a;
        if(i+j == 2){
            sum = sum + a;
        }
    }
}

cout << sum;
```

</v-click>



---
layout: two-cols
---

### 四种三角形，探索 行与列之间的关系

<div class="grid grid-cols-2 gap-3 items-start">

``` [1号] 
*
**
***
****
*****
******
*******
********
*********
**********
```

``` [2号]
**********
*********
********
*******
******
*****
****
***
**
*
```

``` [3号]
**********
-*********
--********
---*******
----******
-----*****
------****
-------***
--------**
---------*
```

``` [4号]
---------*
--------**
-------***
------****
-----*****
----******
---*******
--********
-*********
**********
```

</div>


::right::

> 1 号三角形,第1行有1列,第2行有2列... 第n行有n列
>
> 2 号三角形,第1行有10-0列,第2行有10-1列..第i行有10-(i+1)列

````md magic-move

```cpp
for (int i = 1; i <= n; i++){
    for (int j = 1; j <= n; j++){
        cout << "*";
    }
    cout << endl;
}
```

```cpp
for (int i = 1; i <= n; i++){
    for (int j = 1; j <= n-(i-1); j++){
        cout << "*";
    }
    cout << endl;
}
```

````

<br>

<v-click>

> 3号三角形，每一列可以看做由1号三角形与2号三角形的组合。
>
> 4号三角形，每一列可以看做由2号三角形与1号三角形的组合。

````md magic-move

```cpp
for (int i = 1; i <= n; i++){
    for (int j = 1; j <= i-1; j++){
        cout << "-";
    }
    for (int j = 1; j <= n-(i-1); j++) {
        cout << "*";
    }
    cout << endl;
}
```

```cpp
for (int i = 1; i <= n; i++){
    for (int j = 1; j <= n-i; j++){
        cout << "-";
    }
    for (int j = 1; j <= i; j++) {
        cout << "*";
    }
    cout << endl;
}
```

````

</v-click>


---
layout: two-cols
---

### 输出九九乘法表

<div class="grid grid-cols-2 gap-3 items-start">
<div>

```[乘法表1]{lines:false}
1  2  3  4  5  6  7  8  9 
2  4  6  8 10 12 14 16 18 
3  6  9 12 15 18 21 24 27 
4  8 12 16 20 24 28 32 36 
5 10 15 20 25 30 35 40 45 
6 12 18 24 30 36 42 48 54 
7 14 21 28 35 42 49 56 63 
8 16 24 32 40 48 56 64 72 
9 18 27 36 45 54 63 72 81 
```
</div>

<div>

```[乘法表2] {lines:false}
1 
2  4 
3  6  9 
4  8 12 16 
5 10 15 20 25 
6 12 18 24 30 36 
7 14 21 28 35 42 49 
8 16 24 32 40 48 56 64 
9 18 27 36 45 54 63 72 81
```
</div>
</div>

```[乘法表3] {lines:false}
1*1= 1 
1*2= 2 2*2= 4 
1*3= 3 2*3= 6 3*3= 9 
1*4= 4 2*4= 8 3*4=12 4*4=16 
1*5= 5 2*5=10 3*5=15 4*5=20 5*5=25 
1*6= 6 2*6=12 3*6=18 4*6=24 5*6=30 6*6=36 
1*7= 7 2*7=14 3*7=21 4*7=28 5*7=35 6*7=42 7*7=49 
1*8= 8 2*8=16 3*8=24 4*8=32 5*8=40 6*8=48 7*8=56 8*8=64 
1*9= 9 2*9=18 3*9=27 4*9=36 5*9=45 6*9=54 7*9=63 8*9=72 9*9=81 
```

::right::

<v-click>

````md magic-move

```cpp
for (int i = 1; i <= 9; i++){
    for (int j = 1; j <= 9; j++){
        print("%2d", i*j);
    }
}
```

```cpp
for (int i = 1; i <= 9; i++){
    for (int j = 1; j <= i; j++){
        print("%2d", i*j);
    }
}
```

````

</v-click>

<v-click>

```cpp
for (int i = 1; i <= 9; i++){
    for (int j = 1; j <= i; j++){
        printf("%d*%d=%2d ", j, i, j*i);
    }
    cout << endl;
}
```

</v-click>

<br>

<v-click>

> 最重要的是**找出行与列之间的变化规律**，在乘法表3中，第二个数都是一样的，因此必然是行。第一个数是只有在每一列变化，因此，必然是列。列的起始都是从1开始的，所以j = 1; 列的数量与行正好是相等的，因此 j <= i;

</v-click>


---
layout: two-cols
---

### 鸡兔同笼


农场里关着鸡和兔子，已知它们的总头数是 $35$，总腿数是 $94$（每只鸡有 $2$ 条腿，每只兔子有 $4$ 条腿）。请你编写一个 C++ 程序，求出鸡和兔子各有多少只。

【输入格式】

无输入。

【输出格式】

输出一行，包含两个整数，分别表示鸡的数量和兔子的数量，中间用空格隔开。

<div class="grid grid-cols-2 gap-3 items-start">

```[样例输入] {lines:false}
无
```

```[样例输出] {lines:false}
23 12
```
</div>

<br>

> 这道题需要使用枚举法，不同于之前所学的枚举法，之前所学的枚举法都是一个变量。判断质数、韩信点兵、爸爸的年龄都是单个变量枚举。而在这里我们需要枚举2个变量所组成的所有组合，才能解出这道题。

::right::

```
2*0 + 4*0 = 94
2*0 + 4*1 = 94
2*0 + 4*2 = 94
...
2*0 + 4*35 = 94
```

<v-click>

```cpp
for (int x = 0; x <= 35; x++){
    for (int y = 0; y <= 35; y++){
        if (2*x + 4*y == 94 && x + y == 35){
            cout << x << " " << y << endl;
        }
    }
}
```
</v-click>

<v-click>

```
2*0 + 4*35 = 94
2*1 + 4*34 = 94
2*2 + 4*33 = 94
...
2*35 + 4*0 = 94
```

```cpp
for (int x = 0; x <= 35; x++){
    if (2*x + 4*(35-x) == 94) {
        cout << x << " " << 35 - x << endl;
    }
}
```

</v-click>

---
layout: two-cols
---

### 3239：练39.4 百钱买百鸡

百钱买百鸡问题：3文钱可以买1只公鸡，2文钱可以买1只母鸡，1文钱可以买3
只小鸡，要用100文钱买100只鸡，求公鸡，母鸡，小鸡各多少只？

【输入】

无。

【输出】

第一行分别输出公鸡，母鸡，小鸡，按每个词语占5个字符的宽度。接着输出各种公鸡、母鸡、小鸡的数量，依次由小到大，每种情况各占一行,并每个整数占5个字符的宽度。

```[输入样例] {lines:false}
无
```

```[输出样例] {lines:false}
公鸡  母鸡 小鸡
5   32   63
10   24   66
15   16   69
20    8   72
```

::right::

> 三个种类，需要三层循环进行枚举

``` {lines:false}
3*1 + 2*1 + 1/3 = 100
3*1 + 2*1 + 2/3 = 100
3*1 + 2*1 + 3/3 = 100
...
3*1 + 2*1 + 98/3 = 100
3*1 + 2*1 + 99/3 = 100
3*1 + 2*1 + 100/3 = 100
...
3*1 + 2*2 + 1/3 = 100
3*1 + 2*2 + 2/3 = 100
3*1 + 2*2 + 3/3 = 100
...
```

<v-click>

````md magic-move

```cpp
printf("公鸡   母鸡   小鸡\n");
for (int i = 1; i <= 100; i++){
    for (int j = 1; j <= 100; j++){
        for (int k = 1; k <= 100; k++){
            if(3*i+2*j+k/3==100 && i+j+k == 100 && k%3==0){ 
                printf("%5d%5d%5d\n", i, j, k);
            }
        }
    }
}
```

```cpp
printf("公鸡   母鸡   小鸡\n");
for(int i=1;i<=100;i++){
    for(int j=1;j<=100-i;j++){
        int k=100-i-j;
        if(3*i+2*j+k/3==100 && k%3==0) {
            printf("%5d%5d%5d\n", i, j, k);
        }
    }
}
```

````

</v-click>

> 减少枚举范围可以有效的降低运行时间


---
layout: two-cols
---

### 单循环赛制对战表

<img src="/image/3-8/6.jpeg" class='w-3/4 mx-auto rounded shadow'>

在世界杯小组赛中，某个小组共有 $n$ 支球队参赛，比赛采用单循环赛制（任意两支不同的球队之间恰好进行一场比赛，不区分主客场顺序，即 A vs B 与 B vs A 是同一场对决）。

请帮助赛程编排人员核对场次总数与每一轮的对阵安排。

【题目描述】

给定一个正整数 $n$（$2 \le n \le 16$），表示某小组共有 $n$ 支球队，编号依次为 1 到 n。

请按如下规则输出所有单循环对战组合：


::right::

球队两两配对，同一支球队不能和自己比赛（即 i != j）；

每对组合只输出一次，按照编号从小到大排列：外层循环变量 i 从 1 到 n - 1，内层循环变量 j 从 i + 1 到 n；

每行输出一对比赛双方，格式为 球队i vs 球队j（或直接输出 i vs j）。


【输入格式】

输入一行，包含一个正整数 $n$，表示参赛球队数量。

【输出格式】

按顺序输出所有不重复的对战组合，每行一场比赛，格式为 i vs j。



<div class="grid grid-cols-2 gap-3 items-start">

```[样例输入] {lines:false}
4
```

```[样例输出] {lines:false}
1 vs 2
1 vs 3
1 vs 4
2 vs 3
2 vs 4
3 vs 4
```
</div>

---
layout: two-cols
---

### 单循环赛制对战表

<MatchCombinationAnim :default-n="4" />

::right::

> 每个球队只可能跟后面的球队组队，不可能跟前面的球队组队
>
> 因此，外层循环，只需要枚举到i-1； 内层循环从 i+1 开始，到 n。

<br>

<v-click>

```cpp [题解]
int n;
cin >> n;

for (int i = 1; i <= n-1; i++){
    for (int j = i+1; j <= n; j++){
        cout << i << " vs " << j;
    }
    cout << endl;
}
```

</v-click>

<br>

<v-click>

> 单循环赛制，从组合的视角看，就是从 $n$ 支球队中任选 2 支组成一场比赛，且不计先后顺序（A 对 B 与 B 对 A 是同一场），总场次为 $\binom{n}{2} = \frac{n(n-1)}{2}$；写成嵌套循环时，让第二层下标严格大于第一层（j > i），就能做到每场对决不重不漏。
>
> 
</v-click>

---
layout: two-cols
---

### 校园接力赛三人小队名单

学校田径运动会举办“三人团体接力赛”，共有 $n$ 名参赛队员报名，编号依次为 1 到 n。赛事组委会需要用 C++ 编写程序，枚举所有不重复的三人小队组合（小队由 3 名编号互不相同的队员组成，不区分队内站位或先后顺序，例如 (1, 2, 3) 与 (1, 3, 2) 算作同一支三人小队，不重复输出）。

【题目描述】

给定一个正整数 $n$（$3 \le n \le 18$），表示共有 $n$ 名队员，编号为 1 至 n。

请按以下规则生成三人小队组合：

每支小队由 $3$ 名编号互不相同的队员组成；

每种无序组合只输出一次，满足严格递增顺序 i < j < k：

每行输出一组三人小队，格式为 i - j - k；

最后一行输出总组合数，格式为 Total teams: 组数。



【输入格式】

输入一行，包含一个正整数 $n$，表示队员总人数。

::right::


【输出格式】

按顺序输出所有不重复的三人小队（每行一个 i - j - k），最后输出 Total teams: 组数。

<div class="grid grid-cols-2 gap-3 items-start">

```[样例输入]{lines:false}
4
```

```[样例输出] {lines:false}
1 - 2 - 3
1 - 2 - 4
1 - 3 - 4
2 - 3 - 4
Total teams: 4
```

</div>


<br>

> 提示: 最外层循环变量 i 从 1 到 n - 2；中间层循环变量 j 从 i + 1 到 n - 1；最内层循环变量 k 从 j + 1 到 n；

<v-click>

```cpp [题解] {maxHeight:'180px'}
int n, total = 0;
cin >> n;
for (int i = 1; i <= n-2; i++){
    for (int j = i+1; j <= n-1; j++){
        for (int k = j+1; k <= n; k++){
            cout << i << "-" << j << "-" << k << endl;
            total++;
        }
    }
}
cout << "Total teams:" << total;
```
</v-click>


---

## 挑战

---
layout: two-cols-header
---

### 3224：练37.1 有规律图形

【题目描述】

试编一个程序，在三行中每行输出5个“∗”号。

【输入】

无。

【输出】

在三行中输出5个“∗”号。

::left::

```[输入样例] {lines:false}
无
```

::right::

```[输入样例]{lines:false}
*****
*****
*****
```

---

### 计算矩阵内部元素之和

输入一个整数矩阵，计算位于矩阵内部的元素之和。所谓矩阵内部的元素，就是除了第一行、最后一行、第一列和最后一列之外的所有元素。如果矩阵没有内部元素（例如只有 1 行或 2 行），则输出 0。

【输入】

第一行分别为矩阵的行数 \(m\) 和列数 \(n\)（\(1 \le m, n < 100\)），两者之间以一个空格分开；

接下来输入的 \(m\) 行数据中，每行包含 \(n\) 个整数（取值范围为 \([0, 9]\)），整数之间以一个空格分开。

【输出】
输出对应矩阵的内部元素和。

```[输入样例] {lines:false}
4 4
1 2 3 4
5 6 7 8
9 1 2 3
4 5 6 7
```

```[输出样例] {lines: false}
16
```

---

### 计算方阵主、副对角线元素之和

输入一个 \(n \times n\) 的整数方阵，计算位于方阵主对角线（从左上角到右下角）和副对角线（从右上角到左下角）上的所有元素之和。注意：如果 \(n\) 为奇数，两条对角线交叉处的中心元素只能计算一次。

【输入】

第一行为方阵的行数（列数）\(n\)（\(1 \le n < 100\)）；

接下来输入的 \(n\) 行数据中，每行包含 \(n\) 个整数（取值范围为 \([0, 9]\)），整数之间以一个空格分开。

【输出】

输出对应方阵的两条对角线元素之和。

```[输入样例] {lines:false}
3
1 2 3
4 5 6
7 8 9
```
```[输出样例] {lines:false}
25
```

---
layout: two-cols
---

### 剪刀石头布

在 C++ 课堂中，老师用数字编码表示“剪刀石头布”的出拳选项：

0 表示剪刀

1 表示石头

2 表示布

在正式判定胜负之前，需要先生成一份完整对阵表，列出两位玩家所有可能的出拳组合（共 $3 \times 3 = 9$ 种）。

【题目描述】

无需输入。请使用双层嵌套循环，按外层玩家 i（0 到 2）、内层玩家 j（0 到 2）的顺序，输出全部对阵组合，不需要判断输赢。

每行输出格式为：i vs j。

【输出格式】

共 $9$ 行，每行一个 i vs j。

::right::

```[样例输入]{lines:false}
无
```

```[样例输出] {lines:false}
0 vs 0
0 vs 1
0 vs 2
1 vs 0
1 vs 1
1 vs 2
2 vs 0
2 vs 1
2 vs 2
````

<!--

#include <bits/stdc++.h>
using namespace std;

int main() {
    for (int i = 0; i <= 2; i++) {
        for (int j = 0; j <= 2; j++) {
            cout << i << " vs " << j << "\n";
        }
    }
    return 0;
}

-->

---
layout: two-cols
---

### 剪刀石头布2

在 C++ 嵌套循环课堂中，老师用数字编码表示“剪刀石头布”的出拳选项：

0 表示剪刀
1 表示石头
2 表示布

现在将参与人数从两人扩展为三人。在讨论胜负或特殊规则之前，需要先列出三人同时出拳的所有可能组合（共 $3 \times 3 \times 3 = 27$ 种）。

题目描述

无需输入。请使用三层嵌套循环，按第一位玩家 i（0 到 2）、第二位玩家 j（0 到 2）、第三位玩家 k（0 到 2）的顺序，输出全部出拳组合，不需要判断输赢。

每行输出格式为：i vs j vs k。

输出格式

共 $27$ 行，每行一个 i vs j vs k。

::right::

```[输入样例] {lines:false}
无
```

```[输出样例 前10行示意] {lines:false}
0 vs 0 vs 0
0 vs 0 vs 1
0 vs 0 vs 2
0 vs 1 vs 0
0 vs 1 vs 1
0 vs 1 vs 2
0 vs 2 vs 0
0 vs 2 vs 1
0 vs 2 vs 2
1 vs 0 vs 0
```


---
layout: two-cols
---

### 校园编程社两人搭档名单

学校程序设计社团举办双人协作赛，共有 $n$ 名成员报名，学号/编号依次为 1 到 n。指导老师需要生成一份两人搭档名单，要求任意两名不同成员之间都可以组成一个搭档小组，但不区分先后顺序（例如 1 & 2 与 2 & 1 是同一对搭档，不会重复安排）。

请你编写 C++ 程序，使用双层嵌套循环按顺序输出所有不重复的两人搭档组合及总组数。

【题目描述】

给定一个正整数 $n$（$2 \le n \le 20$），表示共有 $n$ 名社团成员，编号为 1 至 n。

请按以下规则生成搭档名单：

每对搭档由两名编号不同的成员组成（自己不能和自己搭档）；

每对组合只输出一次，外层循环变量 i 从 1 到 n - 1，内层循环变量 j 从 i + 1 到 n；

每一行输出一对搭档，格式为 i & j；

最后一行输出总搭档组数，格式为 Total pairs: 组数。

::right::

【输入格式】

输入一行，包含一个正整数 $n$，表示成员人数。

【输出格式】

先按顺序输出所有不重复的两人搭档组合（每行一个 i & j），最后输出 Total pairs: 组数。

<div class="grid grid-cols-2 gap-3 items-start">

```[样例输入] {lines:false}
4
```

```[样例输出] {lines:false}
1 & 2
1 & 3
1 & 4
2 & 3
2 & 4
3 & 4
Total pairs: 6
```
</div>

<!--

#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int cnt = 0;
    for (int i = 1; i <= n - 1; i++) {         // 外层：第一位成员编号 i
        for (int j = i + 1; j <= n; j++) {     // 内层：第二位成员编号 j（j > i，保证不重不漏）
            cout << i << " & " << j << "\n";
            cnt++;
        }
    }

    cout << "Total pairs: " << cnt << "\n";
    return 0;
}

-->

---

### 3219：练36.2 不定方程求解

给定正整数a，b，c。求不定方程 ax+by=c关于未知数x和y的所有非负整数解组数。

【输入】

一行，包含三个正整数a，b，c，两个整数之间用单个空格隔开。每个数均不大于1000。

【输出】

一个整数，即不定方程的非负整数解组数。

<div class="grid grid-cols-2 gap-3 items-start">

```[输入样例] {lines:false}
2 3 18
```

```[输出样例] {lines:false}
4
```

</div>

<!--
#include <bits/stdc++.h>
using namespace std;

int main(){
	int a, b, c, cnt = 0;
    cin >> a >> b >> c;

    for (int x = 0; x <= 1000; x++){
        for (int y = 0; y <= 1000; y++){
            if (a*x + b*y == c) cnt++;
        }
    }

    cout << cnt;
	
	return 0;
}
-->
---
layout: cover
background: https://picsum.photos/1200/675?_=${Math.random()}
class: text-center
hideInToc: true
---

## 谢谢观看

---
layout: cover
class: text-center
background: https://cover.sli.dev
---

# 第四章 C++与游戏开发

- 从某种角度来说，大多数游戏世界的特征便是时间——虚拟世界按照它自己的节奏运行着。
- 作为世界的建造者，我们必须创造时间并打磨用来驱动游戏巨大时钟的齿轮。

---
layout: cover
class: text-left
background: https://picsum.photos/1200/675?_=${Math.random()}
---

## 第1节 游戏开发基本介绍

---
layout: two-cols-header
---

::left::

### 最早的电子游戏--Cathode-Ray Tube Amusement Device（1947）
<br>

- 阴极射线管娱乐装置

<video src="/video/4/The Cathode Ray Tube Amusement Device (1947).mp4"  controls width="680" />

::right::



**玩法**

屏幕画面（纯物理覆盖）：飞机目标、云朵等背景图像并不是由电子信号生成的，而是直接印刷在透明的塑料薄膜上，贴在圆形阴极射线管屏幕的表面。

导弹光点（电子束控制）：屏幕上唯一能动的东西是一个代表“炮弹/导弹”的电子光点。

操作方式：玩家通过控制面板上的旋钮调节偏转电压，从而改变电子束光点的飞行轨迹和速度，瞄准贴膜上的飞机目标。

命中判定与爆炸效果：当玩家按下发射按钮，光点飞向目标并在预设时间停止。如果光点停在贴膜上的飞机范围内，电路会触发一次电子束散焦（Defocus），使光点瞬间扩大并变模糊，以此模拟“炮弹爆炸”的视觉效果。

---
layout: two-cols-header
---

::left::

### 最早的电子游戏--OXO (1952)
<br>

- 井字棋

<video src="/video/4/OXO1952.mp4"  controls width="680" />

::right::


**对战模式**：人机对战（玩家 vs 剑桥大学 EDSAC 计算机 AI）。

**玩法**：与现代井字棋规则完全一致——在 3×3 的棋盘上轮流落子，先将三个相同符号（O 或 X）连成横、竖、斜一条线者获胜。

**操作方式**：玩家使用一台类似老式转盘电话的拨号盘。棋盘 9 个格子对应数字 1 到 9，拨动对应数字即可在阴极射线管屏幕上落子，随后电脑瞬间计算并自动回应落子。



---
layout: two-cols-header
---

::left::

### 最早的电子游戏--Tennis for Two (1958)

<br>

- 双人网球


<video src="/video/4/Tennis for Two.mp4"  controls width="680" />

::right::

**对战模式**：双人本地对战（无电脑 AI，必须两人游玩）。

**核心玩法**：在示波器屏幕上呈现网球场的侧面剖视图（一条水平地面线，中间竖起一条短线代表球网）。双方将一颗发光的小球击过球网，如果球触网、出界或在己方场地弹跳两次，对方得分。

**操作方式**：每名玩家手持一个定制铝制控制器，上面只有两个零件：

旋钮：调节击球的角度（向上挑高或平抽）。

按钮：当球飞到己方半场时按下按钮将球击回。

**技术亮点**：模拟计算机内置了真实的重力加速度与空气阻力计算，甚至可以通过内部开关调节“地球重力”或“月球低重力”。

---
layout: two-cols-header
---

::left::

### 最早的电子游戏--Spacewar! (1962)
<br>

- 太空大战


<video src="/video/4/Spacewar.mp4"  controls width="680" />

::right::

**对战模式**：双人本地对战。

**核心玩法**：两名玩家各自驾驶一艘飞船（细长的“楔形船”与圆润的“针形船”），在充满繁星的宇宙中互相发射鱼雷击毁对方。屏幕正中央有一颗恒星，会持续对两艘飞船产生万有引力，玩家必须不断喷射推进器抵抗引力，否则会被吸入恒星坠毁。

**操作方式**：早期直接拨动 PDP-1 计算机面板上的物理拨动开关，后来改用定制手柄，包含 4 项基本操作：

左转 / 右转：调整飞船机头朝向（在无阻力太空中，飞船会保持惯性漂移）。

引擎推进：向机头方向加速，用来抵消中央恒星的引力或追击对手。

发射鱼雷：发射有限数量的直线弹药。

超空间跳跃（Hyperspace）：紧急避险按键，飞船会瞬间消失并随机传送到屏幕任意位置，但每次使用都有一定概率导致飞船直接自爆


---
layout: two-cols-header
---

::left::

### 最早的电子游戏--Pong (1972)
<br>

- 庞


<video src="/video/4/Pong (1972 Atari).mp4"  controls width="680" />

::right::

**对战模式**：双人本地对战。

**核心玩法**：极简化的俯视角乒乓球。屏幕左右两侧各有一条竖直的白色短线（球拍），中间一条虚线代表球网。双方上下移动球拍反弹一颗方形光点，未接住球则对方得 1 分，先得 11 分者获胜。

**核心设计细节**：球拍被划分为 8 个判定区——用球拍正中心击球，球会水平飞回；用球拍边缘击球，球会以大角度斜向高速弹出，且每次对打回合越长，球速越快。




---

### raylib 作品

网址： https://www.raylib.com/

<video src="/video/raylib.mp4"  controls width="680" style="display: block; margin: 0 auto;"/>

---

### raylib 简介

raylib 是一个简单易用的开源跨平台 C 语言视频游戏编程库，由西班牙巴塞罗那的大学讲师 Ramon Santamaria（网名 raysan5）于 2013 年创立。
它不提供庞大的可视化编辑器，而是以“纯代码”的方式让开发者专注于游戏逻辑与创意，非常适合游戏开发教学、快速原型设计、独立小游戏以及图形工具开发。

核心特点与架构

• 零外部依赖。所有必需的底层库（如音频、窗口管理、图像解码等）均已直接内嵌在源码中，编译和配置环境极其简单，开箱即用。

• 灵感与 API 设计。受经典的 Borland BGI 图形库和微软 XNA 框架启发，函数命名极其直观（如 DrawCircle、LoadTexture），几乎不需要查阅复杂的文档就能猜出用法。

• 模块化架构。底层由多个独立模块组成，包括负责窗口与输入的 core、封装不同版本 OpenGL 的 rlgl、2D 图形绘制 shapes、3D 模型渲染 models、音频处理 raudio 以及 3D 数学计算库 raymath。

• 跨平台与多语言支持。原生支持 Windows、Linux、macOS、Android、树莓派（Raspberry Pi）以及网页端（HTML5/WebAssembly）。虽然使用 C99 编写，但社区已为其提供了超过 70 种编程语言的绑定（如 Python、Go、Rust、C#、Lua 等）。

• 宽松的开源协议。采用 zlib 许可证，允许开发者免费将其用于商业或闭源项目，无需公开自己的游戏源码。

---

### raylib 官网

<br>

<img src="/image/04/raylib.png"  class="w-6/8" style="display: block; margin: 0 auto;"/>

https://www.raylib.com/

---
layout: two-cols-header
---

### 1.0 生命周期

::left::

<br>

<img src="/image/04/raylib_game_loop_full2.jpg"  class="w-8/8" style="display: block; margin: 0 auto;"/>


::right::

游戏循环（Game loop）：标准游戏循环或生命周期由 4 部分组成： 

**初始化（Initialization）**

**更新（Update）** 

**绘制（Draw)**

**销毁释放（DeInitialization）**

> 注意 更新与绘制是在循环里面的

---
layout: center
---

### 1.1 生命周期示例代码


```c [生命周期示例] {|5-12|15-16|18-23|26-27}{maxHeight:'500px'}
#include "raylib.h"

// 程序主入口
int main(void){
    // 1 初始化
    const int Width = 800;
    const int Height = 450;

    InitWindow(Width, Height, "游戏生命周期");

    SetTargetFPS(60); // 设置游戏按每秒 60 帧（FPS）运行

    //  主游戏循环
    while (!WindowShouldClose()) {   // 检测窗口关闭按钮或 ESC 键
        // 2 更新
        // 此处更新你的变量

        // 3 绘制
        BeginDrawing();
            ClearBackground(RAYWHITE);

            DrawText("恭喜你创建了第一个窗口", 190, 200, 20, LIGHTGRAY);
        EndDrawing();
    }

    // 4. 销毁释放
    CloseWindow();        // 关闭窗口

    return 0;
}
```
<img class="this-float-img rounded shadow" src="/image/04/game_life.png"  />

<style>

.this-float-img {
  position: fixed !important; 
  bottom: 100px !important;
  right: 30px !important;
  width: 150px !important; /* 根据需要调整图片宽度 */
}

</style>


---

### 1.2 游戏生命周期 VS 动物生命周期

<br>

<img src="/image/04/life.jpg"  class="w-6/8" style="display: block; margin: 0 auto;"/>


---

### 2.0 基本图形绘制函数

```c {lines:false} 
void DrawCircle(int centerX, int centerY, float radius, Color color);                              
// 绘制颜色填充的圆
void DrawCircleLines(int centerX, int centerY, float radius, Color color);                         
// 绘制圆轮廓
void DrawRectangle(int posX, int posY, int width, int height, Color color);                        
// 绘制填充颜色的长方形
void DrawRectangleLines(int posX, int posY, int width, int height, Color color);                   
// 绘制长方形轮廓

```

- <Speak> draw </Speak> :绘制
- <Speak> center </Speak> :中心
- <Speak> radius </Speak> : 半径 
- <Speak> circle </Speak> : 圆
- <Speak> line </Speak> : 线
- <Speak> rectangle </Speak> : 长方形
-  pos : <Speak> position </Speak> 缩写, 位置
- <Speak> width </Speak>: 宽
- <Speak> height </Speak>: 高


<img class="this-float-img rounded shadow" src="/image/04/coordinateCircleAndRect.jpeg"  />

<style>

.this-float-img {
  position: fixed !important; 
  bottom: 80px !important;
  right: 60px !important;
  width: 400px !important; /* 根据需要调整图片宽度 */
}

</style>


---
layout: center
---

### 2.1 基本图形示例代码

```c [基本图形示例代码] {|24-32|}{maxHeight:'500px'}
#include "raylib.h"

int main(void){
    // 初始化
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "基本图形绘制");

    SetTargetFPS(60);              // 设置游戏按每秒 60 帧（FPS）运行
    //--------------------------------------------------------------------------------------

    // 主循环
    while (!WindowShouldClose()) { // 检测窗口关闭按钮或 ESC 键

        // 绘制
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawText("some basic shapes available on raylib", 20, 20, 20, DARKGRAY);

            // 圆形和圆形边线
            DrawCircle(screenWidth/5, 120, 35, DARKBLUE);
            DrawCircleLines(screenWidth/5, 340, 80, DARKBLUE);

            // 矩形和矩形边线
            DrawRectangle(screenWidth/4*2 - 60, 100, 120, 60, RED);
            DrawRectangleLines(screenWidth/4*2 - 40, 320, 80, 60, ORANGE);  
            // 线段
            DrawLine(18, 42, screenWidth - 18, 42, BLACK);

            // 注意：将所有基于线条的图形集中绘制，以优化内部绘制过程
            // 这样，所有线条都可以在一次绘制过程中完成渲染

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // 释放资源
    //--------------------------------------------------------------------------------------
    CloseWindow();        // 关闭窗口并释放 OpenGL 上下文
    //--------------------------------------------------------------------------------------
}
```

<img class="float-img rounded shadow" src="/image/04/basic.png">

---

### 3.0 键盘输入检测函数

<br>

```c {|1|}
bool IsKeyPressed(int key);                             
// 检查是否按下了一次键
bool IsKeyPressedRepeat(int key);                       
// Check if key has been pressed again
bool IsKeyDown(int key);                                
// 检查是否按下了键
bool IsKeyReleased(int key);                            
// 检查按键是否已释放一次
bool IsKeyUp(int key);                                  
// 检查是否未按下按键
```

只需要掌握IsKeyPressed即可。

- <Speak> key </Speak>: 按键（键盘）
- <Speak> press </Speak>: 按下
- <Speak> repeat </Speak>: 重复
- <Speak> down </Speak>: 向下
- <Speak> up </Speak>: 向上


---
layout: center
---

### 3.1 键盘输入检测示例代码


```c [键盘输入检测示例代码]{|19-24|all} {maxHeight:'500px'}
#include "raylib.h"

int main(void){
    // 初始化
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib [core]example - input keys");

    Vector2 ballPosition = { (float)screenWidth/2, (float)screenHeight/2 };

    SetTargetFPS(60);               // 将游戏的目标帧率设置为每秒 60 帧
    //--------------------------------------------------------------------------------------

    // 主游戏循环
    while (!WindowShouldClose()){    // 检测窗口关闭按钮或 ESC 键
        // 更新
        //----------------------------------------------------------------------------------
        if (IsKeyDown(KEY_RIGHT)) ballPosition.x += 2.0f;
        if (IsKeyDown(KEY_LEFT)) ballPosition.x -= 2.0f;
        if (IsKeyDown(KEY_UP)) ballPosition.y -= 2.0f;
        if (IsKeyDown(KEY_DOWN)) ballPosition.y += 2.0f;
        //----------------------------------------------------------------------------------

        // 绘制
        //----------------------------------------------------------------------------------
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawText("move the ball with arrow keys", 10, 10, 20, DARKGRAY);

            DrawCircleV(ballPosition, 50, MAROON);

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // 释放资源
    //--------------------------------------------------------------------------------------
    CloseWindow();        // 关闭窗口并释放 OpenGL 上下文
    //--------------------------------------------------------------------------------------

    return 0;
}

```

<img class="float-img rounded shadow" src="/image/04/input.gif">


---
layout: two-cols-header
---


### 4.0 鼠标检测函数

```c {lines:false} {|1|}
bool IsMouseButtonPressed(int button);                  
// 检查是否按下了一次鼠标按钮
bool IsMouseButtonDown(int button);                     
// 检查是否按下了鼠标按钮
bool IsMouseButtonReleased(int button);                 
// 检查鼠标按钮是否已释放一次
bool IsMouseButtonUp(int button);                       
// 检查是否未按下鼠标按钮
int GetMouseX(void);                                    
// 获取鼠标位置X
int GetMouseY(void);                                    
// 获取鼠标位置X
Vector2 GetMousePosition(void);                         
// 获取鼠标位置
```


只需掌握IsMouseButtonPressed即可

::left::

- <Speak> mouse </Speak>: 鼠标
- <Speak> button </Speak>: 按键（鼠标）
- <Speak> press </Speak>: 按下
- <Speak> down </Speak>: 向下

::right::

- <Speak> release </Speak>： 释放，放开
- <Speak> get </Speak>: 获取
- <Speak> pos </Speak>: postion的缩写， 位置



---
layout: center
---

### 4.1 鼠标检测函数示例代码


```c {|23-33|} {maxHeight:'500px'}
#include "raylib.h"

//------------------------------------------------------------------------------------
// 程序主入口
//------------------------------------------------------------------------------------
int main(void){
    // 初始化
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib [core] example - input mouse");

    Vector2 ballPosition = { -100.0f, -100.0f };
    Color ballColor = DARKBLUE;

    SetTargetFPS(60);               // 将游戏的目标帧率设置为每秒 60 帧
    //---------------------------------------------------------------------------------------

    // 主游戏循环
    while (!WindowShouldClose())  {  // 检测窗口关闭按钮或 ESC 键
        // 更新
        //----------------------------------------------------------------------------------
       
        ballPosition = GetMousePosition();

        if (IsMouseButtonPressed(MOUSE_BUTTON_LEFT)) ballColor = MAROON;
        else if (IsMouseButtonPressed(MOUSE_BUTTON_MIDDLE)) ballColor = LIME;
        else if (IsMouseButtonPressed(MOUSE_BUTTON_RIGHT)) ballColor = DARKBLUE;
        else if (IsMouseButtonPressed(MOUSE_BUTTON_SIDE)) ballColor = PURPLE;
        else if (IsMouseButtonPressed(MOUSE_BUTTON_EXTRA)) ballColor = YELLOW;
        else if (IsMouseButtonPressed(MOUSE_BUTTON_FORWARD)) ballColor = ORANGE;
        else if (IsMouseButtonPressed(MOUSE_BUTTON_BACK)) ballColor = BEIGE;
        //----------------------------------------------------------------------------------

        // 绘制
        //----------------------------------------------------------------------------------
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawCircleV(ballPosition, 40, ballColor);

            DrawText("move ball with mouse and click mouse button to change color", 10, 10, 20, DARKGRAY);
            DrawText("Press 'H' to toggle cursor visibility", 10, 30, 20, DARKGRAY);

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // 释放资源
    //--------------------------------------------------------------------------------------
    CloseWindow();        // 关闭窗口并释放 OpenGL 上下文
    //--------------------------------------------------------------------------------------

    return 0;
}
```


<img class="float-img rounded shadow" src="/image/04/mousemove.gif"  />

---

### 5.0 绘制文字函数


```c {lines: false}
void DrawText(const char *text, int posX, int posY, int fontSize, Color color);         
//绘制文本(使用默认字体)
const char *TextFormat(const char *text, ...);                                          
//带变量的文本格式(sprintf()样式)
```

- <Speak> draw </Speak>: 绘制
- <Speak> text </Speak>: 文本、文字
- <Speak> font </Speak>: 字体、字形
- <Speak> size </Speak>: 大小、尺寸、尺码
- <Speak> format </Speak>: 格式、版式、形式



**文本与字体说明**：

绘制文本时，raylib 会在 `InitWindow()` 时加载一款默认字体，使用以下函数绘制文本时会用到该字体：


---
layout: center
---

### 5.1 绘制文字示例代码

```c {|31-37|}{maxHeight:'500px'}
#include "raylib.h"

int main(void){
    // 初始化
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib [text] example - format text");

    int score = 100020;
    int hiscore = 200450;
    int lives = 5;

    SetTargetFPS(60);     // 设置程序的帧速率
    //--------------------------------------------------------------------------------------

    // 主循环
    while (!WindowShouldClose()) {
        // 更新
        //----------------------------------------------------------------------------------
        // 在这里更新变量
        //----------------------------------------------------------------------------------

        // 绘制
        //----------------------------------------------------------------------------------
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawText(TextFormat("Score: %08d", score), 200, 80, 20, RED);

            DrawText(TextFormat("HiScore: %08d", hiscore), 200, 120, 20, GREEN);

            DrawText(TextFormat("Lives: %02d", lives), 200, 160, 40, BLUE);

            DrawText(TextFormat("Elapsed Time: %02.02f ms", GetTime()), 200, 220, 20, BLACK);

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // 释放资源
    //--------------------------------------------------------------------------------------
    CloseWindow();        // 关闭窗口并释放 OpenGL 上下文
    //--------------------------------------------------------------------------------------

    return 0;
}
```

<img class="float-img rounded shadow" src="/image/04/text.gif"  />

---

### 6.0 碰撞检测函数


```c {lines:false}
bool CheckCollisionRecs(Rectangle rec1, Rectangle rec2);                                           
// 检查两个Rectangle之间的碰撞
bool CheckCollisionCircles(Vector2 center1, float radius1, Vector2 center2, float radius2);        
// 检查两个圆之间的碰撞
bool CheckCollisionCircleRec(Vector2 center, float radius, Rectangle rec);                         
// 检查圆和Rectangle之间的碰撞
```

- <Speak> check </Speak>: 检查
- <Speak> collision </Speak>: 碰撞
- <Speak> rectangle </Speak>: 长方形
- <Speak> center </Speak>: 中心
- <Speak> radius </Speak>: 半径
- <Speak> vector </Speak>: 向量，Vector2在此表示有两个元素的数组，也可以用数组代替。

---
layout: center
---

### 6.1 圆形与圆形、矩形碰撞检测示例代码

```c {|24-25|33-42|48-54|} {maxHeight:'500px'} 
#include "raylib.h"

// 程序主入口
int main(void) {
    // 1. 初始化
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib 示例 - 圆形碰撞检测");

    SetTargetFPS(60);               // 设置游戏按每秒 60 帧（FPS）运行

    // 鼠标圆形参数
    Vector2 mouseCircleCenter = { 100.0f, 100.0f };
    float mouseCircleRadius = 35.0f;

    // 固定的目标圆
    Vector2 targetCircleCenter = { 260.0f, 230.0f };
    float targetCircleRadius = 55.0f;

    // 固定的目标矩形
    Rectangle targetRec = { 470.0f, 165.0f, 180.0f, 120.0f };

    Color targetCircleColor = BLUE;         // 目标圆的颜色
    Color targetRecColor = SKYBLUE;            // 目标矩形的颜色

    // 主游戏循环
    while (!WindowShouldClose()) {  // 检测窗口关闭按钮或 ESC 键
        // 2. 更新
        mouseCircleCenter = GetMousePosition();

        // 检测圆与矩形是否碰撞
        if (CheckCollisionCircleRec(mouseCircleCenter, mouseCircleRadius, targetRec)){
            targetRecColor = ORANGE;
        } else{
            targetRecColor = SKYBLUE;
        }
        if  (CheckCollisionCircles(mouseCircleCenter, mouseCircleRadius, targetCircleCenter, targetCircleRadius)){
            targetCircleColor = RED;
        } else{
			targetCircleColor = BLUE;
        }

        // 3. 绘制
        BeginDrawing();
            ClearBackground(RAYWHITE);

            // 绘制目标圆（碰撞时变红，否则为蓝色）
            DrawCircleV(targetCircleCenter, targetCircleRadius, targetCircleColor);
            DrawCircleLinesV(targetCircleCenter, targetCircleRadius, DARKBLUE);

            // 绘制目标矩形（碰撞时变橙色，否则为浅蓝色）
            DrawRectangleRec(targetRec, targetRecColor);
            DrawRectangleLinesEx(targetRec, 2, DARKBLUE);

            // 绘制跟随鼠标的圆形
            DrawCircleV(mouseCircleCenter, mouseCircleRadius, Fade(GREEN, 0.5f));
            DrawCircleLinesV(mouseCircleCenter, mouseCircleRadius, DARKGREEN);

            // 提示与碰撞状态
            DrawText("Move mouse circle to test collision with circle and rectangle", 20, 20, 20, DARKGRAY);
            

        EndDrawing();
    }

    // 4. 释放资源
    CloseWindow();                  // 关闭窗口

    return 0;
}

```

<img class="float-img rounded shadow" src="/image/04/circleC.gif"  />

---
layout: center
---

### 6.2 矩形与圆形、矩形碰撞检测函数

```c {|23-24|33-43|49-55|}{maxHeight:'500px'}
#include "raylib.h"

// 程序主入口
int main(void) {
    // 1. 初始化
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib 示例 - 矩形碰撞检测");

    SetTargetFPS(60);               // 设置游戏按每秒 60 帧（FPS）运行

    // 跟随鼠标移动的矩形
    Rectangle mouseRec = {0.0f, 0.0f, 100.0f, 70.0f };

    // 固定的目标圆（用于测试 矩形-圆）
    Vector2 targetCircleCenter = {260.0f, 230.0f };
    float targetCircleRadius = 55.0f;

    // 固定的目标矩形（用于测试 矩形-矩形）
    Rectangle targetRec = { 470.0f, 165.0f, 180.0f, 120.0f };

    Color targetCircleColor = BLUE;         // 目标圆的颜色
    Color targetRecColor = SKYBLUE;            // 目标矩形的颜色

    // 主游戏循环
    while (!WindowShouldClose()) {  // 检测窗口关闭按钮或 ESC 键
        // 2. 更新
        Vector2 mousePos = GetMousePosition();
        mouseRec.x = mousePos.x - mouseRec.width / 2.0f;
        mouseRec.y = mousePos.y - mouseRec.height / 2.0f;

        // 检测圆与矩形是否碰撞
        if (CheckCollisionCircleRec(targetCircleCenter, targetCircleRadius, mouseRec)){
            targetCircleColor = RED;
        } else{
            targetCircleColor = BLUE;
        }
        if  (CheckCollisionRecs(mouseRec, targetRec)){
            targetRecColor = ORANGE;
        } else{
            targetRecColor = SKYBLUE;
        }

        // 3. 绘制
        BeginDrawing();
            ClearBackground(RAYWHITE);

            // 绘制目标圆（碰撞时变红，否则为蓝色）
            DrawCircleV(targetCircleCenter, targetCircleRadius, targetCircleColor);
            DrawCircleLinesV(targetCircleCenter, targetCircleRadius, DARKBLUE);

            // 绘制目标矩形（碰撞时变橙色，否则为浅蓝色）
            DrawRectangleRec(targetRec, targetRecColor);
            DrawRectangleLinesEx(targetRec, 2, DARKBLUE);

            // 绘制跟随鼠标的矩形
            DrawRectangleRec(mouseRec, Fade(GREEN, 0.5f));
            DrawRectangleLinesEx(mouseRec, 2, DARKGREEN);

            // 绘制提示文字
            DrawText("Move mouse rectangle to test collision with circle and rectangle", 20, 20, 20, DARKGRAY);

        EndDrawing();
    }

    // 4. 释放资源
    CloseWindow();                  // 关闭窗口

    return 0;
}

```

<img class="float-img rounded shadow" src="/image/04/rectC.gif"  />

---

### 7.0 音频

```c {lines:false}
void InitAudioDevice(void);                                     
//初始化音频设备和上下文
void CloseAudioDevice(void);  
//关闭音频设备和上下文
Sound LoadSound(const char *fileName);  
//从文件加载音频
void PlaySound(Sound sound);   
//播放音频
void UnloadSound(Sound sound);                                  
//卸载音频
```
- init: <Speak> initialize </Speak>初始化
- <Speak> audio </Speak> : 声音 （尤指录音、广播或电子设备传输的声音信号）
- <Speak> sound </Speak> : 声音，声响（自然界或物体发出的各种声音，如风声、脚步声）
- <Speak> Device </Speak> : 设备
- <Speak> play </Speak> : 播放
- <Speak> unload </Speak> : 卸载
- <Speak> load </Speak> : 装载，载入

---
layout: center
---

### 7.1 音频示例代码

```c {|11|13-14|23-24|42-45|} {maxHeight:'500px'}
#include "raylib.h"

int main(void){
    // 1 初始化
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib [audio] example - sound loading");

    InitAudioDevice();      // 初始化音频设备

    Sound fxWav = LoadSound("resources/sound.wav");         // 下载.wav音效文件
    Sound fxOgg = LoadSound("resources/target.ogg");        // 下载.ogg音效文件

    SetTargetFPS(60);               // 设置游戏按每秒 60 帧（FPS）运行
    //--------------------------------------------------------------------------------------

    // 主循环
    while (!WindowShouldClose()) {
        // 2. 更新
        //----------------------------------------------------------------------------------
        if (IsKeyPressed(KEY_SPACE)) PlaySound(fxWav);      // 播放 .wav 声音
        if (IsKeyPressed(KEY_ENTER)) PlaySound(fxOgg);      // 播放 .ogg 声音
        //----------------------------------------------------------------------------------

        // 3. 绘制
        //----------------------------------------------------------------------------------
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawText("Press SPACE to PLAY the WAV sound!", 200, 180, 20, LIGHTGRAY);
            DrawText("Press ENTER to PLAY the OGG sound!", 200, 220, 20, LIGHTGRAY);

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // 4. 释放资源
    //--------------------------------------------------------------------------------------
    UnloadSound(fxWav);     // 卸载声音数据
    UnloadSound(fxOgg);     // Unload sound data

    CloseAudioDevice();     // 关闭声音设备

    CloseWindow();          // 关闭窗口
    //--------------------------------------------------------------------------------------

    return 0;
}
```

<video src="/video/4/sound.mp4" class="float-img rounded shadow" controls />

---

### 8.0 音乐

```c {lines:false}

Music LoadMusicStream(const char *fileName);                    
//从文件加载音乐流
void PlayMusicStream(Music music);                              
//开始播放音乐
void UpdateMusicStream(Music music);  
//更新音乐流的缓冲区
void UnloadMusicStream(Music music);                            
//卸载音乐流
```

- <Speak> load </Speak>:加载
- <Speak> music </Speak> : 音乐、乐曲
- <Speak> play </Speak>: 播放
- <Speak> stream </Speak>: 小溪、水流
- <Speak> update </Speak>: 更新
- <Speak> unload </Speak>: 卸载


---
layout: center
---

### 8.1 音乐示例代码

```c {|11|13|15|25|43-45|}{maxHeight:'500px'}
#include "raylib.h"

int main(void){
    // 1. 初始化
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib [audio] 音乐示例");

    InitAudioDevice();              // 初始化音频设备

    Music music = LoadMusicStream("resources/country.mp3");  // 下载音乐

    PlayMusicStream(music);   // 播放音乐


    SetTargetFPS(60);               // 设置游戏按每秒 60 帧（FPS）运行
    //--------------------------------------------------------------------------------------

    // 主循环
    while (!WindowShouldClose()) {
        // 2. 更新数据
        //----------------------------------------------------------------------------------
        UpdateMusicStream(music);   // 将新的数据更新到缓存区

        //----------------------------------------------------------------------------------

        // 3. 绘制
        //----------------------------------------------------------------------------------
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawText("MUSIC SHOULD BE PLAYING!", 255, 150, 20, LIGHTGRAY);

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // 4. 释放资源
    //--------------------------------------------------------------------------------------
    UnloadMusicStream(music);   // 卸载音乐缓存

    CloseAudioDevice();         // 关闭音频设备

    CloseWindow();              // 关闭窗口
    //--------------------------------------------------------------------------------------

    return 0;
}
```

<video src="/video/4/music.mp4" class="float-img rounded shadow" controls />

---
layout: two-cols-header
---

::left::

### 界面管理

<img src="/image/04/game.jpg"  class="w-7/8"/>

游戏界面是对游戏生命周期的细化，在我们的框架中是把生命周期划分为Start, GamePlay, End三个阶段。每个阶段彼此独立，互不相通。

一个阶段结束后，可以跳转到下一个阶段。正如人的生命周期一样，可以划分为不同的阶段——婴儿、童年、少年、青年、壮年、老年。

一个阶段结束后，可以通往下一个阶段，但是不能跨越中间的阶段，跨越到不相邻的阶段。例如不能从童年阶段一下跨到青年阶段。

::right::

但是与人的生命不同的是游戏的生命周期可以重来，在一个生命周期内无法得到的，可以再下一次得到。这也是令你游戏上瘾的原因之一。

管理游戏不同界面的方式有多种，我们将从最简单的一种开始——基于当前游戏状态的界面管理。在游戏循环（Update/Draw）中，只需检查当前游戏状态，然后更新并绘制所需的数据。

我们将游戏划分为三个界面 Start(开始), GamePlay(游戏)， End(结束) 三个部分。

在我们的游戏中，Start与End通常是固定的。因此，我们可以将这几个部分保持不变。

所以，你需要关注的是在GamePlay状态下，**数据的更新**以及**图形的绘制**。



---
layout: center
---

### 界面管理框架

```c [界面框架管理]{|4|29-39|41-60|62-64|} {maxHeight:'500px'}
#include <raylib.h>

// 窗口初始化与界面（状态）管理
const int START = 0, GAMEPLAY = 1, ENDING = 2;

// TODO: 在此处定义所需的结构体

int main(){

  // 1 初始化（Init）
  //----------------------------------------------------------------------

    const int Width = 800, Height = 450;
    InitWindow(Width, Height, "界面框架");

    // 游戏所需变量
    int screen = START;    // 当前游戏界面状态

    // TODO: 在此处定义并初始化游戏变量

    SetTargetFPS(60);        // 设置目标帧率（每秒帧数 FPS）

    //--------------------------------------------------------------------

    // 主游戏循环

    while (!WindowShouldClose()){  // 检测窗口关闭按钮或 ESC 键

        // 2 更新 (Update)
        //--------------------------------------------------------------------

        if (screen == START){

        } else if (screen == GAMEPLAY){

        } else if (screen == ENDING){

        }
        //--------------------------------------------------------------------

        // 3 绘制（Draw)

        //--------------------------------------------------------------------

        BeginDrawing();
            ClearBackground(RAYWHITE);

            if (screen == START){

            } else if (screen == GAMEPLAY){

            } else if (screen == ENDING){

            }

        EndDrawing();

        //---------------------------------------------------------------------

    }

    // 注意：在此处卸载所有已加载的资源（纹理、字体、音频等）

    CloseWindow();       // 关闭窗口并销毁 OpenGL 上下文

    return 0;
}
```

---

### Vecter2 与 Rectangel

```c [raylib 中的定义]
// Rectangle, 4 components
typedef struct Rectangle {
    float x;                // Rectangle top-left corner position x
    float y;                // Rectangle top-left corner position y
    float width;            // Rectangle width
    float height;           // Rectangle height
} Rectangle;

// Vector2, 2 components
typedef struct Vector2 {
    float x;                // Vector x component
    float y;                // Vector y component
} Vector2;
```

以上是C语言定义结构体的方法

```c [声明]
Rectangle rect = {30.f, 40.f, 50.f, 100.f};
Vector2 v = {100.f, 90.f};
```


---
layout: two-cols-header
---



### 帧速率

::left::

<br>


<img src="/image/04/fps.jpg"  class="w-6/8"/>

::right::


帧速率（FPS，Frames Per Second）是指视频或游戏画面在每一秒内刷新或显示的静止图像数量。

帧速率越高，画面看起来就越流畅、连贯，动态模糊也会越少。比如，传统电影通常采用 24 FPS 来营造经典的胶片质感；

日常电视节目和网络视频多为 30 FPS 或 60 FPS，能提供清晰顺滑的观看体验；而在电子竞技和大型游戏中，玩家往往追求 120 FPS 甚至更高的帧速率，以获得更快的响应速度和更丝滑的操作手感。

- <Speak> Frame </Speak>
- <Speak> Per </Speak>
- <Speak> Second </Speak>


---
layout: cover
background: 
class: text-center
hideInToc: true
---

## 谢谢观看



---
layout: cover
class: text-left
background: https://picsum.photos/1200/675?_=${Math.random()}
---


## 第2节 接球小游戏


---
layout: center
---

### 游戏框架


```c [游戏框架]{|6-12|15-24|26-42|45|} {maxHeight:'500px'}
#include <raylib.h>

const int START = 0, GAMEPLAY = 1, ENDING   = 2;

int main() {
	const int w = 640, h = 480;
	InitWindow(w, h, "击球小游戏");
	SetTargetFPS(30);
	
	int screen = START;
	int score = 0;
	
	
	while (!WindowShouldClose()) {
		// 更新数据
		if (screen == START) {
			if (IsKeyPressed(KEY_ENTER)) {
				screen = GAMEPLAY;
			}
		} else if (screen == GAMEPLAY) {
		
		} else if (screen == ENDING) {
			
		}
		
		// 绘制图形
		BeginDrawing();
		ClearBackground(BLACK);
		
		if (screen == START) {
			DrawText("HIT BALL GAME", 165, 150, 36, WHITE);
			DrawText("Press ENTER to Start", 165, 230, 20, LIGHTGRAY);
			DrawText("Use LEFT / RIGHT to move paddle", 165, 270, 20, GRAY);
		} else if (screen == GAMEPLAY) {
			
		} else if (screen == ENDING) {
			DrawText("GAME OVER", 215, 140, 36, RED);
			DrawText(TextFormat("Final Score : %d", score), 235, 205, 24, WHITE);
			DrawText("Press ENTER to Restart", 125, 270, 20, LIGHTGRAY);
		}
		
		EndDrawing();
	}
	
	CloseWindow();
	return 0;
}
```
<img class="float-img rounded shadow" src="/image/04/hit_ball01.gif"  />

---

### 初始化与数据更新

```c  [初始化与数据更新] {|27-31|} {maxHeight:'500px'}
#include <raylib.h>

const int START = 0, GAMEPLAY = 1, ENDING   = 2;

int main() {
	const int w = 640, h = 480;
	InitWindow(w, h, "击球小游戏");
	SetTargetFPS(30);
	
	int screen = START;
	int score = 0;
	
	// 小球
	float bx = w / 2.0, by = 50, br = 20, bvx = 1, bvy = 0, a = 0.2;
	
	// 板子
	float px = w / 2.0-50, py = h - 50, pw = 100, ph = 20, pdx = 10;
	
	
	while (!WindowShouldClose()) {
		// 更新数据
		if (screen == START) {
			if (IsKeyPressed(KEY_ENTER)) {
				screen = GAMEPLAY;
			}
		} else if (screen == GAMEPLAY) {
			
			bx += bvx;
			by += bvy;
			bvy += a;
			
		} else if (screen == ENDING) {
			
		}
		
		// 绘制图形
		BeginDrawing();
		ClearBackground(BLACK);
		
		if (screen == START) {
			DrawText("HIT BALL GAME", 165, 150, 36, WHITE);
			DrawText("Press ENTER to Start", 165, 230, 20, LIGHTGRAY);
			DrawText("Use LEFT / RIGHT to move paddle", 165, 270, 20, GRAY);
		} else if (screen == GAMEPLAY) {
			DrawCircleLines(bx, by, br, WHITE);
			DrawRectangleLines(px, py, pw, ph, WHITE);
			DrawText(TextFormat("Score : %d", score), w - 150, 50, 20, RED);
		} else if (screen == ENDING) {
			DrawText("GAME OVER", 215, 140, 36, RED);
			DrawText(TextFormat("Final Score : %d", score), 235, 205, 24, WHITE);
			DrawText("Press ENTER to Restart", 125, 270, 20, LIGHTGRAY);
		}
		
		EndDrawing();
	}
	
	CloseWindow();
	return 0;
}
```

<img class="float-img rounded shadow" src="/image/04/hit_ball02.gif"  />

---
layout: center
---

### 键盘事件与碰撞检测

```c {|32-34|36-42|44-55} {maxHeight:'500px'}
#include <raylib.h>

const int START = 0, GAMEPLAY = 1, ENDING   = 2;

int main() {
	const int w = 640, h = 480;
	InitWindow(w, h, "击球小游戏");
	SetTargetFPS(30);
	
	int screen = START;
	int score = 0;
	
	// 小球
	float bx = w / 2.0, by = 50, br = 20, bvx = 1, bvy = 0, a = 0.2;
	
	// 板子
	float px = w / 2.0-50, py = h - 50, pw = 100, ph = 20, pdx = 10;
	
	
	while (!WindowShouldClose()) {
		// 更新数据
		if (screen == START) {
			if (IsKeyPressed(KEY_ENTER)) {
				screen = GAMEPLAY;
			}
		} else if (screen == GAMEPLAY) {
			
			bx += bvx;
			by += bvy;
			bvy += a;
			
			// 按下左键，向左移动；按下右键，向右移动
			if (IsKeyDown(KEY_LEFT)) px -= pdx;
			else if (IsKeyDown(KEY_RIGHT)) px += pdx;
			
			// 板子接球反弹与计分
			if (CheckCollisionCircleRec({bx, by}, br, {px, py, pw, ph})) {
				bvy = -12;
				by = py - ph / 2 - br;
				bvx = (bx - px) / (w / 2.0) * 10;
				score++;
			}
			
			// 左右墙壁反弹
			if (bx < 0 || bx > w-br) {
				bvx *= -1;
			}
			// 板子限制
			if (px < 0) px = 0;
			if (px + pw > w) px = w - pw;
			
			// 小球掉落出下边界 -> 结束游戏
			if (by > h) {
				screen = ENDING;
			}
			
		} else if (screen == ENDING) {
			
		}
		
		// 绘制图形
		BeginDrawing();
		ClearBackground(BLACK);
		
		if (screen == START) {
			DrawText("HIT BALL GAME", 165, 150, 36, WHITE);
			DrawText("Press ENTER to Start", 165, 230, 20, LIGHTGRAY);
			DrawText("Use LEFT / RIGHT to move paddle", 165, 270, 20, GRAY);
		} else if (screen == GAMEPLAY) {
			DrawCircleLines(bx, by, br, WHITE);
			DrawRectangleLines(px, py, pw, ph, WHITE);
			DrawText(TextFormat("Score : %d", score), w - 150, 50, 20, RED);
		} else if (screen == ENDING) {
			DrawText("GAME OVER", 215, 140, 36, RED);
			DrawText(TextFormat("Final Score : %d", score), 235, 205, 24, WHITE);
			DrawText("Press ENTER to Restart", 125, 270, 20, LIGHTGRAY);
		}
		
		EndDrawing();
	}
	
	CloseWindow();
	return 0;
}
```
<img class="float-img rounded shadow" src="/image/04/hit_ball03.gif"  />

---
layout: center
---

### 结束界面

```c {|57-67|} {maxHeight:'500px'} 
#include <raylib.h>

const int START = 0, GAMEPLAY = 1, ENDING   = 2;

int main() {
	const int w = 640, h = 480;
	InitWindow(w, h, "击球小游戏");
	SetTargetFPS(30);
	
	int screen = START;
	int score = 0;
	
	// 小球
	float bx = w / 2.0, by = 50, br = 20, bvx = 1, bvy = 0, a = 0.2;
	
	// 板子
	float px = w / 2.0-50, py = h - 50, pw = 100, ph = 20, pdx = 10;
	
	
	while (!WindowShouldClose()) {
		// 更新数据
		if (screen == START) {
			if (IsKeyPressed(KEY_ENTER)) {
				screen = GAMEPLAY;
			}
		} else if (screen == GAMEPLAY) {
			
			bx += bvx;
			by += bvy;
			bvy += a;
			
			// 按下左键，向左移动；按下右键，向右移动
			if (IsKeyDown(KEY_LEFT)) px -= pdx;
			else if (IsKeyDown(KEY_RIGHT)) px += pdx;
			
			// 板子接球反弹与计分
			if (CheckCollisionCircleRec({bx, by}, br, {px, py, pw, ph})) {
				bvy = -12;
				by = py - ph / 2 - br;
				bvx = (bx - px) / (w / 2.0) * 10;
				score++;
			}
			
			// 左右墙壁反弹
			if (bx < 0 || bx > w-br) {
				bvx *= -1;
			}
			// 板子限制
			if (px < 0) px = 0;
			if (px + pw > w) px = w - pw;
			
			// 小球掉落出下边界 -> 结束游戏
			if (by > h) {
				screen = ENDING;
			}
			
		} else if (screen == ENDING) {
			if (IsKeyPressed(KEY_ENTER)) {
				score = 0;
				bx = w / 2.0;
				by = 50;
				bvx = 1;
				bvy = 0;
				px = w / 2.0;
				screen = GAMEPLAY;
			} 
		}
		
		// 绘制图形
		BeginDrawing();
		ClearBackground(BLACK);
		
		if (screen == START) {
			DrawText("HIT BALL GAME", 165, 150, 36, WHITE);
			DrawText("Press ENTER to Start", 165, 230, 20, LIGHTGRAY);
			DrawText("Use LEFT / RIGHT to move paddle", 165, 270, 20, GRAY);
		} else if (screen == GAMEPLAY) {
			DrawCircleLines(bx, by, br, WHITE);
			DrawRectangleLines(px, py, pw, ph, WHITE);
			DrawText(TextFormat("Score : %d", score), w - 150, 50, 20, RED);
		} else if (screen == ENDING) {
			DrawText("GAME OVER", 215, 140, 36, RED);
			DrawText(TextFormat("Final Score : %d", score), 235, 205, 24, WHITE);
			DrawText("Press ENTER to Restart", 125, 270, 20, LIGHTGRAY);
		}
		
		EndDrawing();
	}
	
	CloseWindow();
	return 0;
}
```

<img class="float-img rounded shadow" src="/image/04/hit_ball04.gif"  />

---
layout: center
---

### 背景音乐

```c {|13-15|25|} {maxHeight:'500px'}
#include <raylib.h>

const int START = 0, GAMEPLAY = 1, ENDING   = 2;

int main() {
	const int w = 640, h = 480;
	InitWindow(w, h, "击球小游戏");
	SetTargetFPS(30);
	
	int screen = START;
	int score = 0;
	
	InitAudioDevice();
	Music bgm = LoadMusicStream("bgm.ogg");
	PlayMusicStream(bgm);
	
	
	// 小球
	float bx = w / 2.0, by = 50, br = 20, bvx = 1, bvy = 0, a = 0.2;
	
	// 板子
	float px = w / 2.0-50, py = h - 50, pw = 100, ph = 20, pdx = 10;
	
	while (!WindowShouldClose()) {
		UpdateMusicStream(bgm);
		// 更新数据
		if (screen == START) {
			if (IsKeyPressed(KEY_ENTER)) {
				screen = GAMEPLAY;
			}
		} else if (screen == GAMEPLAY) {
			bx += bvx;
			by += bvy;
			bvy += a;
			
			if (IsKeyDown(KEY_LEFT)) px -= pdx;
			else if (IsKeyDown(KEY_RIGHT)) px += pdx;
			// 板子接球反弹与计分
			if (CheckCollisionCircleRec({bx, by}, br, {px, py, pw, ph})) {
				bvy = -12;
				by = py - ph / 2 - br;
				bvx = (bx - px) / (w / 2.0) * 10;
				score++;
			}
			
			// 左右墙壁反弹
			if (bx < 0 || bx > w-br) {
				bvx *= -1;
			}
			// 板子限制
			if (px < 0) px = 0;
			if (px + pw > w) px = w - pw;
			
			// 小球掉落出下边界 -> 结束游戏
			if (by > h) {
				screen = ENDING;
			}
		} else if (screen == ENDING) {
			if (IsKeyPressed(KEY_ENTER)) {
				score = 0;
				bx = w / 2.0;
				by = 50;
				bvx = 1;
				bvy = 0;
				px = w / 2.0;
				screen = GAMEPLAY;
			} 
		}
		
		// 绘制图形
		BeginDrawing();
		ClearBackground(BLACK);
		
		if (screen == START) {
			DrawText("HIT BALL GAME", 165, 150, 36, WHITE);
			DrawText("Press ENTER to Start", 165, 230, 20, LIGHTGRAY);
			DrawText("Use LEFT / RIGHT to move paddle", 165, 270, 20, GRAY);
		} else if (screen == GAMEPLAY) {
			DrawCircleLines(bx, by, br, WHITE);
			DrawRectangleLines(px, py, pw, ph, WHITE);
			DrawText(TextFormat("Score : %d", score), w - 150, 50, 20, RED);
		} else if (screen == ENDING) {
			DrawText("GAME OVER", 215, 140, 36, RED);
			DrawText(TextFormat("Final Score : %d", score), 235, 205, 24, WHITE);
			DrawText("Press ENTER to Restart", 125, 270, 20, LIGHTGRAY);
		}
		
		EndDrawing();
	}
	
	CloseWindow();
	return 0;
}
```

<img class="float-img rounded shadow" src="/image/04/hit_ball04.gif"  />

---
layout: center
---

### 音效

```c {|17|45|}{maxHeight:'500px'}
#include <raylib.h>

const int START = 0, GAMEPLAY = 1, ENDING   = 2;

int main() {
	const int w = 640, h = 480;
	InitWindow(w, h, "击球小游戏");
	SetTargetFPS(60);
	
	int screen = START;
	int score = 0;
	
	InitAudioDevice();
	Music bgm = LoadMusicStream("bgm.ogg");
	PlayMusicStream(bgm);
	
	Sound ping = LoadSound("ping.mp3");
	
	// 小球
	float bx = w / 2.0, by = 50, br = 20, bvx = 1, bvy = 0, a = 0.2;
	
	// 板子
	float px = w / 2.0-50, py = h - 50, pw = 100, ph = 20, pdx = 10;
	
	while (!WindowShouldClose()) {
		UpdateMusicStream(bgm);
		// 更新数据
		if (screen == START) {
			if (IsKeyPressed(KEY_ENTER)) {
				screen = GAMEPLAY;
			}
		} else if (screen == GAMEPLAY) {
			bx += bvx;
			by += bvy;
			bvy += a;
			
			if (IsKeyDown(KEY_LEFT)) px -= pdx;
			else if (IsKeyDown(KEY_RIGHT)) px += pdx;
			// 板子接球反弹与计分
			if (CheckCollisionCircleRec({bx, by}, br, {px, py, pw, ph})) {
				bvy = -12;
				by = py - ph / 2 - br;
				bvx = (bx - px) / (w / 2.0) * 10;
				score++;
				PlaySound(ping);
			}
			
			// 左右墙壁反弹
			if (bx < 0 || bx > w-br) {
				bvx *= -1;
			}
			// 板子限制
			if (px < 0) px = 0;
			if (px + pw > w) px = w - pw;
			
			// 小球掉落出下边界 -> 结束游戏
			if (by > h) {
				screen = ENDING;
			}
		} else if (screen == ENDING) {
			if (IsKeyPressed(KEY_ENTER)) {
				score = 0;
				bx = w / 2.0;
				by = 50;
				bvx = 1;
				bvy = 0;
				px = w / 2.0;
				screen = GAMEPLAY;
			} 
		}
		
		// 绘制图形
		BeginDrawing();
		ClearBackground(BLACK);
		
		if (screen == START) {
			DrawText("HIT BALL GAME", 165, 150, 36, WHITE);
			DrawText("Press ENTER to Start", 165, 230, 20, LIGHTGRAY);
			DrawText("Use LEFT / RIGHT to move paddle", 165, 270, 20, GRAY);
		} else if (screen == GAMEPLAY) {
			DrawCircleLines(bx, by, br, WHITE);
			DrawRectangleLines(px, py, pw, ph, WHITE);
			DrawText(TextFormat("Score : %d", score), w - 150, 50, 20, RED);
		} else if (screen == ENDING) {
			DrawText("GAME OVER", 215, 140, 36, RED);
			DrawText(TextFormat("Final Score : %d", score), 235, 205, 24, WHITE);
			DrawText("Press ENTER to Restart", 125, 270, 20, LIGHTGRAY);
		}
		
		EndDrawing();
	}
	
	CloseWindow();
	return 0;
}
```
<img class="float-img rounded shadow" src="/image/04/hit_ball04.gif"  />


---

## 第3节 跳跃的小球

---
layout: two-cols
---

### 跳跃的小恐龙

<br>

::left::

<v-click> <img src="/image/04/t-rex-runner-bot.gif"  class="w-4/8 mx-auto rounded shadow"/> </v-click>

<br>

<v-click>
<a href="https://vianroyal.github.io/t-rex-runner/">
  <img src="/image/04/kumamon-runner.gif"  class="w-4/8 mx-auto rounded shadow">
</a>
</v-click>

<br>

<v-click> <img src="/image/04/t-rex-runner-19janil.gif"  class="w-4/8 mx-auto rounded shadow"/> </v-click>

<br>

<v-click> <img src="/image/04/novas-coisas.gif"  class="w-4/8 mx-auto rounded shadow"/> </v-click>

<v-clicks>

[jump01.mp3] <https://taira-komori.net/game01cn.html>

[bomb.mp3] <https://taira-komori.net/arms01cn.html>

</v-clicks>

::right::

<br>

<v-click>

<video src="/video/game.mp4"  controls class="w-6/8 mx-auto rounded shadow"/>

</v-click>

---

### 代码

<br>

```c [跳跃的小球.cpp]{maxHeight:'400px'}
#include <raylib.h>
using namespace std;

int main() {
	const int w = 800, h = 600;
	InitAudioDevice();
	InitWindow(w, h, "跳跃的小球");
	Music bgm = LoadMusicStream("bgm1.ogg");
	//SetMusicVolume(bgm, 0.35f); // 调低背景音，避免盖过跳跃和爆炸音效
	PlayMusicStream(bgm);
	
	SetTargetFPS(60); // 60帧手感会顺滑很多
	
	Sound jump = LoadSound("jump01.mp3");
	Sound bomb = LoadSound("bomb.mp3");
	
	// 小球参数
	int br = 20;
	float bx = 100, by = h - br;
	float bv = 0;
	const float gravity = 0.6f;     // 恒定重力加速度
	const float jumpForce = -13.5f; // 起跳初速度
	bool canJump = true;
	
	// 方块参数
	float rw = 40, rh = GetRandomValue(50, 150);
	float rx = w + rw, ry = h - rh;
	float rv = 7.0f;
	
	// 游戏状态与计分
	int score = 0;
	bool isGameOver = false;
	
	while (!WindowShouldClose()) {
		UpdateMusicStream(bgm);
		
		if (!isGameOver) {
			// 1. 起跳输入
			if (IsKeyPressed(KEY_SPACE) && canJump) {
				bv = jumpForce;
				canJump = false;
				PlaySound(jump);
			}
			
			// 2. 小球重力与落地检测
			bv += gravity;
			by += bv;
			if (by >= h - br) {
				by = h - br;
				bv = 0;
				canJump = true;
			}
			
			// 3. 障碍物移动与越界计分
			rx -= rv;
			if (rx <= -rw) {
				score++;
				rh = GetRandomValue(50, 150);
				rx = w + rw;
				ry = h - rh;
				// rv += 0.3f; 
			}
			
			// 4. 碰撞检测（仅触发一次）
			if (CheckCollisionCircleRec({bx, by}, br, {rx, ry, rw, rh})) {
				isGameOver = true;
				PlaySound(bomb);
			}
		} else {
			// 游戏结束状态下，按 R 键重置游戏
			if (IsKeyPressed(KEY_R)) {
				by = h - br;
				bv = 0;
				canJump = true;
				rh = GetRandomValue(50, 150);
				rx = w + rw;
				ry = h - rh;
				score = 0;
				isGameOver = false;
			}
		}
		
		// 5. 绘制画面
		BeginDrawing();
		ClearBackground(BLACK);
		
		DrawCircleLines(bx, by, br, WHITE);
		DrawRectangleLines(rx, ry, rw, rh, WHITE);
		DrawText(TextFormat("SCORE %d", score), w - 150, 30, 20, RED);
		
		if (isGameOver) {
			DrawText("GAME OVER", w / 2 - 110, h / 2 - 30, 40, RED);
			DrawText("Press R to Restart", w / 2 - 105, h / 2 + 20, 20, GRAY);
		}
		
		EndDrawing();
	}
	
	UnloadMusicStream(bgm);
	UnloadSound(jump);
	UnloadSound(bomb);
	CloseAudioDevice();
	CloseWindow();
	
	return 0;
}
```
---
layout: cover

#background: https://cover.sli.dev

background: https://picsum.photos/1920/1080

---

# C++ 进阶篇

---
layout: cover
background: https://picsum.photos/1920/1080
class: text-center
---

# 第五章 数组
---
layout: cover
class: text-center
background: https://cover.sli.dev
---

# 第1节 数组的概念以及定义
---
layout: two-cols
---


### 数组

<br>

<img src="/image/05/01.jpeg"  class="w-2/3"/>

<br>

<img src="/image/05/02.jpeg" class="w-2/3"/>

::right::


- 数组用于在单个变量中存储多个值，而不是为每个值单独声明变量。

<br>

> 用之前所学的方式，表示一个班级的成绩。我们需要对每一个人都分配一个变量，变量可能是这样的 score01, score02,score03...。
>
> 用数组，则只需要一个变量就可以，每个人分配一个编号即可。

<br>

- 数组的声明很简单，先定义变量的类型，然后是变量名称，再加上方括号, 最后再方括号里加上数组存储元素的数量。


```cpp
// 每个值都分配一个变量
int score01, score02, score03, score04;

// 数组
int score[4];
```

---









---
layout: cover
background: https://cover.sli.dev
class: text-center
---

# 2026年莱西市比赛试题

---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 3、4 年级组

---
layout: two-cols
---

### 第一题：体育测试【pe.cpp】


每学期的体育测试会在周四举行，华华同学的跑步项目是弱点，他准备从周一开始每天进行跑步训练，以下是华华同学运动手表所记录的每天跑步训练的时间，请你计算出他的训练总时长，并且转为固定的格式打印出来。

【输入格式】

一行包含三个正整数a1，a2，a3，每个数字之间使用空格作为间隔，表示华华同学每天的运动时长（总时长不超过$10^9$）。

【输出格式】

一行按照小时、分钟、秒的格式输出 。

```[输入样例1]{lines:false}
357 416 460
```
```[输出样例 1] {lines:false}
运动总时长0小时20分钟33秒
```

::right::

<v-click>

```c [pe.cpp]
#include <bits/stdc++.h>
using namespace std;
int main(){
    int a1, a2, a3;
    cin >> a1 >> a2 >> a3;

    int sum =  a1 + a2 + a3;
    int s = sum % 60;
    sum = sum / 60;

    int m = sum % 60;
    sum = sum / 60;

    int h = sum % 60;
    
    cout << "运动总时长" << h << "小时" << m << "分钟" << s << "秒";


    return 0;
}
```

</v-click>

---
layout: two-cols
zoom: 0.8
---

### 第二题：冰淇淋【ice.cpp】


小檀的冰淇淋被人吃掉了，现在有三个怀疑对象分别是：1号 、2号和3号。

现在有两位目击者，小R和小S。小R 记得 A 号不是犯人，小S记得 B 号不是犯人。

请根据两位目击者的记忆，判断是否可以唯一确定怀疑对象。如果可以确定，请输出该人的编号，无法确定输出 -1。

【输入格式】

一行两个正整数A和B（1 ≤  A，B ≤ 3），表示两位目击者的记忆。

【输出格式】

如果可以根据两位目击者的记忆唯一识别出怀疑对象，则输出该人的编号；否则，输出 -1。


```[输入样例1] {lines:false}
1 2
```


```[输出样例1] {lines:false}
3 
```

```[输入样例2] {lines:false}
3 1
```

```[输出样例2] {lines:false}
2
```

::right::


```[输入样例3] {lines:false}
2 2 
```

```[输出样例3] {lines:false}
-1
```

<v-click>

```c [ice.cpp]
#include <bits/stdc++.h>
using namespace std;

int main() {
    int a, b;
    cin >> a >> b;
    bool ok[4] = {0, 1, 1, 1};
    ok[a] = 0;
    ok[b] = 0;
    int ans = -1, cnt = 0;
    for (int i = 1; i <= 3; ++i) {
        if (ok[i]) {
            cnt++;
            ans = i;
        }
    }
    if (cnt == 1) cout << ans << endl;
    else cout << -1 << endl;
    return 0;
}

```
</v-click>

---
layout: two-cols
---

### 第三题：难题 【hard.cpp】


食堂采购员去集市上购买餐具，在买餐碗的时候遇到了难题。货架上有 2 种餐碗：大碗和小碗，而买的碗要正好花光带的钱，两种碗都要买，并且买的两种碗的数量都必须是偶数。请你编程计算，有几种购买方案。

【输入格式】

输入三个正整数，分别代表了采购员带的钱的数量，大碗的价格，小碗的价格。

数据范围：三个正整数的范围不超过$2×10^9$

【输出格式】

输出所有的购买方案，每行一个方案，先输出大碗的采购数，再输出小碗的采购数，如果没有可以购买的方案，就不输出。


```[输入样例] {lines:false}
100 20 10
```

```[输出样例] {lines:false}
2 6
4 2
```

<v-click>

```c[题解]

```

</v-click>

---
layout: two-cols
---

### 第四题：巨大数 【large.cpp】

在一片遥远的数字王国里，存在着一种称为“巨大数”的神秘数字，它的长度可以达到 100 位之巨。数学国王下达了一个任务，希望找到一位智者能够揭示这个 “巨大数” 内部各个数字之和的秘密。你作为那位传说中的智者，现在就要开始你的任务，揭开 “巨大数” 的秘密。

【输入格式】

一行输入，包含一个非常大的正整数，其位数不超过 100 位。

【输出格式】

输出一个整数，即这个数字各个位上的数字和。

```[输入样例 1] {lines:false}
3521
```

```[输出样例1] {lines:false}
11
```

::right::

```[输入样例 2] {lines:false}
111111111111111111111111111111
```

```[输出样例 2] {lines:false}
30
```

<v-click>

```c [large.cpp] {lines:false}


```

</v-click>


---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 5、6 年级组

---
layout: two-cols
zoom: 0.85
---

### 第一题：买菜 【carrot.cpp】

晓晓帮助妈妈外出买菜，路过一家专门销售胡萝卜的商店。这家商店每颗胡萝卜售价为 X 元。然而，如果一次购买超过A颗胡萝卜，第 (A+1) 颗以及之后的胡萝卜售价为每颗 Y 元。（保证 Y < X。请参阅示例输入/输出1以获得清晰说明。）

计算购买 N 颗胡萝卜所需的金额并按照要求打印输出。

【输入格式】

以下格式从标准输入中给出：N A X Y。（$1≤N≤10^5，1≤A≤10^5，1≤Y<X≤100$，输入所有值均为整数）

【输出格式】

打印购买 N 颗胡萝卜所需的金额（以整数形式）。
```[输入样例] {lines:false}
5 3 20 15 
```

```[输出样例] {lines:false}
90
```

```[输入样例] {lines:false}
10 10 100 1
```

```[输出样例] {lines:false}
1000
```

::right::

示例输出 1

你需要为第 1 到第 3 个胡萝卜的每一个支付 20 元，并为第 4 和第 5 个胡萝卜的每一个支付 15 元。
因此，你总共需要为这 5 个胡萝卜支付 20+20+20+15+15=90 元。

<v-click>

```c [carrot.cpp]
#include <bits/stdc++.h>
using namespace std;

int main() {
    
    int n, a, x, y;
    cin >> n >> a >> x >> y;
    int sum;
    if (n <= a) {
        sum = n * x;
    } else {
        sum = a * x + (n - a) * y;
    }
    cout << sum << endl;
    return 0;
}
```

</v-click>

---
layout: two-cols
---

### 第二题：卡普列加数【kplj.cpp】

印度数学家卡普列加在一次旅行中，遇到猛烈的暴风雨，他看到路边一块牌子被劈成了两半，一半上写着30，另一半写着25。这时，他忽然发现30+25=55，55²=3025，把劈成两半的数加起来，再平方，正好是原来的数字。从此他就专门搜集这类数字，按照第一个发现者的名字，这种怪数被命名为“卡普列加数”或“雷劈数”或“卡布列克怪数”，也叫“分和累乘再现数”。

请你编写代码判断一个四位正整数是否属于卡普列加数

【输入格式】

输入一行，一个正整数  N 。

【输出格式】

输出一行，Yes 或者 No。

```[输入样例1] {lines:false}
3025
```

```[输出样例1] {lines:false}
Yes
```

::right::

```[输入样例2] {lines:false}
1000
```

```[输出样例2] {lines:false}
No
```

<v-click>

```c[kplj.cpp]
#include <bits/stdc++.h>
using namespace std;

int main() {
    
    int n;
    cin >> n;
    int left = n / 100;
    int right = n % 100;
    if ((left + right) * (left + right) == n) {
        cout << "Yes" << endl;
    } else {
        cout << "No" << endl;
    }
    return 0;
}
```

</v-click>

---
layout: two-cols
zoom: 0.9
---

### 第三题：魔法石【magic.cpp】

在一个古老的魔法世界中，魔法师们使用特殊的魔法石来进行双人传送。每块魔法石有其特定的能量值。为了成功传送，两位魔法师必须站在不同的魔法石上，且这两块魔法石的能量值之和必须是 3 的倍数或 7 的倍数。例如：

魔法石能量值为 2 和 4 的两位魔法师可以成功传送；

魔法石能量值为 2 和 5 的两位魔法师也可以成功传送；

但是能量值为 3 和 14 的两位魔法师则不能成功传送。

现在，魔法学院想要知道，在给定的 n(1≤n≤100) 块魔法石中（能量值分别为 1,2,…,n），有多少种不同的魔法师传送配对方式。

【输入格式】

一行一个整数 n，代表魔法学院拥有的魔法石的数量。

【输出格式】

一行一个整数，表示在能量值为 1 到 n 的魔法石中，有效的魔法师传送配对方式的总数。

```[输入样例 1]{lines:false}
6
```

```[输出样例 1] {lines:false}
8
```

::right::

提示
有效的传送配对方式有 (1,2),(1,5),(1,6),(2,4),(2,5),(3,4),(3,6),(4,5),共 8 种。


<v-click>

```c [magic.cpp]
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    int cnt = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = i + 1; j <= n; j++) {
            int sum = i + j;
            if (sum % 3 == 0 || sum % 7 == 0) {
                cnt++;
            }
        }
    }
    cout << cnt << endl;
    return 0;
}
```

</v-click>

---
layout: two-cols
zoom: 0.8
---

### 第四题：机器人 【robot.cpp】atcoder

学校的的科创社团设计了一个移动机器人，只需要给机器人一个长度为 N 的字符串 T = t1t2…tN，由字母 S 和 R 组成。机器人将按照以下的方式进行移动，对于每个 i = 1,2,…,N，按顺序执行：

- 如果 ti = S，机器人会在当前方向上前进 1 个单位的距离。
- 如果 ti = R，机器人的位置不变， 但方向会按照顺时针旋转 90 度。因此，机器人的方向变化如下：
- 如果旋转前是面向东（即x轴的正方向），旋转后将面向南（即 y轴的负方向）
- 如果旋转前是面向南（即y轴的负方向），旋转后将面向西（即 x轴的负方向）
- 如果旋转前是面向西（即x轴的负方向），旋转后将面向北（即 y轴的正方向）
- 如果旋转前是面向北（即y轴的正方向），旋转后将面向东（即 x轴的正方向）
  
请计算机器人完成输入的所有步骤后，打印出机器人所在的坐标数值

注：在一个 x y 平面上。x 轴的正方向是向东，x 轴的负方向是向西，y 轴的正方向是向北，y 轴的负方向是向南。机器人的初始位置是点(0,0)，面向东（即 x 轴的正方向）。

【输入格式】

输入按照以下格式从标准输入中给出（$1≤N≤10^5$）

::right::

N

T

【输出格式】

打印机器人所在的坐标 (x,y)，两者之间用空格隔开。

```[输入样例] {lines:false}      
4         
SSRS
```

```[输出样例] {lines:false}
2 -1
```

<v-click>

```c [robot.cpp]{maxHeight:'380px'}
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    string s;
    cin >> n >> s;
    int dx[] = {1, 0, -1, 0};
    int dy[] = {0, -1, 0, 1};
    int dir = 0;
    int x = 0, y = 0;
    for (int i = 0; i < n; i++) {
        char c = s[i];
        if (c == 'S') {
            x += dx[dir];
            y += dy[dir];
        } else {
            dir = (dir + 1) % 4;
        }
    }
    cout << x << " " << y << endl;
    return 0;
}
```

</v-click>


---
layout: cover
background: https://cover.sli.dev
class: text-center
---

## 7 年级组以上组


---
layout: two-cols-header
---

::left::

### 第一题：文档编辑【edit.cpp】

在使用计算机编辑文档时，Ctrl和F键的组合可以快捷地使用查找和替换功能，接下来请按照要求设计一个拥有查找和替换功能的代码程序。
1. 程序可以区分是进行查找任务还是替换任务
2. 查找功能可以打印出查找到的个数
3. 使用替换功能会打印出替换后的结果

【输入格式】

输入三行内容，

第1 行一个整数 X ，为1时进行查找功能，为2时进行替换功能

第2行一个字符串(长度不超过 200 个字符，无空格)，

第3 行包含以空格分隔的两个字符A 和 B ，X是1时打印出A的个数，X是2时将原文中所有的字符 A 都替换成字符 B ，注意：区分大小写字母。

::right::

【输出格式】

一行，按照要求打印出结果。

```[输入样例] {lines:false}
1
abcdef
c ?
```

```[输出样例] {lines:false}
1
```

```[输入样例] {lines:false}
2
abcdef
c ?
```

```[输出样例] {lines:false}
ab?def
```


<a href="http://ybt.ssoier.cn:8088/problem_show.php?pid=2046">
  原题链接 【信息学奥赛一本通·2046】
</a>


---
layout: two-cols-header
---

### 第一题 文档编辑题解【edit.cpp】

::left::

```c [edit.cpp] {maxHeight:'450px'}
#include <bits/stdc++.h>
using namespace std;

int main() {
   
    int x;
    string s;
    char a, b;
    cin >> x >> s >> a >> b;

    if (x == 1) {
        int cnt = 0;
        for (int i = 0; i < s.size(); i++) {
            if (s[i] == a) {
                cnt++;
            }
        }
        cout << cnt << endl;
    } else {
        for (int i = 0; i < s.size(); i++) {
            if (s[i] == a) {
                s[i] = b;
            }
        }
        cout << s << endl;
    }
    return 0;
}
```

::right::

```[输入样例] {lines:false}
1
abcdef
c ?
```

```[输出样例] {lines:false}
1
```

```[输入样例] {lines:false}
2
abcdef
c ?
```

```[输出样例] {lines:false}
ab?def
```

---
layout: two-cols-header
---

### 第二题：路线【route.cpp】

::left::

在动物界中蚂蚁主要靠信息素气味导航，同时结合视觉记忆、太阳定位等方式综合寻路。‌简单说就是边走边留气味记号，再顺着气味回去，还能靠天空光线和沿途景物辅助定位，科学家受蚂蚁启发，提出蚁群算法（ACO），用于求解最优路径问题，如卡车运输路线、航班调度、军事机器人制导等。现在有一个二维平面，在这个二维平面中蚁群留下了 N 个带有信息素的标记点，第 i 个点(1 ≤ i ≤ N) 的坐标是 (xi , yi)。请求出 2 个信息点之间最近的距离是多少‌‌。

【输入格式】

输入第一行包含一个整数 N，表示点的数量。

接下来的 N 行，每行包含两个整数$x_i$和 $y_i$ ，表示第 i 个点的坐标。

【输出格式】

一行，输出最近的距离，保留10位小数。

::right::

```[输入样例] {lines:false}
4
0 1
2 0
2 3
3 1
```

```[输出样例] {lines:false}
1.4142135624
```

数据范围
2 ≤ N ≤ 2000。

$0 ≤ x_i , y_i ≤ 10^6$。


---
layout: two-cols-header
---

### 第二题：路线题解 【route.cpp】

::left::

```c [route.cpp] {maxHeight:'450px'}
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 2005;
int x[MAXN], y[MAXN];

int main() {
   
    int n;
    cin >> n;
    for (int i = 0; i < n; i++) {
        cin >> x[i] >> y[i];
    }

    double min_dist;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            long long dx = x[i] - x[j];
            long long dy = y[i] - y[j];
            double dist = dx * dx + dy * dy;
            if (dist < min_dist || i == 0) {
                min_dist = dist;
            }
        }
    }
    // 保留10位小数
    printf("%.10f\n", sqrt(min_dist));
    return 0;
}
```

::right::

```[输入样例] {lines:false}
4
0 1
2 0
2 3
3 1
```

```[输出样例] {lines:false}
1.4142135624
```

数据范围
2 ≤ N ≤ 2000。

$0 ≤ x_i , y_i ≤ 10^6$。

---
layout: two-cols-header
---

::left::

### 第三题：货物【goods.cpp】

有一个每天都有 N 件货物进入的仓库，老张是这名仓库的管理员，老张负责的工作是整理仓库中的货物，他每次找到两件货物后就将其打包在一起然后放入货箱中，最后交给运输人员进行运输，而今天老张接到了一个临时的任务，需要他找到重量为 M 的货物进行打包，请你帮助老张完成今天的任务。‌

【输入格式】

第一行是整数 N(0 < N ≤ 100,000)，表示有 N 件货物。

第二行是 N 个整数，代表货物的重量。整数的范围是在 $0 到 10^8$之间。

第三行是一个整数 M(0 ≤ M ≤ 230)，表示需要得到的和。

::right::

【输出格式】

若存在和为 M 的数对，输出两个整数，小的在前，大的在后，中间用单个空格隔开。

若有多个数对满足条件，选择数对中较小的数更小的一对。

若找不到符合要求的数对，输出一行 No。

```[输入样例]{lines:false}
4
2 5 1 4
6
```

```[输出样例]{lines:false}
1 5
```

<a href="https://bas.ssoier.cn/ide1.php?pid=3330">
  原题链接 【编启蒙题库 3330】
</a>

---
layout: two-cols-header
---

### 第三题：货物 题解【goods.cpp】

::left::

```c [goods.cpp] {maxHeight: '450px'}
#include<bits/stdc++.h>
using namespace std;
const int N = 10e5;
int a[N];
int main(){
	
	int n, m;
	cin >> n;
	for (int i = 0; i < n; i++) cin >> a[i];
	
	cin >> m;
	
	sort(a, a+n);
	
	int left = 0, right = n-1;
	while(left < right){
		if (a[left] + a[right] > m) right--;
		else if (a[left] + a[right] < m) left++;
		else {
			cout << a[left] << " " << a[right];
			return 0;
		}
	}
	
	cout << "No";
	
	return 0;
}
```

::right::

```[输入样例]{lines:false}
4
2 5 1 4
6
```

```[输出样例]{lines:false}
1 5
```

---
layout: two-cols-header
zoom: 0.70
---

::left::

### 第四题：水果【fruit.cpp】

明明水果店里摆放着一排 N 个水果。有香蕉和苹果两种水果，从左到右依次用正整数 1,2,…,N 编号。明明把连续排在一起的同一种水果称为一“堆”。

明明要把这一排水果挑到若干个果篮里，具体方法是：

每次都把每一个“堆”中最左边的水果同时挑出，组成一个果篮。重复这个操作，直到这一排的水果都用完。

注意，每次挑完一个果篮后，“堆”可能会发生变化。比如两个香蕉“堆”之间的唯一苹果被挑走后，两个香蕉“堆”就变成了一个“堆”。请帮明明计算每个果篮里包含的水果。

【输入格式】

第一行，包含一个正整数 $N（1 ≤ N ≤ 2×10^5）$，表示水果的数量。

第二行，包含 N 个空格分隔的整数，其中第 i 个数表示编号为 i 的水果的种类，1 代表香蕉，0 代表苹果。

【输出格式】

输出若干行。第 i 行表示第 i 次挑出的水果组成的果篮。

从小到大排序输出该果篮中所有水果的编号，每两个编号之间用一个空格分隔。

<div class="grid grid-cols-2 gap-3 items-start">

```[输入样例1] {lines:false}
12
1 1 0 0 1 1 1 0 1 1 0 0
```

```[输出样例1] {lines:false}
1 3 5 8 9 11
2 4 6 12
7
10
```

</div>

::right::

<div class="grid grid-cols-2 gap-3 items-start">


```[输入样例2] {lines:false}
20
1 1 1 1 0 0 0 1 1 1 0 0 1 0 1 1 0 0 0 0
```

```[输出样例2] {lines:false}
1 5 8 11 13 14 15 17
2 6 9 12 16 18
3 7 10 19
4 20
```

</div>

【样例解释】

这是第一组数据的样例说明。

所有水果一开始的情况是 [1,1,0,0,1,1,1,0,1,1,0,0]，一共有 6个块。

在第一次挑水果组成果篮的过程中，编号为 1,3,5,8,9,11的水果被挑了出来。

之后剩下的水果是 [1,0,1,1,1,0]，一共 4个块。

在第二次挑水果组成果篮的过程中，编号为 2,4,6,12的水果被挑了出来。

之后剩下的水果是 [1,1]，只有 1个块。

在第三次挑水果组成果篮的过程中，编号为 7的水果被挑了出来。

最后剩下的水果是 [1]，只有 1个块。

在第四次挑水果组成果篮的过程中，编号为 10的水果被挑了出来。


---
layout: two-cols
---

### 枚举法

```cpp
#include <bits/stdc++.h>
using namespace std;
int const N = 2e5 + 5;
int a[N];
int main(){
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];

    while (true){
        int flag = 2, cnt = 0;
        for (int i = 1; i <= n; i++){
            if (a[i] != flag && a[i] != -1){
                cout << i << " ";
                a[i] = -1;
                cnt++;
            }
        }
        if (cnt == 0) break;
        cout << endl;
    }

    return 0;
} 
```

::right::

```[输出样例1] {lines:false}
1 3 5 8 9 11
2 4 6 12
7
10
```

```[输入样例2] {lines:false}
20
1 1 1 1 0 0 0 1 1 1 0 0 1 0 1 1 0 0 0 0
```

```[输出样例2] {lines:false}
1 5 8 11 13 14 15 17
2 6 9 12 16 18
3 7 10 19
4 20
```



---

### 演示动画

<br>

<FruitBasket />

---
layout: two-cols
---

### 第四题： 水果题解 【fruit.cpp】

```c [fruit.cpp] {maxHeight:'450px'}
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5+5;

int fruit[N], leftNode[N], rightNode[N], basket[N], nextBasket[N];

int main(){
	
	int n, basketSize = 0;
	cin >> n;
	fruit[0] = -1, fruit[n+1] = -1;
	for (int i = 1; i <= n; i++){
		cin >> fruit[i];
		leftNode[i] = i-1;
		rightNode[i] = i+1;
		if (fruit[i] != fruit[i-1]) {
			basket[basketSize] = i;
			basketSize++;
		}
	}
	
	while (basketSize){
		int nextBasketSize = 0;
		for (int i = 0; i < basketSize; i++){
			cout << basket[i] << " ";
			int current = basket[i]; 
			int left = leftNode[current];
			int right = rightNode[current];
			leftNode[right] = left;
			rightNode[left] = right;
			if (fruit[current] == fruit[right] && fruit[left] != fruit[right]){
				nextBasket[nextBasketSize] = right;
				nextBasketSize++;
			}	
		}
		
		cout << endl;
		basketSize = nextBasketSize;
		for (int i = 0; i < basketSize; i++){
			basket[i] = nextBasket[i];
		}
	}
	
	return 0;
}
```

::right::

```[输出样例1] {lines:false}
1 3 5 8 9 11
2 4 6 12
7
10
```

```[输入样例2] {lines:false}
20
1 1 1 1 0 0 0 1 1 1 0 0 1 0 1 1 0 0 0 0
```

```[输出样例2] {lines:false}
1 5 8 11 13 14 15 17
2 6 9 12 16 18
3 7 10 19
4 20
```
---
layout: center
---

# 核心功能特性

<div class="grid grid-cols-3 gap-6 mt-10">
  <div
    v-for="(item, idx) in ['响应式系统', '组合式 API', '极速构建']"
    :key="idx"
    v-motion
    :initial="{ y: 50, opacity: 0 }"
    :enter="{
      y: 0,
      opacity: 1,
      transition: { delay: idx * 200, type: 'spring', stiffness: 120 }
    }"
    class="p-6 rounded-xl bg-teal-500/10 border border-teal-500/30 text-center"
  >
    <div class="text-xl font-bold text-teal-400">{{ item }}</div>
    <p class="text-sm opacity-80 mt-2">第 {{ idx + 1 }} 步依次进场</p>
  </div>
</div>

---

```js {1|2}{at:1}
1 + 1
'a' + 'b'
```

```js {1|2}{at:1}
= 2
= 'ab'
```

---

<div class="slidev-vclick-target slidev-vclick-hidden">Text</div>
