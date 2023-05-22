The main mechanics of the Hammer are defined by the three following states:

Idle State
Throw State
Return State

The Idle State defines the behavior of the hammer while it is being held by the player.

The Throw State defines the velocity of the hammer once it has been released from being held by the player.

The Return State defines the velocity of the hammer once the user has called for it to return.

These basic mechanics are taken from Youtuber PU Quest's video "Make Thor Hammer In VR Unity part 1" link [here](https://www.youtube.com/watch?v=0cZbVBPcb2g)

Using this system as a foundational base, I, along with collaborator Henry Foley, have taken further steps to expand upon and improve these mechanics into more a simulation game based on Thor and Mjolnir from Norse Mythology and current media representations of the hammer.

The first additional feature was to add greater mobility to the player. Building off the Idle state, the player now has the option to fly while the Hammer is in Idle. The flight controls are operated by using the joystick on the left motion controller. Pushing forward on the joystick, moves the player in the direction that the head of the hammer is currently pointing towards. When the player releases the joystick, they remain in the space they currently occupy as they are unaffected by gravity. 

The next feature, also focused around expanding the player's mobility, is the option for the player to move to the position of the hammer. This acts very much like the opposite function of the Return state defined above. Rather than the hammer moving to the player, the player can move to the hammer. This action is controlled by using the Left motion controller trigger while the hammer is in its Throw or Return state. As opposed to the gradual return of the hammer to the player, as defined by the Return state, when this feature is used by the player, they are instantly teleported to the current position of the hammer. Also, the hammer has is velocity set to zero and it is set into the Idle state.

The rest of the additional features can be found on the following Pages: [Lightning](https://github.com/NateBoi4/EDG200_FA2022_XR_Portfolio_Project/wiki/Lightning) and [Destruction Animation](https://github.com/NateBoi4/EDG200_FA2022_XR_Portfolio_Project/wiki/Destruction-Animation)