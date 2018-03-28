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
> > <b>onMasterChange()</b> <br/>
> The definition is that:
> ```java
> void onMasterChange(ElectionNode master);
> ```
> For every election node, this method will be invoked after the new master has been elected.
> The reason why the master is changed:
> * You are the only one who join in this election group
> * The old master has loss connection and left the election group

> > <b>onElectMembersChange()</b> <br/>
> The definition is that:
> ```java
> void onElectMembersChange(List<ElectionNode> electionNodes);
> ```
> For every election node, this method will be invoked after the election node list has changed. 
> The reason why the node list is changed:
> * There are new nodes join in election group
> * There are old nodes has left election group

> > <b>selfNode()</b> <br/>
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
After this method has been invoked, you are leaving the election group.

## example
