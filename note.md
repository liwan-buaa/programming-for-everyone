1. `input("prompt")`
    `"prompt"`代表输出提示词
    赋值语句`name = input("prompt")`中变量的类型为`str`

2. `if`语句语法
        
        x = input("number is:")
        x = int(x)
        if x < 5:
            print("smaller than five")
    
    在`if`和`else`语句中我们使用 ***if，elif,else***
    `if`和`if not`可以灵活使用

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

* python中函数直接对参数进行操作，如果不希望函数的运行对传入参数造成改变，可使用**切片**
*e.g.*
传入参数为列表

        function_name(list_name[:])

其中[:]表示列表的副本，函数调用时是对列表副本进行操作，不会影响原列表的内容

* **选择性的输入参数**：在调用函数时可能会选择性地输入参数，比如输入名字可能有人没有middle_name,解决方法如下：

        def print_name(first_name,last_name,middle_name=''):
            if(middle_name):
                ......      #如果middle_name没有输入则为空字符串，if判定失败
            else:
                ......

* **传递任意数量的参数**: 我们可能并不清楚一共需要输入多少个参数，解决方法如下：

    * 函数从调⽤语句中收集任意数量的实参：

            def making_pizza(*toppings):
                ......
            making_pizza(tomato,potato,cheese)
    将输入的所有参数封装为一个**元组**

    * 结合使⽤位置实参和任意数量的实参：

             def making_pizza(pizza_size,*toppings):
                ......
            making_pizza(16,tomato,potato,cheese)
    
    * 使⽤任意数量的关键字实参: 需要接受任意数量的实参，但预先不知道传递给函数的会是什么样的信息。在这种情况下，可将函数编写成能够接受任意数量的键值对

            def making_pizza(pizza_size,**pizza_info):
                ......
            making_pizza(16,flavour='sweet',origin='china')
    其中flavour='sweet',origin='china'被传入了pizza_info这个字典中

5. 循环和迭代：
* 空类型**None**可用于初始化

        smallest_num=None
        for i in [2,3,4,5,6,1]:
            if i is None:
                smallest_num=i
            else:
                ......
  **注意我们一般只有在True,False,None的判断中使用is和is not**        

* 
        while n>0:
            ......
        
        for i in [1,2,3,4,5]:
            ......

* 使用**break**跳出循环

        while True:
            if ... :
                break
        print(...)
  使用**continue**跳出当前迭代