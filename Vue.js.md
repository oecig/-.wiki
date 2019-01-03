## 指令系统
操作标签的文本值
```
v-text:渲染文本值
v-html:渲染文本标签
v-for:处理丰富的数据结构
v-if,v-else-if,v-else:判断标签是否显示
v-show:判断标签是否显示
```

操作标签的属性
```
v-bind:href=""
v-bind:class=""
对于属性的操作，一定要通过动态的数据来进行增加或者删除
```

绑定事件
```
v-on:click="myClick"
属性通过vue绑定的时候，必须加上冒号
```


**v-for**
```
<div v-for="item in items">
    {{ item.text }}
</div>

为数组索引指定别名
<div v-for="(item,index) in items"></div>
```

### v-on
缩写:@
用法:绑定事件监听器
```
<button v-on:click="add(index)">press</button>
```


