# 1. ThreadLocal的简介
   在多线程编程中通常解决线程安全的问题我们会利用synchronized或者lock控制线程对临界区资源的同步顺序从而解决线程安全的问题，但是这种加锁的方式会让未获取到锁的线程进行阻塞等待，很显然这种方式的时间效率并不是很好。线程安全问题的核心在于多个线程会对同一个临界区共享资源进行操作，那么，如果每个线程都使用自己的"共享资源"，各自使用各自的，又互相不影响到彼此即让多个线程间达到隔离的状态，这样就不会出现线程安全的问题。事实上，这就是一种"空间换时间"的方案，每个线程都会拥有自己的"共享资源"无疑内存会大很多，但是由于不需要同步也就减少了线程可能存在的阻塞等待的情况从而提高时间效率。
   从ThreadLocal这个类名可以顾名思义的进行理解，表示线程的"本地变量"，即每个线程都拥有该变量副本，达到人手一份的效果，各用各的这样就可以避免共享资源的竞争。
# 2. ThreadLocal 的实现原理
## 2.1 void set(T value)
   set方法设置在当前线程中threadLocal变量的值，该方法的伪代码为：
    * 获取当前线程实例对象
    * 通过当前线程实例获取到ThreadLocalMap对象
    * 如果Map不为null，则以当前threadlocal实例为key，值为value进行存入
    * map为null，则新建ThreadLocalMap并存入value
   方法的逻辑很清晰，value是存放在了ThreadLocalMap里，数据的value是真正的存放在了ThreadLocalMap这个容器中了，并且是以当前threadLocal实例为key。
## 2.2 T get()
   get方法是获取当前线程中threadLocal变量的值。
    * 获取当前线程的实例对象
    * 获取当前线程的threadLocalMap 
    * 获取map中当前threadLocal实例为key的值的entry
    * 当前entity不为null的话，就返回相应的值value
    * 若map为null或者entry为null的话通过该方法初始化，并返回该方法返回的value
## 2.3 void remove()
    remove()负责从map中删除该threadLocal实例为key的键值对。
# 3. ThreadLocalMap详解
## 3.1 Entry数据结构
    ThreadLocalMap是threadLocal一个静态内部类，和大多数容器一样内部维护了一个数组，同样的threadLocalMap内部维护了一个Entry类型的table数组。
    `private Entry[] table;`
## 3.2 set方法
    与concurrentHashMap、hashMap等容器一样，threadLocalMap也是采用散列表进行实现的。
    解决hash冲突主要有两种方法：分离链表法、开放地址法
    * 分离链表法
    hashmap concurrentHashMap
    * 开放地址法
    开放地址法不会创建链表，当关键字散列到的数组单元已经被另外一个关键字占用的时候，就会尝试在数组中寻找其他的单元，直到找到一个空的单元。探测数组空单元的方式有很多，介绍一种最简单的----线性探测法。线性探测法就是从冲突的数组单元开始，依次往后搜索空单元，如果到数组尾部，再从头开始搜索。
   ThreadLocalMap中使用开放地址法来处理散列冲突，而HashMap中使用的分离链表法。之所以采用不同的方式主要是因为：在ThreadLocalMap中的散列值分散的十分均匀，很少会出现冲突。并且ThreadLocalMap经常需要清除无用的对象，使用纯数组更加方便。
     
