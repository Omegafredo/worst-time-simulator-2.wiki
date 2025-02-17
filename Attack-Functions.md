
### BC.CombatBox(Rect2(x, y, z, w)) ###
Resizes the combat zone to the new bounds.

* X coordinate for the top left corner
* Y coordinate for the top left corner
* X coordinate for the bottom right corner
* Y coordinate for the bottom right corner


### BC.CombatBoxInstant(Rect2(x, y, z, w)) ###
Instantly resizes the combat zone to the new bounds.

* X coordinate for the top left corner
* Y coordinate for the top left corner
* X coordinate for the bottom right corner
* Y coordinate for the bottom right corner

### BC.CombatBoxSpeed(float) ###
Sets speed of combat zone resize.
Default: 300

* Speed

### BC.CombatBoxRotate(float, float) ###
Rotates the combat box around its center.

* Rotation degrees
* Time in seconds (Default: 2)

### BC.Bone(Vector2(x, y), float, float, float, boolean) -> Bone ###
Creates a bone.

* Start position
* Height
* Move direction in degrees
* Speed
* Masked state (Default: true)

### BC.BoneStab(integer, float, float, float, float) -> Bone Stab ###
Creates a Bone Stab.

* Side (0 for downwards, counting counter-clockwise.)
* Height
* Wait Time
* Stay Time
* Bone Gap (default: 36)

### BC.GasterBlaster(integer, Vector2(x, y), Vector2(x, y), float, float, float) -> Gaster Blaster ###
Creates a Gaster Blaster.

* Size
* Start position
* End position
* Angle in degrees
* Delay time
* Shoot time

### BC.SoulMode(integer) ###
Changes soul mode.
0 for red.
1 for blue.

* Mode

### BC.SoulSlam(integer) ###
Changes soul mode to blue and slams the soul.

* Slam direction (0 for downwards, counting counter-clockwise.)

### BC.Platform(Vector2(x, y), float, float, float, boolean) -> Platform ###
Creates a platform.

* Start position
* Width
* Move direction in degrees
* Speed
* Masked state (default: false)

### ReturnToMenu() ###
Ends attack.