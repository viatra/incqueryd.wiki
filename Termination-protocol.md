### Old termination protocol

(Used in the IncQuery-D benchmarks for BigMDE13 and MODELS14).

Each update messages has a stack (an immutable stack collection) which stores each Rete node they passed through. E.g. if an update starts from `InputNode1`, goes through `JoinNode1`, `JoinNode2`, `TrimmerNode1` and finishes in `ProductionNode`, the update stack will look like this:

```
| TrimmerNode1 |
| JoinNode2    |
| JoinNode1    |
| InputNode1   |
+--------------+
```

In this implementation, the initialization and the update messages are treated separately, see the `initialize` and the `update` methods here: https://github.com/FTSRG/incqueryd/blob/4665e3f578e1bf61ae443650b66cbe8756e1a5de/hu.bme.mit.incqueryd.core/hu.bme.mit.incqueryd.engine/src/main/scala/hu/bme/mit/incqueryd/engine/rete/actors/CoordinatorActor.scala

For the sake of conciseness, we only discuss the initialization here.

1. The CoordinatorActor initiatizes the Rete network by sending `INITIALIZE_INPUT` messages to every InputNode with a stack containing an actor reference (`ActorRef`) to the CoordinatorActor. The CoordinatorActor records the number of pending messages.
1. If actor `a` receives an update message `m`, its `update` methods does the calculations (e.g. join, filtering, etc.). 
1. The result set of the calculation is propagated to the subscribers of the node. This means that if the node has any subscribers, it will create a new update message with the result set, create a new stack by 1) copying the stack of `m` 2) pushing `a` on top of the stack and send it to its subscribers.
1. If the node is a production node, the temination protocol is started. According to the assumptions of our Rete model, each Rete network has only one production node which does not have any subscribers. The termination protocol is implemented with a termination message `t`.
1. Each actor pops the stack of the `t`. The result of the pop operation is the actor `p` (from the top of the stack) and a new stack `s`. The actor then sends a termination message to `p` with the stack `s`.
1. The messages eventually reach the coordinator. If the number of pending messages reaches zero, the termination protocol is finished.

Known issues:
* If the network has multiple production nodes (e.g. as a result of multiple patterns in the `rdfiq` definition), the protocol will not work.
* Recursive patterns are not considered.
* Fragmentation of update messages (e.g. send two 1M changesets instead of a 2M changeset) is not considered.

`TerminationMessage` class

```java
import scala.collection.immutable.Stack;
import akka.actor.ActorRef;

public class TerminationMessage extends ReteCommunicationMessage {

	private static final long serialVersionUID = 1L;

	public TerminationMessage(final Stack<ActorRef> route) {
		super(route);
	}

}
```

`ReteActor` class

```scala

class ReteActor extends Actor {

  // throttle termination protocol
  val throttle = false

  def update(updateMessage: UpdateMessage) = {
    // do the calculations
    // ...

    sendToSubscribers(changeSet, updateMessage.getRoute)

    reteNode match {
      case node: ProductionNode => {
        if (subscribers.isEmpty()) terminationProtocol(new TerminationMessage(updateMessage.getRoute))
      }
      case _ => {}
    }
  }

  def sendToSubscribers(changeSet: ChangeSet, senderStack: Stack[ActorRef]) = {
    if (changeSet != null) {
      updateMessageCount += 1
    }

    subscribers.entrySet.foreach(entry => {
      val subscriber = entry.getKey
      val slot = entry.getValue

      val propagatedRoute = senderStack.push(self)
      val updateMessage = new UpdateMessage(changeSet, slot, propagatedRoute)

      // @formatter:off
      println(logPrefix + self + "\n"
        + logPrefix + "  " + "Sending to " + subscriber + "\n"
        + logPrefix + "  " + changeSet.getChangeType + " changeset, " + changeSet.getTuples.size + " tuples\n"
        + logPrefix + "  " + "Propagated route: " + propagatedRoute + "\n")
      // @formatter:on

      subscriber ! updateMessage
    })

    if (changeSet != null) changesCount += changeSet.getTuples.size // In case it's not a production node
  }

  def terminationProtocol(terminationMessage: TerminationMessage): Unit = {
    val route = terminationMessage.getRoute

    val pair = route.pop2
    val terminationMessageTarget = pair._1
    val terminationMessageRoute = pair._2

    val propagatedTerminationMessage = new TerminationMessage(terminationMessageRoute)

    println(logPrefix + "(" + reteNode.getClass.getSimpleName + ") Termination protocol sending: " + terminationMessageRoute + " to "
      + terminationMessageTarget)
    if (throttle) Thread.sleep(1000)

    terminationMessageTarget ! propagatedTerminationMessage
  }

  def receive = {
    // ...
    case updateMessage: UpdateMessage => update(updateMessage)
    case terminationMessage: TerminationMessage => terminationProtocol(terminationMessage)
    case _ => {}
  }

}
```

```
class CoordinatorActor {
  def initialize(actor: ActorRef) {
    println(logPrefix + "Sending initialize message to " + actor)
    actor.tell(CoordinatorMessage.INITIALIZE_INPUT, self)

    pendingUpdateMessages += 1
    println(logPrefix + pendingUpdateMessages + " update message(s) pending.")
  }

  def receive = {
    // ...
    case terminationMessage: TerminationMessage => {
      pendingUpdateMessages -= 1
      println(logPrefix + "Termination message received, " + pendingUpdateMessages + " update message(s) pending.")

      if (pendingUpdateMessages == 0) {
        println(logPrefix + "Termination protocol finished.")
        engine ! CoordinatorMessage.DONE
      }
    }
    case _ => {}
  }
}
```