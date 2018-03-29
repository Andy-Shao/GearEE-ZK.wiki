The distribution lock which base on <b>com.github.andyshao.lock</b> package for <a href="https://github.com/Andy-Shao/Gear.git">Gear projection</a>.

# Design
The <b>com.github.andyshao.lock.DistributionLock</b>, which is defined in Gear projection, is the core interface in distribution lock structure. All of implements base on com.github.andyshaox.zk.lock package. 
For more detail about the DistributionLock interface you visit <a href="https://github.com/Andy-Shao/Gear/wiki">Gear Wiki</a>.

# Example
```java
ZooKeeper zk = ZooKeepers.connect("localhost:2181" , 15000);
ZkDistributionLock lock = new ZkDistributionLockBuilder().zk(zk).build();
try {
    lock.tryLock(ExpireMode.IGNORE , -1);
} finally {
    lock.unlock();
    zk.close();
}
        
lock = new ZkDistributionLockBuilder().build();
try {
    lock.tryLock(ExpireMode.SECONDS , 5);
} finally {
    lock.unlock();
}
```