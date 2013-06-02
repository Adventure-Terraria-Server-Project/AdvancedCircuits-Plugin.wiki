These are some circuit examples provided by several users. You're free to reproduce and expand them. 
Please consider adding more examples if you've built your own advanced circuits.

### Doors
#### Simple Auto Door
_Author: CoderCow, AC Version: 1.2_

Not much to say about it, just a minimalistic circuit of an automated door. Note that the door not just closes itself when it is opened by the pressure plates but also when it gets opened directly.

![](img/Examples/CC_AutoDoor.png)&nbsp;&nbsp;![](img/Examples/CC_AutoDoorW.png)
<br /><br />
#### Two Auto Doors With One Timer
_Author: CoderCow, AC Version: 1.2_

A minimalistic circuit of two automated doors needing only one timer. Note that the doors not just close theirselfes when it is opened by the pressure plates but also when they get opened directly.

![](img/Examples/CC_TwoAutoDoors.png)&nbsp;&nbsp;![](img/Examples/CC_TwoAutoDoorsW.png)
<br /><br />
#### Solid Automated Block Activator Door
_Author: CoderCow, AC Version: 1.2_

A simple automated door made of solid blocks and a Block Activator. Don't forget that the wall behind the Block Activator (Active Stone) has to be equal to the wall behind the blocks which should be modified.

![](img/Examples/CC_BADoor.png)&nbsp;&nbsp;![](img/Examples/CC_BADoorW.png)

In some cases, you might want to avoid placing a wall behind outer blocks for design purpose, in order to change those blocks anyways, you can just add a second Block Activator to modify blocks without walls too.

![](img/Examples/CC_BADoor2.gif)&nbsp;&nbsp;![](img/Examples/CC_BADoor2W.png)
<br /><br />
#### Lockable Automated Block Activator Door
_Author: CoderCow, AC Version: 1.2_

An automated solid door, offering the additional feature to be locked from the inside using a Lever. When locked, the Pressure Plates will simply do nothing, otherwise it will open like every other door. The red and green torches above it, indicate the current locked / unlocked status.

![](img/Examples/CC_LockableBADoor.png)&nbsp;&nbsp;![](img/Examples/CC_LockableBADoorW.png)
<br /><br />
#### Two Player Automated Block Activator Door
_Author: CoderCow, AC Version: 1.2_

This automated solid door can only be opened by two players. As one of those Levers beneath the floor is toggled, the blocks between them above will become active, so that the player who just toggled the Lever can not move over to the other. The second Lever must be toggled one second right after the first, if not, then the other Lever will simply reset and blocks inbetween will disappear again.
If both Levers were eventually toggled within the same second, then the door will open for a few seconds so that both players can progress forward. Once one of them made it behind the door, they can easily re-open it from the inside again.

There's one really tricky thing about this circuit one may wonder about. If you look clearly, you will notice that there are some _useless_ spikes in the lower parts of the circuit. Their actual function is a bit tricky: They act like a kind of resistor, their purpose is to _slow down_ the signal in order to let other components of the circuit to be signaled first. Technically, it doesn't matter what Port Defining Components are used to delay a signal transmission, as long as you add more components to one wire branch than the other branch has, you automatically ensure that the signal of this branch will always be processed after the signal of the other branch.

![](img/Examples/CC_TwoPlayerBADoor.png)&nbsp;&nbsp;![](img/Examples/CC_TwoPlayerBADoorW.png)