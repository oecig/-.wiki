## MySQL基本语句
### 操作文件夹(库)
**增**  
`create database db1 charset utf8;`

**删**  
`drop database db1;`

**改**  
`alter database db1 charset gbk;`

**查**  
```
# 查看当前创建的数据库
show create database db1;

# 查看所有的数据库
show databases;
```

### 操作文件(表)
```
# 切换文件夹
use db1;

# 查看当前所在的文件夹
select database();
```

**增**  
```
create table t1(id int,name char);
# 创建的表里面由两个字段，一个是id，另一个是name
```

**删**  
`drop table t1;`

**改**  
```
# modify修改
alter table t1 modify name char(6);

# name改成NAME
alter table t1 change name NAME char(7);
```

**查**  
```
# 查看当前t1表
show create table t1;

# 查看所有的表
show tables;

# 查看表的详细信息
desc t1;
```

### 操作文件内容(记录)
**增**  
```
# 插入数据
insert t1(id,name) values(1,"jack"),(2,"tom"),(3,"bill");
```

**删**  
```
delete from t1;
delete from t1 where id=1;
```

**改**  
```
update db1.t1 set name='zhangsan';
update db1.t1 set name='alex' where id=2;
```

**查**  
```
selete id from db1.t1;
selete id,name from db1.t1;
selete * from db1.t1;
```

## 单表查询
### 单表查询语法
```
SELECT 字段1,字段2 FROM 表名  
        WHERE 条件  
        GROUP BY field  
        HAVING 筛选  
        ORDER BY field  
        Limit 限制条数  
```
**关键字的执行优先级**  
from  
where  
group by  
having  
select  
distinct  
order by  
limit  
1. from找到表
2. where制定的约束条件去表中取出记录
3. 将取出的一条条记录进行分组group by
4. 将分组的结果用having进行过滤
5. 执行select
6. 去重
7. 将结果按条件排序order by
8. 限制结果的显示条数

* where约束
1. 比较运算符<,>,!=
2. between 80 and 100
3. in(80,90,100) 值是80或90或100
4. like 'jack_' _可以是%,%可以是多个字符,_表示一个字符
5. 逻辑运算符,在多个条件可以直接使用 and or not

* group by 分组查询
```
# 分组是发生在where之后的,即分组是基于where之后得到的记录而进行的  
# 分组指的是将所有记录按照某个相同字段进行归类,
select * from table1 group by post;
```

* 聚合函数
max() 求最大值
min() 求最小值
avg() 求平均值
sum() 求和
count() 求总个数

* having过滤  
HAVING发生在分组group by之后，所以having可以使用分组的字段,无法直接取到其他字段,可以使用聚合函数

* order by 查询排序
```
**按单列排序**  
SELECT * FROM table1 ORDER BY age;
SELECT * FROM table1 ORDER BY age ASC(升序);
SELECT * FROM table1 ORDER BY age DESC(降序);
```
```
**按多列排序**  
举例:先按照age升序排序,如果年纪相同,按照id降序
SELECT * from table1
    ORDER BY age ASC,
    id DESC;
```

* limit 限制查询的记录数
```
SELECT * FROM table1 ORDER BY salary DESC LIMIT 3;  #默认的初始位置为0

SELECT * FROM table1 ORDER BY salary DESC LIMIT 0,5;  # 从第0个开始，先查询出第一条，然后包含这一条在内往后查5条
```



