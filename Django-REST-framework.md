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
serializer.ModelSerializer  序列化  
视图： GenericViewSet   views.AuthorViewSet.as_view({'get':'list'})  
```

```
from rest_framework.viewsets import ModelViewSet

class AuthorViewSet(ModelViewSet):
    queryset = models.Author.objects.all()
    serializer_class = AuthorModelSerializer

url(r'authors/$',views.AuthorViewSet.as_view(actions={'get':'list','post':'create'}))
```