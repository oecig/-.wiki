```
import hashlib

hash = hashlib.md5()   # 构造对象
hash.update('hello'.encode('utf-8'))
print(hash.hexdigest())   # 获取密文
```