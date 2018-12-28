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