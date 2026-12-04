---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: 第1章 C++基础
  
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
---

# 第1章 C++基础


绘老师
  

---

# C++框架

```c {1|2|3-7|all}{lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){


  return 0;
}
```
<br>
<br>
<v-clicks> 

- 万能头文件，将所有的库导入进来
- 命名空间 
- 主函数：程序的执行入口，程序都是由此来执行的
</v-clicks>


---

# cout 输出

```c {5|all}{lines:true}
#include <bits/stdc++.h>
using namespace std;
int main(){

  cout << "Hello world!";

  return 0;
}
```

<v-clicks>

- cout 输出
- endl 换行
- << : 插入操作符，将右侧数据插入到左侧流中<br>
简单记忆：<br>
cout 相当于 屏幕 <br>
<< 相当于 往屏幕送东西<br>
所以<br>
cout << "内容" 相当于 把"内容"送到屏幕显示<br>

</v-clicks>

---
layout: two-cols
---

## 3002：【例2.2】你好世界

时间限制: 1000 ms         内存限制: 65536 KB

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

**注意： 字符串串是双引号引起来** 

</div>



---
layout: two-cols

---

## 3003：练2.1 春节快乐
时间限制: 1000 ms  内存限制: 65536 KB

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
layout: image-right
image: https://ts1.tc.mm.bing.net/th/id/R-C.8f1aecd8ab6c6f57fffaacd99d832fff?rik=%2bT%2bkIEOOfy0UHA&riu=http%3a%2f%2f5b0988e595225.cdn.sohucs.com%2fimages%2f20180805%2f5c59df1caa2b478aba9a8c7ff3e72805.jpeg&ehk=ptfcfLGrfDFQ9%2byCW%2fevtdXCNboln7oDoHVW3oKdRPQ%3d&risl=&pid=ImgRaw&r=0
zoom: 0.64
---
## 3007：练3.1 唐诗春晓

时间限制: 1000 ms         内存限制: 65536 KB

【题目描述】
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

【输入样例】

无

【输出样例】

春晓

春眠不觉晓，

处处蚊子咬。

夜来嗡嗡声，

脓包知多少。




---
zoom: 1.2
---

## 3007：练3.1 唐诗春晓

```c[题解.cpp] {lines:true}
#include <iostream>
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

<div v-click>

**注意每一行使用换行符，字符串与换行符都需要插入操作符送到cout中。因此，字符串与换行符前都有插入操作符"<<"**

</div>
---

# 输出表达式的值

```c {lines:true}{monaco-run} {autorun:false}
#include <bits/stdc++.h>
using namespace std;
int main(){
 
    cout << "5 + 3 = " << 5 + 3 << endl;
    cout << "5 - 3 = " << 5 - 3 << endl;
    cout << "5 * 3 = " << 5 * 3 << endl;
    cout << "5 / 3 = " << 5.0 / 3 << endl;
    cout << "5 / 3 = " << 5 / 3 << endl;
    
    cout << "5 % 3 = " << 5 % 3 << endl;
 
    return 0;
}
```
<br>
<br>

**运行一下程序，看一下结果是否跟你想的一样**


---

# 算术运算符

|运算符|名称|说明|结果|
|-----|----|----|---|
|+|加法|求和|10 + 3 = 13|
|-|减法|求差|10 - 3 = 7|
|*|乘法|求积|10 * 3 = 30|
|/|除法|求商|10.0 / 3 = 3.33333|
|/|取整|取整数|10 / 3 = 3|
|%|取余|取余数|10 % 3 = 1|


---

# 取整与取余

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
layout: two-cols-header
---

# 取整与取余规律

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

### 规律1：余数周期性

</v-click>

<v-clicks>

- n % m 的结果永远在 0 到 m-1 之间 
- 例如 n % 10 取余结果只能是0, 1, 2, 3, 4, 5, 6, 7, 8, 9,


</v-clicks>


<br>

<v-click>

### 规律2：取整“阶梯状”周期

</v-click>

<v-clicks depth="2">

- 取整运算的本质是把连续的数字变成阶梯型 

- 例如n/3
  
  - 当n为0, 1, 2 时，结果是 0

  - 当n为3, 4, 5 时，结果是 1

  - 当n为6, 7, 8 时，结果是 2

</v-clicks>

<style>
.two-cols-header {
  column-gap: 30px; /* 根据需要调整间隙大小 */
}
</style>

---
zoom: 1.2

---

# 取整取余运算代码测试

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

## 3011：【例4.2】 天安门广场的面积

::left::

时间限制: 1000 ms         内存限制: 65536 KB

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

**注意：字符串是原样输出，表示式输出的是计算结果**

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

<style>
.two-cols-header {
  column-gap: 7px; /* 根据需要调整间隙大小 */
}
</style>

---
layout: two-cols-header

---

## 平均分

::left::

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

<style>
.two-cols-header {
  column-gap: 30px; /* 根据需要调整间隙大小 */
}
</style>


---

# 总结


```c{lines:true}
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

<br>

<v-click> 1. 框架 </v-click> <br>
<v-click> 2. 输出 </v-click> <br>
<v-click> 3. 字符串 </v-click> <br>
<v-click> 4. 算术运算符与表达式 </v-click><br>



---
layout: end

---
# 谢谢观看！



<style>
h1 {
  font-size: 100px;
  color: white;
 
}
</style>


