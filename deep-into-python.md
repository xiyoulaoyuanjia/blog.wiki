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


**a very easy tcp server**

import SocketServer

class MyTCPHandler(SocketServer.BaseRequestHandler):
    """
    The RequestHandler class for our server.

    It is instantiated once per connection to the server, and must
    override the handle() method to implement communication to the
    client.
    """

    def handle(self):
        # self.request is the TCP socket connected to the client
        self.data = self.request.recv(1024).strip()
        print "{} wrote:".format(self.client_address[0])
        print self.data
        # just send back the same data, but upper-cased
        self.request.sendall(self.data.upper())

if __name__ == "__main__":
    HOST, PORT = "localhost", 9999

    # Create the server, binding to localhost on port 9999
    server = SocketServer.TCPServer((HOST, PORT), MyTCPHandler)

    # Activate the server; this will keep running until you
    # interrupt the program with Ctrl-C
    server.serve_forever()

another use


    def serve(address='127.0.0.1', port=8000):
        '''Serve the rendered book with a local webserver.
    
        :param address: The address to bind the server to (default: 127.0.0.1)
        :param port: The port to bind the server to (default: 8000)
    
        '''
        import SimpleHTTPServer, SocketServer
    
        os.chdir(join('build', 'html'))
        server = SocketServer.TCPServer((address, port),
                                        SimpleHTTPServer.SimpleHTTPRequestHandler)
    
        print "Serving book at http://%s:%d" % (address, port)
        server.serve_forever()



**字符串 "u672au77e5u7684u7cfbu5217" 转换为 "\u672a\u77e5\u7684\u7cfb\u5217" 再转换为 unicode编码**


    import json   
    s = 'u672au77e5u7684u7cfbu5217'
    u = json.loads('"' + s.replace('u', '\\u') + '"')
    print u, type(u)

>

    s = 'u672au77e5u7684u7cfbu5217'
    print ''.join([unichr(int(x, 16)) for x in s.split('u')[1:]])

>

    import re
    print ''.join([unichr(int(x, 16)) for x in re.findall('u(....)', s)])

>

    import re
    print eval(re.sub('u(....)', r"u'\u\1'", s))

>

    print a.replace('u',r'\u').decode('unicode-escape')

>

个人更喜欢最后一个。。

**关于python中的GIL 的问题 **

我们知道现代计算机编程语言一般可以充分利用计算机的cpu资源。常用包括两种方法
线程与进程

    import threading
    def dead_loop():
        while True:
            pass
    
    t = threading.Thread(target=dead_loop)
    t.start()
    
    dead_loop()
    
    t.join()

例如上面的两个线程。。最多只能占用50%多的cpu。而没有占用100% cpu。这里的原因是因为 GIL的影响
GIL 的全称是 Global Interpreter Lock 也就是 全局解释器锁。GIL 是一个全局线程锁，也就是
当python线程执行任何python代码时都必须获得这把GIL。

多线程是允许的，但是多个线程的总频不会超过解释器这个线程的单频，
也就是多个线程可以在多个核上跑，但总效率加起来是超不过一个核的效率的，
因为都要过解释器这关，而解释器只能让大家排队来，就是因为GIL的存在

之所以在python3中仍然使用这个。。可能也真是历史遗留问题。。当年python 设计时 双核cpu
使用的很少。

解决 python的这个问题常用以下几种方法

>* 使用多进程。当然这个过于 重量级

>* 使用ctype 具体看[这里](http://zhuoqiang.me/python-thread-gil-and-ctypes.html)


**sys.setdefaultencoding is evil**

 The problem is that people tend to add a sitecustomize.py in their environment, then work with str() and unicode() calls and forget about doing it right. The result is a   major misused of strings and unicodes and the code created will be buggy on other computers.  

[more detail](http://ziade.org/2008/01/08/syssetdefaultencoding-is-evil/)

**python调用c常用方法**


推荐：cffi库    [doc](https://cffi.readthedocs.org/en/release-0.6/)

其次：Cython    常见的python实现方式..当然可以调用c语言..

再次：SWIG     （有个人感情色彩，我不喜欢在脚本语言项目中引入编译环节） http://www.swig.org/Doc1.3/Python.html

另外还有一个 ctype [doc](http://docs.python.org/2/library/ctypes.html)

**python 抗反向工程**

最佳方案是用Cython编译到C。然后在编译到.pyd/.so

**新浪sae  import sqlite3 出错**

错误信息:ImportError: No module named _sqlite3

查了一下有人说原因是   "在Linux下面需要先装sqlite再装Python否则会出现“No module named _sqlite3”的错误:"

不过话说..新浪是不允许写文件的.那这样 sqlite3 其实也没有什么用了....


    f = []
    
    for i in range(10):
      def callback():
        print i
      f.append(callback)
    
    f[5]()
    
    f = []
    
    for i in range(10):
      def callback(i=i):
        print i
      f.append(callback)
    
    f[5]()
        
    def counter(start_at=0):
        count=[start_at]
        def incr():
                count[0]+=1
                return count[0]
        return incr
    
    a=counter(5)
    b=counter(10)
    print a()
    print b()
    print a()
    print b()
    
    6
    11
    7
    12

**x if c else y** 

The expression x if C else y first evaluates the condition, C (not x); if C is true, x is evaluated and its value is returned; otherwise, y is evaluated and its value is returned.


**twisted 特点 1. 全面的协议. 2. 面向事件的网络编程**

**持久话 sys.path**    
export PYTHONPATH=/opt/stack/ceilometer
另外一种方法就是在 dist-packages 目录下面增加 .pth 文件 。
devstack 就是这么做的。  /usr/local/lib/python2.7/dist-packages/easy-install.pth  写了 devstack 模块 加载顺序的。


可以使用pyflakes 对python代码做语法检查..比较方便的是集成到vim 中去.这样以后每次保存的时候可以执行
pyflakes 做检查!


























