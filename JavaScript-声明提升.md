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

1. 函数的声明方式主要由两种：声明式和变量式。

声明式会自动将声明放在前面并且执行赋值过程。而变量式则是先将声明提升，然后到赋值处再执行赋值。

```
function fun() {
    fun_1(); //  TypeError: fun_1 is not a function
    fun_2();   //  输出："声明式
    var fun_1 = function () { 
        console.log("变量式");
    }
    function fun_2() {
        console.log("声明式");
    }
}
fun();
```

实际上被解释为：

```
function fun() {
   var fun_1;
   var fun_2;
   fun_2 = function () {
      console.log("声明式");
   }
   fun_1();   //  TypeError: fun_1 is not a function
   fun_2();   //  输出：声明式
   fun_1 = function () { 
       console.log("变量式");
   }   
}
fun();
```

2. 函数声明的提升优先级大于变量声明的提升

比如下面这段代码：

```
foo();   
var foo; //**#**
console.log(foo);
function foo(){
    console.log(1);
}
```

实际上被解释为：

```
var foo;
foo = function(){
   console.log(1);
}
foo();
console.log(foo);
```

所以上面的代码输出为：1 和  function (){console.log(1);}

至于 “#” 标注的 var foo  ，因为函数声明提升比变量声明提升优先级高，所以变量声明提升被忽略，直接是函数声明提升。