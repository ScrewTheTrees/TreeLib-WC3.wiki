:toc: macro
:toc-title:
:toclevels: 99

# Opening Words
The unit event tracker is my wrapping of several wc3 events and functionality.
It hooks into several natives and has quite a few warcraft 3 events to provide a somewhat comprehensive API.


# Table of contents
toc::[]

# Unit Event Tracker API
Uses singleton like most TreeLib services.

## registerAction
** (type: UnitEventTypes, callback: (target: unit) => void): UnitEventContainer**
Use this native to register your events to the service, it returns the container created so that you can remove it later at any time.

## removeAction
**(container: UnitEventContainer): void**
Deregisters this action from the service, causing it to no longer fire the function when events occurs.

## executeEvent
**(type: UnitEventTypes, target: unit): void**
This allows you to fire any event manually whenever you want to. Like firing a "Unit Created" event when a unit resurrects. This function is used internally by the engine to fire events so its exacly the same.


# UnitEventTypes
_These can be read in UnitEventTypes.ts but i will post the list here for easy access._

`    CREATED_ANY,        //Unit is created in ANY way, (hired, trained, summoned, trigger, construct). Sends created unit`
    `CREATED_TRIGGER,    //Unit is spawned using triggers. Sends created unit`
    `CREATED_DEAD,       //Unit is spawned as a corpse. Sends created body`

    `SOLD_UNIT,          //When a unit is sold by a merchant. Sends sold unit.`
    `SUMMONED,           //When a unit is summoned. Sends summoned unit.`
    `KILLED,             //When a unit gets killed. Sends dying unit.`
    `REMOVED,            //When a unit is removed from the game using triggers`

    `START_TRAINING,     //A unit starts training, sends training unit`
    `START_RESEARCH,     //A unit starts researching, sends researching unit`
    `START_UPGRADE,      //A unit starts upgrading, sends upgrading unit`
    `START_REVIVE,      //A hero starts reviving, send the hero being revived`
    `START_CONSTRUCTION,//A unit starts upgrading, sends constructed building`

    `CANCEL_TRAINING,   //Cancel, sends training unit`
    `CANCEL_RESEARCHING,//Cancel, sends researching unit`
    `CANCEL_UPGRADING,  //Cancel, sends upgrading unit`
    `CANCEL_REVIVE,     //Cancel, sends cancelled Hero`
    `CANCEL_CONSTRUCTION,//Cancel, sends cancelled building`

    `FINISH_TRAINING,    //Sends trained unit.`
    `FINISH_RESEARCHING, //Sends researching unit.`
    `FINISH_UPGRADING,   //Sends upgraded unit.`
    `FINISH_REVIVE,      //Sends Revived hero.`
    `FINISH_CONSTRUCTION,//Cancel, sends finished building`