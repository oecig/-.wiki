### jQuery两大特点
* 链式编程：比如.show()和.html()可以连写成.show().html()  
* 隐式迭代：在方法内部进行循环遍历，而不用我们自己再进行循环，简化我们的操作，方便我们调用  

### 使用jQuery的基本步骤
1. 引包  
2. 入口函数  
3. 功能实现代码(事件处理)  

**重要：导包的代码一定要放在js代码的最上面**

### 入口函数
**入口函数，文档加载完成之后会调用**
```
$(document).ready(function(){
})
```

**等待图片加载完成之后才执行**
```
$(window).ready(function(){
})
```

**简便写法**
```
$(function(){
})
```

### jQuery基本选择器
**id选择器(#)**  
`$("#demo").css("background","red")`

**类选择器(.)**  
`$(".liItem").css("background","red")`

**标签选择器(元素名)**  
`$("div").css("background","red")`


## jQuery的Ajax

```
<script>
    $("#b1").on("click",function () {
        $.ajax({
            url:"/ajax_add/",
            type:"GET",
            data:{"i1":$("#i1").val(),"i2":("#i2").val()},
            success:function(data){
                $("#i3").val(data);
            }
        })
    })
</script>
```





