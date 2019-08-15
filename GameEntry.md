# 游戏入口

<a name="OpQgJ"></a>
### 1.GameEntry
这个类在框架层面对所有的模块进行管理，在游戏运行时每帧都会遍历当前存在的模块，虽然类名叫游戏入口，但其不继承Mono，还不是真正的游戏入口

![捕获.JPG](https://cdn.nlark.com/yuque/0/2019/jpeg/361414/1559133951508-ecd61233-188e-46e2-8c9f-9b20db8af8c9.jpeg#align=left&display=inline&height=284&name=%E6%8D%95%E8%8E%B7.JPG&originHeight=284&originWidth=723&size=33272&status=done&width=723)

<a name="8AXiL"></a>
### 2.Game
这个脚本需要挂游戏的初始场景中的一个空物体上，在程序开始运行的时候，这个脚本会初始化所有的模块，之后在Update中会调用GameEntry的ModuleUpdate。Game中还保存了对所有模块的引用，程序中要使用某个模块的方法统一使用Game,xxxModule.xxxFunction。![捕获.JPG](https://cdn.nlark.com/yuque/0/2019/jpeg/361414/1559137094564-455bf844-3ee8-4565-9995-248a8c26549d.jpeg#align=left&display=inline&height=275&name=%E6%8D%95%E8%8E%B7.JPG&originHeight=275&originWidth=654&size=43335&status=done&width=654)<br />在运行游戏之前，要选择进入游戏的初始流程，脚本会遍历所有继承了ProcedureBase的类放在Inspector面板上供选择。所以在面板上选择的初始流程的Init()函数是真正的游戏入口。模块的卸载和加载也需要在流程的进入和退出中处理。<br />ProcedureBase的概念会在后面具体介绍，进入一个流程应该尽量不依赖于它之前的流程，这样的话我们在的测试的时候可以从任何一个关键点进入游戏。<br />![920bc9d1670dd73d00e444161f7263e.png](https://cdn.nlark.com/yuque/0/2019/png/361414/1559133105979-d1be913c-ddbe-4c90-9459-fc1b8bd816cc.png#align=left&display=inline&height=217&name=920bc9d1670dd73d00e444161f7263e.png&originHeight=217&originWidth=316&size=15029&status=done&width=316)
