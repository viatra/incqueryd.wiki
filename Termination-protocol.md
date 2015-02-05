### Old termination protocol

(Used in the IncQuery-D benchmarks for BigMDE13 and MODELS14).

TerminationMessage class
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

ReteActor class
```scala

class ReteActor extends Actor {

  // throttle termination protocol
  val throttle = false

  def update(updateMessage: UpdateMessage) = {
    // ...

    reteNode match {
      case node: ProductionNode => {
        if (subscribers.isEmpty()) terminationProtocol(new TerminationMessage(updateMessage.getRoute))
      }
      case _ => {}
    }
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

1. 