1.hashcode 与 equals（）区别
equals(Object obj)方法用来判断两个对象是否“相同”，如果“相同”则返回true，否则返回false。 
hashcode()方法返回一个int数，在Object类中的默认实现是“将该对象的内部地址转换成一个整数返回”。

2. 冒泡排序算法实现
    for(int i=0;i<values.length;i++){//趟数

      for(int j=0;j<values.length-i-1;j++){//比较次数

        if(values[j]>values[j+1]){

          temp=values[j];

          values[j]=values[j+1];

          values[j+1]=temp;

        }

      }
快速排序
17         int i = start;
18         int j = end;
19         int value = arrays[i];
20         boolean flag = true;
21         while (i != j) {
22             if (flag) {
23                 if (value > arrays[j]) {
24                     swap(arrays, i, j);
25                     flag=false;
26 
27                 } else {
28                     j--;
29                 }
30             }else{
31                 if(value<arrays[i]){
32                     swap(arrays, i, j);
33                     flag=true;
34                 }else{
35                     i++;
36                 }
37             }
38         }

Invalidate 与 postInvaliate区别
invalidate需要在UI线程调用，postInvaliate可以在线程中使用

Integer与Int的区别
int是基本数据类型，Integer是对int进行了封装的一个类

小结TCP与UDP的区别：
1.基于连接与无连接；
2.对系统资源的要求（TCP较多，UDP少）；
3.UDP程序结构较简单；
4.流模式与数据报模式 ；
5.TCP保证数据正确性，UDP可能丢包，TCP保证数据顺序，UDP不保证。

Android—大图or多图加载解决方案
要解决OOM的问题，从两方面进行优化：1.合理加载资源 2.合理回收资源
置BitmapFactory.Options中inSampleSize的值就可以实现等比例压缩，计算出合适的缩放比例后，接着进行图片的实际压缩操作。
LruCache，这个类非常适用于保存图片内存，它的主要算法原理是把最近使用的对象用强引用存储在 LinkedHashMap 中，并且把最近最少使用的对象在缓存值达到预设定值之前从内存中移除

