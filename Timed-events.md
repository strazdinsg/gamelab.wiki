Sometimes you want to do something in specific time intervals, for example, every second. Or you just want to do something once, but after a specified delay.

There are several ways how to do it in LibGDX.

One option is to have your own EventTimer class, which sets the timeout and you can later check whether it is time to fire an event. Another option is to look how much time has passed since the last game frame, and accumulate that time until it is time to raise the next event.

See example on both these approaches in [Example #7](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/07%20Timed%20events), see classes [TimedEventExample](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/07%20Timed%20events/core/src/no/ntnu/TimedEventExample.java) and [EventTimer](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/07%20Timed%20events/core/src/no/ntnu/EventTimer.java).