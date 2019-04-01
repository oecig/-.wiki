### 安装
`pip3 install django==1.11.16`


## response
```
1. HttpResponse
从内部传入一个字符串参数，然后发送给浏览器

2. render
render方法可接受三个参数，第一个是request参数，二是带渲染的html模板文件，三是保存数据的字典参数

3. redirect
接受一个url参数，表示让浏览器跳转取指定的URL
```

## ORM(重点)



## ​模板语法

## 路由

## 视图
### FBV
### CBV(重要)     ---> 面向对象 类的继承和多继承

## Cookie和Session

## **中间件** 
中间件：中间件是一个用来处理Django的请求和响应的框架级别的钩子
![](https://images2018.cnblogs.com/blog/1168194/201807/1168194-20180719084357413-1778333372.png)
​四个要点：执行顺序和时间点、参数、返回值

### ​process_request
process_request的返回值可以是None或者是HttpResponse，返回值是None的话就按正常流程往下走，如果返回值是HttpResponse，Django将不执行视图函数，而将响应对象返回给浏览器

### process_view
process_view返回None或者一个HttpResponse对象，如果返回None，Django将继续处理这个请求，执行其他中间件的process_view方法，然后再执行相应的视图，如果它返回一个HttoResponse对象，Django不会调用适当的视图函数，它将执行中间件的process_response方法并将应用到该HttpResponse并返回结果

### process_exception
这个方法只有在视图函数中出现异常才执行，返回值是None或者HttpResponse对象。如果是HttpResponse对象，Django将调用模板和中间件中的process_response方法，并返回给浏览器，否则将默认处理异常。如果返回一个None，则交给下一个中间件的process_exception方法来处理异常，它的执行顺序也是按照中间件注册顺序倒叙执行
### process_tempalte_response
### process_response

## AJAX
Django中配置ajax请求的CSRFtoken

## form组件、ModelForm、FormSet和ModelFormSet

Form  **重要**
局部钩子和全局钩子  --> 看过Django的源码
ModelForm **重要** form 与Model 结合



## formset/ModelformSet
{{ formsetobj.management_form }}  --> 告诉后端提交了多少条数据
每一行加id


### 过滤器
`语法:{{value|filter_name:参数}}  # 参数最多有一个`

**内置过滤器**
1. default 提供默认值  
`{{ kong|default:'nothing' }}`
2. date 日期格式化  
`{{ now|date:'Y-m-d H:i:s' }}`
3.safe 不进行转义  
`{{ js|safe }}  # 告诉Django前面的内容是安全的，不用转义`

**自定义filter**
```
1. 在app文件夹下创建一个名为templatetags的python package

2. 在包中创建一个py文件名为my_filter

3. 在my_filter文件中写入代码
from django import template
register = template.Library()  # register的名字不能改

4. 写函数
@register.filter
def add_asd(value,arg):
    return "{}_{}".format(value,arg)

5. 给定义的函数加装饰器
@register.filter
def add_asd(value,arg):
```

**使用**  
1. 导入定义的文件
{% load my_filter %}

2. 使用过滤器
{{ name|add_asd:'very_asd' }}


### 母版和继承
**母版**
```
{% block content %}
{% endblock %}
```

**继承**  
`{% entends 'base.html' %}`

### 装饰器
装饰器：在不改变原函数的调用方式和函数的情况下，额外的增加功能

1. 简单的装饰器
```
def timer(func):
    def inner():
        print(time.time())
        func()
    return inner

@timer  # func1 = timer(func1)
def func1():
    print('func1')
```

2. 函数带返回值
```
def timer(func):
    def inner():
        print(time.time())
        ret = func()
        return ret
    return inner
```

3. 原函数携带参数
```
def download(func):
    def inner(*args, **kwargs):
        print('下载软件')
        func(*args, **kwargs)
    return inner
```

4. 完整的装饰器写法
```
def wrapper(func):
    def inner(*args, **kwargs):
        ret = func(*args, **kwargws)
        return ret
    return inner
```

5. 装饰器带参数
```
def outer(flag):
    def timer(func):
        def inner(*args, **kwargs):
            if flag:
                print(time.time())
                ret = func(*args, **kwargs)  # 原来的函数
            else:
                ret = func(*args, **kwargs)  # 原来的函数
            return ret
        return inner
    return timer

@outer(True)  # func1 = timer(func1)  inner
def func1():
    print('func1')
```

6. 多个装饰器装饰同一个函数
```
def wrapper1(func):
    def inner(*args, **kwargs):
        print('wrapper1 前')  # 2
        ret = func(*args, **kwargs)
        print('wrapper1 后')  # 4
        return ret
    return inner

def wrapper2(func):
    def inner(*args, **kwargs):
        print('wrapper2 前')  # 1
        ret = func(*args, **kwargs)
        print('wrapper2 后')  # 5
        return ret
    return inner

@wrapper2  # func1 = wrapper2(func1)  wrapper2.inner   func=wrapper1.inner
@wrapper1  # func1 = wrapper1(func1)  wrapper1.inner   func=func1
def func1():
    print('func1')  # 3
    return 'func1的返回值'

print(func1())  # 6
```

### URL的命名和反向解析
**普通URL**
1. 命名
```
url(r'^publisher_list/',views.publisher_list,name='publisher'),
```
2. 使用  
视图中使用:
```
from django.urls import reverse
reverse('publisher') ---> '/app01/publisher_list/'
```
模板中使用:
```
{% url'publisher' %} ---> '/app01/publisher/'
```

### 字段和字段的参数
AutoField  
自增的整形字段，必填参数primary_key=True，成为数据库的主键，一个model不能有两个AutoField字段

IntegerField  
一个整数类型，数值的范围是 -2147483648 ~ 2147483647

BooleanField  
布尔值类型

CharField  
字符类型，必须提供max_length参数

TextField  
文本类型

DateTimeField  
日期时间字段，格式为YYYY-MM-DD HH:MM

DecimalField  
十进制小数，参数：max_digits(小数总长度)，decimal_places(小数位长度)

### 查询的命令
all() 获取所有的数据  
`ret = models.Person.objects.all()`

filter() 获取所有满足条件的所有对象  
`ret = models.Person.objects.filter(id=1)`

get() 获取一个对象，没有或者是多个的时候报错  
`ret = models.Person.objects.get(id=1)`

exclude() 获取不满足条件的所有对象  
`ret = models.Person.objects.exclude(id=1)`

values 获取对象的字段名和值（不指定字段名，则获取所有字段的名和值，指定字段名，获取按指定字段的名和值)  
`ret = models.Person.objects.all().values('name','id')`

values_list 获取对象的值（不指定字段名，则获取所有字段的值，指定字段名，则获取指定字段的值）  
`ret = models.Person.objects.all().values_list('id','name')`

order_by 排序，默认升序  
`ret = models.Person.objects.all().order_by('age','id')`

reverse() 给已经排好序的结果倒叙排序  
```
ret = models.Person.objects.all().order_by('age','id').reverse()
ret = models.Person.objects.all().reverse()
```

distinct() 去重

count() 计数
`ret = models.Person.objects.all().count()`

first() 取第一个  last() 取最后一个  
`ret = models.Person.objects.filter(id=100).first()`

exists() 判断数据是否存在
`ret = models.Person.objects.filter(id=1).exists()`


### 单表的双下划线
```
ret = models.Person.objects.filter(id__gt=1)  # greater than    id大于1
ret = models.Person.objects.filter(id__gte=1)  # greater than equal    id大于等于1
ret = models.Person.objects.filter(id__lt=3)  # less than      id小于3
ret = models.Person.objects.filter(id__lte=3)  # less than equal       id小于等于3
ret = models.Person.objects.filter(id__gt=1, id__lt=3)      
ret = models.Person.objects.filter(id__range=[1, 3])  # 范围  左右都包含
ret = models.Person.objects.filter(id__in=[1, 3]

ret = models.Person.objects.filter(name__contains='alex')  # 包含alex
ret = models.Person.objects.filter(name__icontains='alex')  # 包含alex 忽略大小写

ret = models.Person.objects.filter(name__startswith='a')  # 以a开头
ret = models.Person.objects.filter(name__istartswith='a')  # 以a开头 忽略大小写

ret = models.Person.objects.filter(name__endswith='x')  # 以x结尾
ret = models.Person.objects.filter(name__iendswith='X')  # 以x结尾 忽略大小写
```

### form组件

form表单可以完成的事：
1. 提供input可以提交数据
2. 对提交的数据进行校验
3. 提供错误提示

**定义form组件**
```
from django import forms

class RegForm(forms.Form):
    user = forms.CharField(label='用户名')
    pwd = forms.CharField(label='密码')
```

**使用**

* 视图中
```
form_boj = RegForm()
return render(request,'reg.html',{'form_obj':form_obj})
```

* 模板中
```
{{ form_obj.as_p }}  生成所有的p标签  
{{ form_obj.errors }}  所有字段的错误  
{{ form_obj.user }}  该字段的input框  
{{ form_obj.user.label}}  该字段的label(中文提示)  
{{ form_obj.user.id_for_label }}  该字段的id  
{{ form_obj.user.errors }}  该字段的所有错误信息  
{{ form_obj.user.errors.0 }}  该字段的第一个错误信息
```

**字段和参数**
1. 常用的字段
CharField - input
ChoiceFirld  - select框
MultipleChoiceField  - 多选框

2. 字段的参数
required=True,  # 是否允许为空  
widget=None,     #HTML插件  
label=None,   #用于生成label标签或显示内容  
initial=None,  #初始值  
error_messages=None,    #错误信息  
validators=[],  # 自定义验证规则  
disabled=False,  # 是否可以编辑

3. 校验
* 内置校验
```
required=True
min_length=8
max_length=12
```

* 自定义校验
```
from django.core.exceptions import ValidationError
def check(value):
    if 'alex' in value:
        raise ValidationError('敏感词汇')
validators=[check]
```
```
from django.core.validators import RegexValidator
validators=[RegexValidator(r'^1[3-9]\d{9}$', '格式不正确')]
```

**局部钩子**
```
定义一个方法clean_字段名(self,)的方法,如果没通过校验，则抛出异常ValidationError,若果通过校验的值

def clean_user(self):
    value = self.cleaned_data.get('user')
    if 'alex' in value:
        raise ValidationError('敏感词汇')

    return value
```




