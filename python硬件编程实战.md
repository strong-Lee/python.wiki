
基础知识

 #!/usr/bin/python

 #-*- coding: utf-8 -*-

    #! 的特殊字符组合叫做SheBang.
    第二句编码声明是因为在python2.1时，想要输入Unicode字符，只能用基于Lation-l的“unicode－escape”.
 \__name\__和\__main\__的含义

    \__name\__：如果是在Modules模块中，就表示模块的名字；如果放在Class类中，就是类的名字。
    \__main\__：如果当前python文件被当作模块调用时，此\__name\__的名字就是当前python脚本所对应的模块名，
    就不是\__main\__了，因此此时就不用执行main函数；如果当前python文件被当作普通的python脚本文件直接执行时，
    此时\__name\__就始终都是\__main\__，此时就去执行main函数。

self和\__init\__的含义
    
    



