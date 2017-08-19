下面介绍简单的小方法来进行判断

**1. 判断 undefined**  

```
  var temp = undefined;    
  if(typeof(temp) == "undefined") {} //返回true
```

**2. 判断 null**

```
  var temp = null;   
  if(!temp && typeof(temp) != "undefined" && temp!= 0 ){}
  //返回true (避免报undefined 的错误) 
```

**3. 判断NAN**
```
  var temp = 1;  
  if( isNaN(temp) ){} //返回false
```

* undefined判断的是变量的类型，而null 和 NAN 两个判断是变量的值。

  undefined可以用来表示以下的状况：

    1. 表示一个未声明的变量

    2. 已声明但没有赋值的变量

    3. 一个并不存在的对象属性

* null 是一种特殊的object ,表示无值。

* NaN 属性是代表非数字值的特殊值。该属性用于指示某个值不是数字。可以把 Number 对象设置为该值，来指示其不是数字值。

  使用 isNaN() 来判断一个值是否是数字。原因是 NaN 与所有值都不相等，包括它自己。