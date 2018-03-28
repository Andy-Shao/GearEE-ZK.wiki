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

> > onElectMembersChange() <br/>
> The definition is that:
> ```java
> void onElectMembersChange(List<ElectionNode> electionNodes);
> ```

> > selfNode() <br/>
> The definition is that:
> ```java
> ElectionNode selfNode();
> ```

### cancel() method
The definition of cancel() method is that:
```java
void cancel() throws ElectionException;
```

## example
