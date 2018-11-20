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