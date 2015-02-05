# Old termination protocol

(Used in the IncQuery-D benchmarks for BigMDE13 and MODELS14).

```scala

class ReteActor extends Actor {

  // throttle termination protocol
  val throttle = false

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
    case terminationMessage: TerminationMessage => terminationProtocol(terminationMessage)
    case _ => {}
  }

}
```
