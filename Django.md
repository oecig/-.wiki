### 过滤器
`语法:{{value|filter_name:参数}}  # 参数最多有一个`

**内置过滤器**
1. default 提供默认值  
`{{ kong|default:'nothing' }}`
2. date 日期格式化  
`{{ now|date:'Y-m-d H:i:s' }}`
3.safe 不进行转义  
`{{ js|safe }}  # 告诉Django前面的内容是安全的，不用转义`






### 母版和继承
**母版**
```
{% block content %}
{% endblock %}
```

**继承**  
`{% entends 'base.html' %}`