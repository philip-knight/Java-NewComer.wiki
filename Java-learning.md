# 第6章 面向对象（下）
## 6.4 final修饰符
### 6.4.4 可执行“宏替换”的final变量
fianl可修饰类变量、实例变量和局部变量，但是该变量只要满足以下三个条件，final变量就不再是一个变量，而是一个直接量。    
1. 使用final修饰符修饰。   
2. 在定义该final变量时指定了初始值。   
3. 改初始值可以在编译时就被确定下来。  
例如final int a=5,System.out.println(a),其实变量a根本不存在，程序其实执行了System.out.println(5)。  
   
final修饰符的一个重要用途就是定义“宏变量”，当用final修饰的时候且该初始值可以在编译时就确定下来，那么这个final变量本质上就是一个“宏变量”，编译器会把程序中所有用到该变量的地方直接替换成该变量的值。   
 
除了final直接赋值变量外，如果被赋的是表达式只是基本的算术表达式或字符串连接运算，没有访问普通变量，调用方法，JAVA编译器同样会将这种final变量当成“宏变量”。  
```java
public class FinalReplaceTest
    public static void main(String[],args){
        final int a=5+2;
        final double b=1.2/3;
        final String str="java"+"coding";
        final String book="javacoding:"+100.0;
        final String book2="javacoding:"+String.valueOf(100.0);
        System.out.println(book=="javacoding:100.0");
        System.out.println(book2=="javacoding:100.0");
    }
```
其中a,b,str,book这四个变量的值，他们都是“宏变量”。book和book2没有太大区别，但是book2显示的调用了string方法，所以book2不可以被当做宏变量，因此第一个输出TRUE，第二个输出了FALSE。  