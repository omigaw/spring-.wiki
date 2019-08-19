# 1. Condition简介
    从整体上来看Object的wait和notify、notifyAll是与对象监视器配合完成线程间的等待、通知机制，而Condition与Lock配合完成等待通知机制，前者时java底层级别的，后者是语言级别的，具有更高的可控制性和扩展性。