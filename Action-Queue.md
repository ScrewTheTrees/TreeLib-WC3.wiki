:toc: macro
:toc-title:
:toclevels: 99

# Opening
The action queue is used for executing orders in order of being added, like adding waypoints to a patrol path, to killing a specific unit, or other similar functionality.

Currently it only supports singular units, but the idea of implementing it for a unit group (max 12 units) is being considered.

Keep in mind that the queue will end and deallocate if all actions run out, so you want to add them asap.

Just like with most system in this library, you need to perform ActionQueue.getInstance() to get the actual api instance and starting the framework.

# Table of contents
toc::[]

# ActionQueue public API

##_timerDelay: number = 0.25
The timerdelay is an internal of the Entity class, but for this specific entity it was chosen to allow changing of its timer delay.
For extremely unit dense map you would want to increase the timerdelay, as you would do a lot of logic, while maybe for a lower unit map you would want to decrease it to a more frequent step.

##createUnitQueue
**(target: unit, ...actions: UnitAction[]) : UnitQueue**

Creates a queue for the target unit, you can also add initial actions directly instead of adding them later, they will be executed in the order that they are added.
Returns the UniqQueue that allows adding more actions later and other functionality.

# UnitQueue
## addAction
**(action: UnitAction): UnitQueue**

Adds another action to the end of the queue.

##currentActionIndex: number

The current action being executed, minus one due to 0 index.

##getActionCount
**(): number**

The total count of actions in the queue.

# Action & UnitAction interfaces
## isFinished: boolean
If the action is finished or not.

##init
**(target: unit): void**

This is executes when this action starts in the queue.

##update
**(target: unit, timeStep: number): void**

This is executed at a regular interval, defined in timeStep.

# UnitActionWaypoint class
While there are several actions, (check the lib for actual documentation) i want to use this as an example as i personally find it very useful for mocking up how units should move.

##constructor
**(toPoint: Point, order?: WaypointOrders, acceptableDistance?: number, maxTime?: number)**

**toPoint** refers to where the unit should move / attack move to.

**order** refers to an enum containing valid orders for this Action, defaults to "smart".

**acceptableDistance** The distance to the point to be thought as being "there" defaults to 32 which is a pathing cell.

**maxTime** The maximum time before it times out, the default is 1200 secs or 20 minutes.