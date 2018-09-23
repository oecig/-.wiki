### Lock
```
import threading
import time

v = []
lock = threading.Lock()  #创建锁

def func(arg):
    lock.acquire()   #获得加锁
    v.append(arg)
    time.sleep(0.01)
    m = v[-1]
    print(arg,m)
    lock.release()   #开锁

for i in range(10):
    t = threading.Thread(target=func,args=(i,))
    t.start()
```

### RLock递归锁
```
import threading
import time

v = []
lock = threading,RLock()

def func(arg):
    lock.acquire()
    lock.acquire()

    v.append(arg)
    time.sleep(0.01)
    m = v[-1]
    print(arg,m)

    lock.release()
    lock.release()

for i in range(10):
    t =threading.Thread(target=func,args=(i,))
    t.start()
```