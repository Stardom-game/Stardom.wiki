1.	main.py

	•	Overview: Central script managing game initiation and the main game loop.

	•	run() function: Manages different game modes, UI updates, and controls.


2.	serialiser.py

	•	Overview: Handles saving/loading game data.

	•	Functions:

	•	jsonDump(): Serialises game data to JSON.

	•	jsonRead(): Reads and deserialises JSON data.

	•	save(): Initiates the save process.

	•	load(): Loads saved data and updates the game state.


3.	ui_elements.py

	•	Overview: Provides graphical UI components.

	•	Class: Button for creating interactive buttons with various customisation options.


4.	ui.py

	•	Overview: Manages the user interface, game mode transitions, and background music.

	•	Functions:

	•	close(): Handles quit events.

	•	menu_action() and build_action(): Switches to “building” mode and loads specific background music.

	•	setup(): Sets up the game window and initial mode.

	•	update(), update_mouse(): General UI updates and mouse tracking.


5.	variables.py

	•	Overview: Defines core variables and constants for game settings and UI.

	•	Key Variables: Game mode, display settings, colour constants, UI elements, and physics settings.


6.	planets.py

	•	Overview: Manages planetary objects in the game.

	•	Functions:

	•	setup(): Initialises planets.

	•	update(): Updates all planets in the game.


7.	physics.py

	•	Overview: Provides physics-related functions, like distance and angle calculations.

	•	Functions:

	•	ballistics(): Placeholder for future ballistic calculations.

	•	distance(), angle_of_vector(), rotate_vector(): Mathematical functions for game physics.


8.	camera.py

	•	Overview: Controls the game’s camera view and zoom.

	•	Functions:

	•	update(): Adjusts the camera position and zoom based on the selected object and mouse input.



9.	rocketbuildui.py

	Overview: Manages UI for the rocket-building feature.

	    •	make_part(part): Starts creating a rocket part and adds it to the build.

	    •	back(): Returns to the main menu.

	    •	Full function inspection was still in progress.



Overview

The parts_info.py module defines specifications for various game parts (e.g., command pods, engines, fuel tanks) with attributes such as dimensions, mass, image, and functionality class.

Key Variables

	•	parts: A dictionary of part definitions where each key is a part name (e.g., "commandpodussr"). Each part has:
	•	width, height: Dimensions in pixels.
	•	mass: Mass in tonnes.
	•	image: Reference to the image asset.
	•	class: Type of the part, such as "control" or "engine".
	•	Additional attributes like thrust for engines, which specifies the maximum lift capacity.

This module provides data on available parts, used within other modules like rocketbuildui for building rockets.

Planet.py Documentation

Overview

The planet.py module defines the Planet class, which represents a celestial body in Stardom. Each planet has a position, radius, and associated image, and is set as a static body in pymunk.

Class: Planet

__init__(self, x, y, radius, image)

	•	Purpose: Initialises a planet object.
	•	Parameters:
	•	x, y: Coordinates of the planet’s centre.
	•	radius: Radius of the planet.
	•	image: Key to the image resource representing the planet.
	•	Process:
	•	Creates a static pymunk body at (x, y) with a circular shape and friction.
	•	Adds the planet body and shape to the game space and loads its associated image.

update()

	•	Purpose: Renders the planet on the screen.
	•	Process:
	•	Uses zoomer.blit_zoom() to scale and position the planet image based on the game’s zoom settings.

Launch.py Documentation

Overview

The launch.py module contains a placeholder launch() function, indicating future functionality for initiating a rocket launch sequence. Currently, it lacks an implementation but could potentially include graphical rendering or physics activation during launch events.

launch()

	•	Purpose: Placeholder for future rocket launch functionality.
	•	Current State: Contains only a reference to screen.blit(), with no active code.

Zoomer.py Documentation

Overview

The zoomer.py module manages rendering objects at scaled sizes, depending on the current zoom level. This allows UI and game elements to appear larger or smaller as the camera zooms in or out.

Functions

blit_zoom_rect(obj, rect)

	•	Purpose: Renders a scaled version of an object within a specified rectangle.
	•	Parameters:
	•	obj: The object to be displayed.
	•	rect: pygame.Rect object defining the display area.
	•	Process:
	•	Adjusts the object’s size based on the game’s zoom level (variables.zoom) and the camera offset.

blit_zoom(obj, pos)

	•	Purpose: Renders a scaled object at a specified position.
	•	Parameters:
	•	obj: Object to display.
	•	pos: Position (x, y) on the screen.
	•	Process:
	•	Scales obj based on variables.zoom and positions it according to the game’s camera offset.

blit_zoom_ui(obj, pos)

	•	Purpose: Specifically renders UI elements at a scaled size.
	•	Parameters:
	•	obj: UI element to display.
	•	pos: Position on the screen.
	•	Process:
	•	Uses variables.zoomui for zoom levels specific to UI, ensuring consistency in appearance.