# 第6章 面向对象（下）
## 6.4 final修饰符
### 6.4.4 可执行“宏替换”的final变量
fianl可修饰类变量、实例变量和局部变量，但是该变量只要满足以下三个条件，final变量就不再是一个变量，而是一个直接量。    
1. 使用final修饰符修饰。   
2. 在定义该final变量时指定了初始值。   
3. 改初始值可以在编译时就被确定下来。  
例如final int a=5,System.out.println(a),其实变量a根本不存在，程序其实执行了System.out.println(5)。   

