# Sip Component
The [Sip.jsx](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/frontend/js/comps/Sip.jsx) file is a self-contained Sip phone emulator utilizing the life-cycle of the [JsSip libary](https://jssip.net/). It has the functionalities to send outgoing calls, and receive calls. If the recipient is in a call, it currently declines the incoming call. The component has three key states. 
## Available 
In the available state, the user is open to send and receive calls. The ability to make a phone call is locked to a 10 digit phone number currently, but this can be modified to allow for long distance and regional calling. 
## In Call
When the user is in a call, a timer tracks their call duration. The user can mute themselves or end the call. 
## Incoming
When the user is receiving a call, and the dialer is ringing, they enter the incoming state. In this state, the user cannot initiate an outgoing call, and is presented with a single "Answer" button. In the future, a decline button should also be added.  