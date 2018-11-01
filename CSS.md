### CSS的三种引入方式
```
<div style='width:200px;'></div>
```
```
<style type="text/css">
    span{
    color:yellow;
    }
</style>
```
```
<link rel="stylesheet" href="./index.css">
```
* id选择器  
`#box{}`

* 标签选择器  
`body{}`

**后代选择器**  
`div p{}`

**子代选择器**  
`div>p{}`