

                                                                                            **执行上下文**
JavaScript 是如何运行的？
理论是顺序执行，然而实际会和我们的预期不一致

这里就会有一个很重要的概念叫做 **变量提升** （Hoisting）
什么是**声明**和**赋值**

![image](https://user-images.githubusercontent.com/10649968/112921633-b4f63900-913d-11eb-8a94-3fce1ea51848.png)

**所谓的变量提升，是指在 JavaScript 代码执行过程中，JavaScript 引擎把变量的声明部分和函数的声明部分提升到代码开头的“行为”。变量被提升后，会给变量设置默认值，这个默认值就是我们熟悉的 undefined**

![image](https://user-images.githubusercontent.com/10649968/112921848-0f8f9500-913e-11eb-8148-89ebb03c8332.png)

                                                                                         **JavaScript 执行流程**
                                                                                         
实际变量和函数声明在代码里的位置是不会改变，而且是在编译阶段被JavaScript 引擎放入内存中，编译完之后才进入执行阶段

**一 编译阶段**
 两个步骤：第一变量提升的部分代码，第二执行部分的代码

![image](https://user-images.githubusercontent.com/10649968/112922261-bffd9900-913e-11eb-97fa-098eeae1bbff.png)

这里会出现两个很重的概念 **执行上下文（Execution context） 和可执行代码**

**执行上下文是 JavaScript 执行一段代码时的运行环境**

**二 执行阶段**

JavaScrpit 引擎会从变量环境中去查找自定义的变量和函数

最主要的目标是 清楚 Js 的执行机制： 先编译 后执行

了解了执行上下文 紧接着来
# 1 调用栈**
***
是什么？
**调用栈**是用来管理函数调用的关系的一种数据结构？
理解调用栈  **函数调用和栈结构**

1. 函数调用 就是运行一个函数，在此之前会为函数建立执行上下文 编译 成为可执行的环境
2. 栈结构：
Js 引擎会将执行上下文 压入栈中，通常管理执行上下文的栈称作为执行上下文栈 即调用栈

如何工作？

`var a = 2`
`function add(b,c){ return b+c}`
`function addAll(b,c){`
`var d = 10result = add(b,c)`
`return  a+result+d`
`}`
`addAll(3,6)`

看上面代码的执行上下文

第一步 ：创建全局上下文，并将其压入栈底


