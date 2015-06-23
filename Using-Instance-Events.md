An instance event bus is an event bus that is specific to one instance of a class. An example is Block.eventBus.

Subscribing:

* Call register($EVENTHERE function() { /* Do stuff here */ }) on the event bus where $EVENTHERE is the name of the event as a string.