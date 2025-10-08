1. `input("prompt")`
    `"prompt"`代表输出提示词
    赋值语句`name = input("prompt")`中变量的类型为`str`

2. `if`语句语法
        
        x = input("number is:")
        x = int(x)
        if x < 5:
            print("smaller than five")
    
    在`if`和`else`语句中我们使用 ***if，elif,else***

3. 条件语句中的`try & except`模式
**我们知道某一段代码可能出现问题但并不想让程序因为出现这个问题就中断就可使用该结构，当`try`中部分出现问题后将运行备用方案`except`中的内容**
*e.g.*

        str1 = input("please input your age:")
        try:
            str = int(str1) #如果用户输入的不是数字就会出错
        except:
            str = -1
        
        if str != -1:
            print("your age is:", str)
        else:
            print("wrong input")
**注意不要在try结构中放置太多语句，仅放置存在隐患的语句最好**

4. 函数：

        def fun(par1.par2...):
            ...
            ...
            print ... #函数目的是输出一些东西
            return ... #函数目的是返回一个值，return终止了函数并决定返回值
