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

* 标签选择器  
`span{}`

* id选择器  
`#box{}`

* 类选择器  
```
<div>
    <p class="weather">下雨</p>
</div>

/*选择类*/
.weather{}
```

* 后代选择器  
`.container p{}`

* 子代选择器  
`div>p{}`

* 并集选择器  
`h3,a{}`


### 盒模型

**盒模型的属性**  
width:内容的宽度  
height:内容的高度  
padding:内边距，边框到内容的距离  
border:边框，指的是盒子的宽度  
margin:外边距，盒子边框到最近盒子的距离

* padding的设置  
padding-top: 30px;  
padding-right: 30px;  
padding-bottom: 30px;  
padding-left: 30px

```
/*上 右 下 左*/
padding: 20px 30px 40px 50px;

/*上 左右 下*/
padding: 20px 30px 40px;

/*上下 左右*/
padding: 20px 30px;

/*上下左右*/
padding: 20px;
```

**border**
* border三要素:粗细，线性样式，颜色
1. border-width: 3px;
2. border-style: solid,dotted,double,dashed;
3. border-color: red,blue,green;

**margin**
margin-top: 30px;  
盒子向下移动了30px  

margin-left: 30px;
盒子向右移动了30px



