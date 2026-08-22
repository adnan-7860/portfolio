Create a **large-scale 3D open-world action-adventure game** with an original world, characters, vehicles, missions, buildings and visual identity.

The game should feel like a **modern AAA open-world game**, with the freedom to explore a living city, drive vehicles, interact with the environment, complete missions and discover hidden locations.

Do NOT copy GTA 5's characters, map, missions, logos, music, assets, story or branding. Create a completely original game.

## GAME ENGINE

Build the game using **Unreal Engine 5**.

Use:

* C++
* Blueprints where useful
* Nanite
* Lumen
* World Partition
* Enhanced Input
* Niagara
* Chaos Vehicle System

Make the project structured and scalable.

## OPEN WORLD

Create a large seamless open-world map containing:

* Modern city
* Downtown
* Suburbs
* Industrial area
* Highway
* Countryside
* Mountains
* Forest
* Rivers
* Beaches
* Small villages
* Gas stations
* Shops
* Parking areas
* Construction zones
* Warehouses

The world should feel alive rather than empty.

Add:

* Traffic
* Pedestrians
* Wildlife
* Changing weather
* Day/night cycle
* Street lights
* Signs
* Billboards
* Shops
* Interactive locations

Use World Partition for streaming the world efficiently.

## PLAYER CHARACTER

Create an original third-person playable character.

Features:

* Walk
* Run
* Sprint
* Jump
* Crouch
* Climb
* Dodge
* Enter vehicles
* Exit vehicles
* Swim
* Use equipment
* Interact with objects

Use smooth third-person animations.

Add:

* Idle animation
* Walking animation
* Running animation
* Sprint animation
* Jump animation
* Landing animation
* Crouching
* Turning
* Vehicle interaction animations

Create a character customization system for:

* Clothing
* Hairstyle
* Accessories
* Colors

## VEHICLES

Add multiple vehicle types.

### CARS

Create different fictional vehicles:

* Sports car
* Supercar
* Sedan
* SUV
* Pickup
* Taxi
* Police car
* Van
* Truck

Each vehicle should have:

* Working steering
* Acceleration
* Braking
* Reverse
* Suspension
* Engine sound
* Headlights
* Brake lights
* Damage system
* Vehicle health
* Enter/exit system

Use the Chaos Vehicle System.

## BIKES

Add motorcycles and bicycles.

Motorcycles should support:

* Leaning
* Steering
* Acceleration
* Braking
* Vehicle damage
* Engine sounds
* Enter/exit animations

Bicycles should have different handling from motorcycles.

## TRAFFIC SYSTEM

Create intelligent city traffic.

Vehicles should:

* Follow roads
* Stop at traffic lights
* Avoid obstacles
* Change lanes
* React to collisions
* Avoid the player
* Spawn/despawn intelligently

Traffic density should change depending on the location and time of day.

## NPC SYSTEM

Create a believable population.

NPCs should:

* Walk around
* Talk
* Use shops
* Cross roads
* Drive vehicles
* React to the player
* React to accidents
* Run away from dangerous situations
* Enter buildings where appropriate

Create different NPC types:

* Civilians
* Workers
* Drivers
* Shopkeepers
* Police
* Mission characters

Avoid repetitive NPC behavior.

## COMBAT SYSTEM

Create an original fictional action-combat system.

Include different fictional weapon categories such as:

* Pistols
* SMG-style weapons
* Rifles
* Shotguns
* Non-lethal equipment

The combat system should include:

* Aim
* Fire
* Reload
* Weapon switching
* Recoil
* Hit detection
* Health
* Armor
* Hit reactions
* Cover
* NPC combat behavior

Keep weapons fictional and original.

Do not copy real-world weapon branding or assets.

## POLICE / WANTED SYSTEM

Create a dynamic law-enforcement system.

The player's actions can increase a wanted level.

Police NPCs should:

* Detect suspicious activity
* Chase the player
* Search nearby areas
* Coordinate with other units
* Use vehicles
* React to the player's location
* Stop searching after losing the player

Create multiple wanted levels with progressively stronger responses.

Do not make this system identical to GTA.

Give it an original design.

## COMBAT AI

Enemies should have intelligent behavior.

AI should be able to:

* Detect player
* Take cover
* Patrol
* Chase
* Attack
* Retreat
* Coordinate
* Search for the player
* React to damage

Use Unreal Engine AI systems such as:

* Behavior Trees
* AI Perception
* EQS where appropriate

## BUILDINGS

Create detailed buildings across the city.

Include:

* Apartments
* Houses
* Offices
* Shops
* Restaurants
* Garages
* Warehouses
* Hospitals
* Police stations
* Hotels
* Schools
* Industrial buildings

Some important buildings should be enterable.

Create interiors with:

* Furniture
* Lighting
* Decorations
* Interactive objects
* NPCs

## MISSIONS

Create a mission system.

Mission types can include:

* Driving
* Exploration
* Chase
* Investigation
* Delivery
* Rescue
* Stealth
* Combat
* Vehicle challenges

Each mission should have:

* Objective
* Mission marker
* Mission UI
* Checkpoints
* Success state
* Failure state
* Rewards

Create a story with original characters and locations.

## STORY

Create an original protagonist and supporting characters.

The story should have:

* Main missions
* Side missions
* Character relationships
* Dialogue
* Cutscenes
* Discoverable events
* Story progression

Do NOT copy GTA characters or storylines.

## WORLD EVENTS

Add random events throughout the open world.

Examples:

* Vehicle breakdowns
* Traffic accidents
* NPC arguments
* Police activity
* Street events
* Emergency vehicles
* Random discoveries
* Hidden locations

The player should feel that the world continues even when they are not doing missions.

## ENVIRONMENT

Create realistic environments with:

* Trees
* Grass
* Rocks
* Roads
* Sidewalks
* Bridges
* Street furniture
* Signs
* Buildings
* Power lines
* Water
* Terrain

Use procedural techniques where useful.

## WEATHER

Create a dynamic weather system with:

* Clear
* Cloudy
* Rain
* Heavy rain
* Fog
* Storm

Weather should affect:

* Lighting
* Roads
* Vehicle handling
* Reflections
* Atmosphere

## DAY / NIGHT

Add a real-time day/night cycle.

Include:

* Sunrise
* Day
* Sunset
* Night

Change:

* Sun position
* Sky
* Street lighting
* Building lights
* Traffic density
* NPC behavior

## GRAPHICS

Make the game visually impressive.

Use:

* Nanite
* Lumen
* High-quality materials
* Dynamic lighting
* Realistic shadows
* Reflections
* Volumetric fog
* High-resolution textures
* Detailed environments
* Particle effects

The visual quality should target a **modern AAA-style look** while remaining optimized.

## ANIMATION

Use high-quality animation for:

* Character movement
* Combat
* Vehicles
* NPC behavior
* Interactions
* Climbing
* Swimming
* Entering vehicles

Use animation blending and state machines to make movement smooth.

## UI

Create a clean modern HUD containing:

* Health
* Armor
* Current objective
* Mini-map
* Vehicle information
* Wanted indicator
* Interaction prompts

The HUD should be minimal and original.

## MAP

Add a world map that shows:

* Player location
* Mission locations
* Important buildings
* Shops
* Garage
* Safe locations
* Discoveries

Allow the player to place map markers.

## SAVE SYSTEM

Create:

* Manual save
* Automatic checkpoints
* Mission progress
* Player location
* Vehicle information
* Story progress

## AUDIO

Add immersive audio:

* Vehicle engine sounds
* Tire sounds
* Footsteps
* Environment sounds
* City ambience
* Rain
* Wind
* UI sounds
* Original background music

Do not use copyrighted GTA music.

## PERFORMANCE

Optimize the game for large worlds.

Use:

* World Partition
* Level streaming
* LODs
* Nanite
* Occlusion
* Object pooling
* Efficient AI spawning
* Efficient traffic spawning

Target stable performance.

## DEVELOPMENT STRUCTURE

Organize the project into systems:

```text
Player System
Vehicle System
NPC System
Traffic System
Combat System
Mission System
AI System
World System
Weather System
Day/Night System
UI System
Save System
Audio System
```

Use reusable C++ classes and Blueprint components.

## FINAL GOAL

Create an original **3D open-world adventure game** where the player can:

**EXPLORE**

**DRIVE**

**RIDE**

**FIGHT**

**DISCOVER**

**COMPLETE MISSIONS**

**INTERACT WITH THE WORLD**

The final result should feel like a **living, cinematic, large-scale open world**, inspired by the freedom and scope of modern open-world games but completely original in its characters, world, gameplay, story and visual identity.

Start with a playable vertical slice first:

1. One small section of the city
2. One playable character
3. One car
4. One motorcycle
5. Basic NPCs
6. Basic traffic
7. Basic combat
8. One mission
9. Day/night cycle
10. Basic UI

Make that vertical slice fully playable before expanding the world.
