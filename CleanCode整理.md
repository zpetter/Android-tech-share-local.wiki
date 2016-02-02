用命名常亮替代魔术数
例如：double milesWalked=feetWalked/5280.0;
Math.PI ...
这里的5280.0没用常量名代替，是因为有的时候直接的数字瞅着更直观，所以也并不是所有的魔术数都要用命名常亮代替。

准确
在代码做决定时，确认自己足够准确，明确自己为什么要这么做，如果遇到异常应该如何处理
例如：可以用List的时候非要用ArrayList就过分拘束了，把所有变量设置为protected却不够自律。

封装条件
如果没有if或者while语句的上下文，布尔逻辑很难理解。应该把条件意图抽象出来。
例如：if（shouldBeDeleted(timer)）要好于if(timer.hasExpired..)

避免否定条件
否定式要比肯定式难明白一些，所以，尽可能用肯定是
例如：if(buffer.shouldCompact())要好于if(!buffer.shouldCompact())

函数只该做一件事
转为多个更小的函数每个只做一件事

掩蔽时序耦合
有必要使用时序耦合，但不要掩盖他。排列函数参数，好让他们被调用的次序显而易见。
例如：
public class MoogDiver{
Gradient gradient;
List<Spline> splines;
public void dive(String reason){
saturateGradient();
reticulataSplines();
diveForMoog(reason);
}
}
这三个函数的执行次序很重要，但是代码并没有使用强制的时序耦合。可能会在调用s之前调用了r，导致跑出了异常，更好的方式：
public class MoogDiver{
Gradient gradient;
List<Spline> splines;
public void dive(String reason){
Gradient gradient=saturateGradient();
List<Spline> splines=reticulataSplines();
diveForMoog(splines,reason);
}
}这样就没有理由不按顺序调用了

封装边界条件
例如一些+1 -1的方法封装起来，不要到处可见
if(m+1<n){
n-1...
}
改为：
int nextlevel=level+1;

函数应该只在一个抽象层级上
不要让函数在多个抽象层操作

在较高层级放置可配置数据
public static void main(String[] args) throws Exception{
Arguments arguments=...
..
}
public class Arguments{
public static final String DEFAULT_PATH="..";
public static final String DEFAULT_ROOT="..";
public static final String DEFAULT_VERSION_NUMBER="..";
}

避免传递浏览
我们不想让某个模块了解太多其协作者的信息。例如A，B合作,B 和 C合作，不想让A和C互相了解
墨泰尔律
在A和B B和C之间加个D模块，通过D模块调用

不要集成常量
不要通过继承去拿父类中定义地常量，应该静态导入

常量VS枚举
enum在java中已经可以放心使用，enum可以更具表达力和灵活性

采用描述性名称
要经常性的评估名字是否恰当，可以加长名字的长度，给方法更明确的定义

简单的代码其重要的顺序：
能通过所有测试
没有重复代码
体现系统全部设计理念
尽量少的实体，比如：类，方法，函数。

如果每个例程都让你感觉深合己意，那就是整洁的代码。代码看起来像是专门为解决某个问题而存在，就可以成为漂亮的代码。

有意义的命名
Variable一词永远不应该出现在变量名中。别用双关语，使用解决方案领域名称，使用源自所涉及问题领域的名称，添加有意义的语境

函数
函数的第一规则要短小，第二条规则是更短小。
函数应该只做一件事。做好这件事，只做这件事
每个函数一个抽象层级：函数代码都要在一个抽象层上
自顶向下读代码
使用描述性名称
函数参数：最理想的参数数量是0，其次是1，再次是2，应尽量避免3.有足够的特殊理由才使用3个以上
标识参数：尽量不要向函数中传入布尔值
函数要么修改某对象的状态，要么返回值
抽离try/catch代码块，将try/catch中代码块抽离出来，另外形成函数
如何写出好的代码，期初要想写什么就写什么，初稿也许粗陋，斟酌推敲，直至达到你心中的样子

注释
注释的恰当用法是弥补我们在用代码表达意图时遭遇的失败。注释总是一种失败，我们总无法找到不用注释就能表达自我的方法，所以总要注释，这并不值得庆祝。（作者观点。）
我们应该将注释保持在可维护，有关联，精确的高度。
有些注释是有利的，也是必须的：法律信息，提供信息的注释，对意图的解释
