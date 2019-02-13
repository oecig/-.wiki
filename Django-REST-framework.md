### 安装
-pip install djangorestframework

### DRF的视图
`from rest_framework.views import APIView`

### DRF的Response
`from rest_framework.response import Response`

### DRF的序列化
`from rest_framework.serializers import ModelSerializer`

### 用法
```
many=True
实例化，序列化对象的时候，添加many=True参数，能实现序列化多个对象

正向序列化用read_only=True，反向序列化用write_only=True
```

```
class BookModelSerializer(serializers.ModelSerializer):

    class Meta:
        model = models.Book
        fields = "__all__" 
```

```
from rest_framework.viewsets import ModelViewSet

class AuthorViewSet(ModelViewSet):
    queryset = models.Author.objects.all()
    serializer_class = AuthorModelSerializer

url(r'authors/$',views.AuthorViewSet.as_view(actions={'get':'list','post':'create'}))
```

增:校验请求数据 - 执行反序列化过程 - 保存数据库 - 将保存的对象序列化并返回  
删:判断要删除的数据是否存在 - 执行数据库删除  
改:判断要修改的数据是否存在 - 效验请求的参数 - 执行反序列化过程 - 保存数据库 - 将保存的对象序列化并返回  
查:查询数据库 - 将数据序列化并返回  