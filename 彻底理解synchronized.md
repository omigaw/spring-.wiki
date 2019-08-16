# 1.Mark Word存储结构
    无锁状态     对象的hashCode    对象分代年龄     是否是偏向锁     锁标志位
    轻量级锁
    重量级锁
    GC标记
    偏向锁       线程ID     Epoch  对象分代年龄     1       01

# 2.synchronized使用方法
    * 方法
        1. 实例方法
                锁住的是"类的实例对象"。
                public synchronized void method(){
                         .......
                }
        2. 静态方法
                锁住的是"类对象"。
                public static synchronized void method(){
                         .......
                }
    * 代码块
        1. 实例对象
                类的实例对象
                synchronized(this){
                         .......               
                }
        2. class对象
                类对象
                synchronized(SynchronizedDemo.class){
                         .......
                }
        3. 任意实例对象Object
                实例对象Object
                String lock = "";
                synchronized（lock）{
                         .......               
                }
        synchronized可以用在方法上也可以使用在代码块中，其中方法是实例方法和静态方法分别锁的是该类的实例对象和该类的对象。而使用在代码块中也可以分为三种。需要注意的是:`如果锁的是类对象的话，尽管new多个实例对象，但他们仍然是属于同一个类依然会被锁住，即线程之间保证同步关系。`
## 2.1 对象锁机制
      执行同步代码块后首先要先执行monitorenter指令，退出的时候monitorexit指令。使用Synchronized进行同步，其关键就是必须对对象的监视器monitor进行获取，当线程获取monitor后才能继续往下执行，否则就只能等待。而这个获取的过程是互斥的，即同一时刻只有一个线程能够获取到monitor。
      `Synchronized先天具有重入性，每个对象拥有一个计数器，当线程获取该对象锁后，计数器就会加一，释放锁后就会将计数器减一。`
