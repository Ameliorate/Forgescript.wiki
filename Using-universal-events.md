Universal events are events that affect the entire game or all the JS mods. All JS mods share the same event bus.

Subscribing to an event:

* Add "event" [to your dependencies](https://github.com/Ameliorate/Forgescript/wiki/Declaring-dependencies) if you havn't already.
* Use Event.register($EVENTHERE, modID, function() {/* Do stuff here! */}); to subscribe to an event where $EVENTHERE is the event you want to subscribe to as a string.
* The () after the function can have arguments. Such as function(rng, fortuneLevel).