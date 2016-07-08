# Event Storming



## Cargo scheduling events
* The new cargo X is booked with origin location O and destination D and deadline T
* The cargo X is assigned to the route R by a clerk (which was chosen from a list of possible Route retrieved from an external service).
* The cargo X is assigned a new destination by the cargo owner. (the cargo will then need to be rerouted by the clerk)

## Cargo handling events

* The cargo X has been loaded at a location Y at time T
* The cargo X has been unloaded at a location Y at time T
* The cargo X has been received at a location Y at time T (this start the lifecycle of the cargo)
* The cargo X has gone through customs at a location Y at time T
* The cargo X has been claimed at a location Y at time T (the cargo recipient retrieve the cargo at destination)

