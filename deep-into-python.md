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

可以看看 python [官方的解释](http://docs.python.org/2/library/functions.html#reduce)

       def reduce(function, iterable, initializer=None):
            it = iter(iterable)
            if initializer is None:
                try:
                    initializer = next(it)
                except StopIteration:
                    raise TypeError('reduce() of empty sequence with no initial value')
            accum_value = initializer
            for x in it:
                accum_value = function(accum_value, x)
            return accum_value

code can tell you everyting

在来一个例子：

    #!python
    import os
    join=os.path.join
    def mkdirs(path):
        def _md(acc, next):
            target = join(acc, next)
            os.path.exists(target) or os.mkdir(target)
            return target
        reduce(_md, path.split(os.path.sep), '')


>* map 映射

    >>>map(lambda x:x+3, a) #这里的a同上
    >>>[3,4,5,6,7,8,9,10]

**python 自定义了一个单元测试框架 unittest**

>* 定义一个继承 unittest.TestCase 的 测试用例类
>* 定义setUp和tearDown，在每个测试用例前后做一些辅助工作
>* 定义测试用例，名字以test开头
>* 一个测试用例应该只测试一个方面，测试目的和测试内容应很明确。主要是调用assertEqual、assertRaises等断言方法判断程序执行结果和预期值是否相符。
>* 调用unittest.main()启动测试
>* 如果测试未通过，会输出相应的错误提示。如果测试全部通过则不显示任何东西，这时可以添加-v参数显示详细信息。

详细信息[这里](http://docs.python.org/2/library/unittest.html)


**How to pip install packages according to requirements.txt**

pip install -r requirements.txt

**python 中的 Baker**

__Easy, powerful access to Python functions from the command line__

[example and describtion](https://pypi.python.org/pypi/Baker/)

**how to detele setup.py package**

>* python ./setup.py install --record install.txt
>* cat install.txt | xargs rm -rf