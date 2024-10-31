### `angle_of_vector(x,y)`

Converts the line from a position to (0,0) into an angle.


***

### `create_box(space, x, y, width, height, mass, elasticity, rotation, circle)`

Creates an Physics Object (also called Pymunk Shape) with the specified parameters (all Physics Objects are Invisible):

space: must always be variables.space

x, y: x and y position

width, height: width and height

elasticity: the bounciness of the object

circle: a boolean which specifies whether the object is a circle or not. If so, specify the radius of the circle using width.


***

### `create_block(image, x, y, width, height, mass, elasticity, rotation, override_id)`

Creates an image [0] Physics Object [1] and a Pygame Rect [2] at the same position (a "block"), with the following parameters:

image: the name of the image file. Ensure that this image is in the images dictionary in variables.

override_id: each block has a unique ID, that is used for saving. This block overrides that ID. (ie. to override the first block placed, create a block with ID 0).

This function also saves the block to variables.blocks dictionary, which is used for blitting.


***

### `get_save_data()`

Returns an array with all data needed for saving to a file. This data is easily serialised.

This data includes all blocks, and their corresponding images, position, width, height, mass, elasticity, rotation and ID.

To be used with physics.load_data(data).

***


### `load_data(data)`
Removes everything in the simulation, replacing it with the data in the data parameter.

To be used with physics.get_save_data().

***


### `update_rot(data)`
Blits the corresponding image onto every block, using the data dictionary parameter, which should be variables.blocks.

The image is rotated if the block is rotated.

***


### `move_selected(mode, obj)`
obj must be a Physics Body (NOT Physics Object).

The currently controlled Physics Body is variables.blocks[str(variables.selected_index)][1].body.

There are 4 modes:

up: moves the obj up, with an impulse at force 2

down: moves the obj down, with an impulse at force 2

left: rotates the obj left, with a torque of 1500

right: rotates the obj right, with a torque of 1500

***


### `apply_grav_accel(obj)`

Applies a gravitational force to the obj, towards Planet Alpha.

***


### `update(physics_speed)`

Moves the physics speed along, specified with the physics_speed.

***


### `update_cooldown()`

Adds 1 to the newBlockCooldown, so one cannot spam blocks.

***


### `update_movement()`

If the key TAB is pressed, selected object changes.

WASD all correspond to move_selected([up/down/left/right], [selected_obj])

***


### `lerp_angular_velocity()`

Interpolates the angular_velocity of the selected object to 0.

If the angular_velocity < 0.02, it is set to 0.

***


### `update_trail()`

Creates a trail following the selected object, with a length of 500 frames.

***


### `create_parts()`
Left click -> creates a Block with image Stone.

Right click -> creates a Block with image Wood.

***


### `update_screen()`

Calls update_rot() and update(), using physics speed from variables.physics_speed.