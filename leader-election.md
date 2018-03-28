# leader election
all of achievement base on com.github.andyshao.election package in Gear projection <a href="https://github.com/Andy-Shao/Gear">link</a>

## Design
The Election interface has two important methods:
* elect()
* cancel()

### elect() method
The definition of elect() method is that:
```java
void elect(MasterElect elect) throws ElectionException;
```
This method which is use to join in leader election structure. The only thing you need is give this method a MasterElect interface implement.
The MasterElect has three methods:
> > onMasterChange() <br/>
> The definition is that:
> ```java
> void onMasterChange(ElectionNode master);
> ```
> For every election node, this method will be invoked after the new master has been elected.
> The input ElectionNode is master node.

> > onElectMembersChange() <br/>
> The definition is that:
> ```java
> void onElectMembersChange(List<ElectionNode> electionNodes);
> ```
> For every election node, this method will be invoked after the election nodes list has changed. 

> > selfNode() <br/>
> The definition is that:
> ```java
> ElectionNode selfNode();
> ```
> Before the election node want to join in election group, it has to be create selfNode before.
> The selfNode has the necessary information about this node which could use to leader election.

### cancel() method
The definition of cancel() method is that:
```java
void cancel() throws ElectionException;
```

## example
