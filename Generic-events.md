# Calling Actor events from the Flow Graph
* Add `Flow Component` to the actor. 
  * Assign a unique gameplay tag on the `Identity Tags` list.
* Add the `Receive Notify` event from the Flow Component.
* Place the `Notify Actor` node in your Flow Graph.
  * `Identity Tags` should include the Identity Tag assigned in the Flow Component.
  * `Notify Tag` is an optional tag that would be sent through the `Receive Notify` event to your blueprint actor. It allows you to call different events in the actor.

# Calling Flow Graph event from the Actor
* Add `Flow Component` to the actor. 
  * Assign a unique gameplay tag on the `Identity Tags` list.
* Call `Notify Graph` from the Flow Component.
* Place the `On Notify From Actor` node in your Flow Graph.
  * `Identity Tags` should include the Identity Tag assigned in the Flow Component.
  * `Notify Tag` should match the tag selected on Notify Graph in the step above - otherwise, the `Success` output won't be triggered. 
    * Or leave `Notify Tag` empty - Flow nodes won't check what tag has been sent from the actor, Success output will always be triggered.

# Calling events between Actors
* Add `Flow Component` to the actor. 
  * Assign a unique gameplay tag on the `Identity Tags` list.
* Source Actor: call `Notify Actor` from the Flow Component.
  * Source Actor: call `Notify Actor` from the Flow Component.
  * `Notify Tag` is optional. It allows you to call different events in the target actor.
* Target Actor: add the `Receive Notify` event from the Flow Component.

# Calling Flow Graph events from Sequencer
* Add the `Flow Events` track to the Level Sequence.
  * Simply place a key on the section and give it a name.
* Include this Level Sequence on any `Play Level Sequence` node.
  * Use the `Refresh Context Pins` context menu option after every change in event names, adding or removing events from the timeline.

Known issue: you had to manually refresh context pins for now. It's not done automatically, so you would see when connections to nodes break after refreshing pins.