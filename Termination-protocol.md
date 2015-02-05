### Old termination protocol

(Used in the IncQuery-D benchmarks for BigMDE13 and MODELS14).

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

1. Upon receiving an update message, the `update` methods does the calculations (e.g. join,  filtering, etc.). If the node is a production node, 
1. 

Known issues:
* If the network has multiple production nodes (e.g. as a result of multiple patterns in the `rdfiq` definition), the protocol will not work.
* Recursive patterns are not considered.
* Fragmentation of update messages (e.g. send two 1M changesets instead of a 2M changeset) is not considered.
