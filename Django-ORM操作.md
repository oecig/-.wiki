### 查询
```
models.Publisher.objects.all()   # 查询所有的数据 >> QuerySet对象列表
models.Publisher.objects.get()   # 获取满足条件的一个对象 >> 单独的对象
models.Publisher.objects.filter()   # 获取满足条件的所有对象 >> 对象列表
models.Publisher.objects.all().order_by('id')   # 排序 >> 对象列表
pub_obj.pk   # 主键
pub_obj.name
1. 外键
   1. book_obj.publisher    ——》 关联的对象
   2. book_obj.publisher_id  ——》从book表中获取关联对象的ID
   3. book_obj.publisher.name    ——》 关联的对象的属性
2. 多对多
   1. author_obj.books   ——》 管理对象
   2. author_obj.books.all()   ——》 关联的所有的对象  对象列表
   3. book_obj.author_set   ——》管理对象
```

### 增加
```
models.Publisher.objects.create(name='xxx') >> 对象
**外键**
models.Book.objects.create(title='xxx',publisher=pub_obj)
models.Book.objects.create(title='xxx',publisher_id=pub_obj.id)
**多对多**
1. models.Author.objects.create(name='xxxx')  ——》 author_obj
2. author_obj.books.set([多个要关联对象的id，])
3. author_obj.books.set([多个要关联对象，])
```

### 删除
```
models.Author.objects.get(id=1).delete()
models.Author.objects.filter(id=1).delete()
```

### 修改
```
pub_obj.name = 'new_xxx'
pub_obj.save()
**外键**
book_obj.title = 'xxx'
book_obj.publisher = pub_obj 或者 book_obj.publisher_id = pub_obj.id
book_obj.save()
**多对多**
1. author_obj.name = 'new_name'   
2. author_obj.save()
3. author_obj.books.set([多个要关联对象，])   author_obj.books.set([多个要关联对象的id，])

