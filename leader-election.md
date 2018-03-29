all of achievement base on <b>com.github.andyshao.distribution.election</b> package in Gear projection <a href="https://github.com/Andy-Shao/Gear">link</a>

# Design
The Election interface has two important methods:
* elect()
* cancel()

## elect() method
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

## cancel() method
The definition of cancel() method is that:
```java
void cancel() throws ElectionException;
```
After this method has been invoked, you are leaving the election group.

# example
```java
package com.github.andyshaox.zk.election;

import java.io.Serializable;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import com.github.andyshao.election.Election;
import com.github.andyshao.election.ElectionNode;
import com.github.andyshao.election.MasterElect;
import com.github.andyshao.lang.number.ByteLevel;
import com.github.andyshao.lang.number.SimpleByteSize;

import lombok.extern.slf4j.Slf4j;

@Slf4j
public class MasterElectionIntegrationTest {
    
    public static void main(String[] args) {
        Election election = null;
        try {
            election = new ZkMasterElectBuilder().build();
            election.elect(new MasterElect() {
                
                @Override
                public ElectionNode selfNode() {
                    ElectionNode node = new ElectionNode();
                    node.setCpuNum(4);
                    node.setHost("localhost");
                    node.setPort(8080);
                    node.setMemory(new SimpleByteSize(2 , ByteLevel.GB));
                    Map<String , ? super Serializable> pros = node.getPros();
                    pros.put("my-key" , "my-value");
                    return node ;
                }
                
                @Override
                public void onMasterChange(ElectionNode master) {
                    log.info("Master is {}", master);
                }
                
                @Override
                public void onElectMembersChange(List<ElectionNode> electionNodes) {
                    List<String> collect = electionNodes.stream().map(ElectionNode::getName).collect(Collectors.toList());
                    log.info("nodes list is {}", collect);
                }
            });
        } finally {
            if(election != null) election.cancel();
        }
    }
}
```