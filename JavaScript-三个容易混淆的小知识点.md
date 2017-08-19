这里介绍一下三个比较容易混淆的知识点 ：

1. “==” 和 “===” 的区别

2. “typeof”  和 “instanceof” 的区别

3. 如何判断 “ undefined”, “null” ，“NAN”

### 一. “==” 和 “===” 的区别


**<small>1、对于 string,number 等基础类型，== 和 === 是有区别的</small>****

  1）不同类型间比较，==之比较“转化成同一类型后的“值”，看“值”是否相等，如果”值“相等，则比较结果为true，否者为false；
     === 如果类型不同，其结果就是不等。

  2）同类型比较，直接进行“值”比较，两者结果一样。

例如：
```
    var number = 1;
    var str = '1';
    var temp = 1;
    number == temp //true　相同类型　相同值
    number === temp //true　相同类型　相同值
    number == str //true　　相同值
    number === str //false　不同类型
```

**2、对于Array,Object等高级类型，==和===是没有区别的**

进行“指针地址”比较，相等即为true，否者为false。

**3、基础类型与高级类型，==和===是有区别的**

1）对于 ==，将高级转化为基础类型，进行“值”比较，如果“值”相等则为true，否者为false。

2）因为类型不同，=== 结果为false。