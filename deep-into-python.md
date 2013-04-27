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



