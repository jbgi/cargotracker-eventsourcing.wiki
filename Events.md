# Event Storming

## Cargo scheduling events
* The new cargo X is booked with origin location O and destination D and deadline T
* The cargo X is assigned to the route R.

## Cargo handling events

* The cargo X has been loaded at a location Y at time T
* The cargo X has been unloaded at a location Y at time T
* The cargo X has been received at a location Y at time T (this start the lifecycle of the cargo)
* The cargo X has been claimed at a location Y at time T (the cargo recipient retrieve the cargo at destination)

(ddd sample use another event type "Customs" but it is never used in the logic of the application, not clear how to use that "event").

