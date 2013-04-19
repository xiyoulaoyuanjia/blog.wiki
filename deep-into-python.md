**对于list 有几个很有意思的函数 号称 列表三辆马车 分别为 map reduce filter, 它们都是对于集合处理的**


>* filter 相当于 过滤器 

    >>>a=[1,2,3,4,5,6,7]
    >>>b=filter(lambda x:x>5, a)
    >>>print b
    >>>[6,7]

>* reduce 迭代器 

    >>>a = [1,2,3,4,5]
    >>>reduce(lambda x,y:x+y,a)
    15

>* map 映射

    >>>map(lambda x:x+3, a) #这里的a同上
    >>>[3,4,5,6,7,8,9,10]