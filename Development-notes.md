# Creating new capabilities
* Create the capability in .homeycompose/capabilities
* For measure_ capabilities:
  * Add a trigger flowcard in .homeycompose/flow/trigger. It will automagically be called
  * Make sure all drivers with compatible values are listed in the '$filter' property of the trigger
    * Drivers of note: pulse_counter, input_analog
