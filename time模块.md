```
import time
print(time.time())

# 打印的结果'1538990601.3244064'
```
得到的是当前系统的时间戳，给机器用的

python中时间有三种表现形式

1.时间戳(timestamp):使用的是从1970年01月01日00点00分00秒到现在一共经过了多少秒，用float来表示

2.格式化时间(strftime):可以对时间进行任意的格式化

3.结构化时间(struct_time):可以把时间进行分类划分，例如:1970年01月01日00点00分00秒

一般情况都要对时间进行格式化操作
```
s = time.strftime('%Y-%m-%d %H:%M:%S')
print(s)
```

### 结构化时间
```
print(time.localtime())


将时间戳结构化再格式化
```
t = time.localtime(12345678)  # 结构化时间
s = time.strftime('%Y-%m-%d %H:%M:%S',t)  #格式化时间
print(s)
```

将时间转化成结构时间再转换成时间戳
```
s = '2020-10-01 12:18:12'
t = time.striptime(s,'%Y-%m-%d %H:%M:%S')
print(time.mktime(t))
```








