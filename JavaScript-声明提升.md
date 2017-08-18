JavaScript 中 的声明提升有变量提升和函数提升两种。

对JavaScript解释器而言，所有的函数和变量声明都会被提升到最前面, 赋值在声明过程之后。

**函数声明的提升优先级大于变量声明的提升**。

### 1. 变量提升
我们通过代码来理解变量提升。
```
function fun(){
  console.log(x);
  var x = 1;
  console.log(x);
}
```
实际上被解释为：
```
function fun(){
  var x;
  console.log(x);
  x = 1;
  console.log(x);
}
```
因此上面的代码运行输出结果分别为: undefined ,1

### 2. 函数提升