# Design

Badmars units should be simple. The complexity of the game lies in the giant world and community interactions, the units and buildings should consist of simple micro that lies under complex macro.

Mostly stealing  the initial unit composition from Boundless Planet, with some changes.

## Movement Types

* Air Units
* Naval Units
* Ground Units
* Stationary Buildings

Maybe in the future:

* Underwater Units
* High Altitude Units

## Utility types

* Construction
* Resource Storage

## Attack types

* Laser
 * rapid fire
 * weak
 * long range (maybe 10 tiles)
 * can attack air
* Cannon
 * medium reload
 * good damage
 * medium/short range (maybe 4 tiles)
 * cannot attack air
* Heavy Cannon
 * longer reload
 * high damage
 * medium/short range (maybe 5 tiles)
 * more DPS than regular cannon
 * cannot attack air
* Artillery
 * very long reload
 * super high damage
 * long range (maybe 10 tiles)
 * maybe about the same DPS as a regular cannon
 * cannot attack air
* Heavy Artillery
 * very very long reload
 * super super high damage (but maybe not one-shot?)
 * very long range (maybe 15 tiles) that is longer than vision
 * cannot attack air
* Flak
 * medium reload
 * very high damage
 * decent range
 * can only attack air

## Units


### Ground
* Tank
 * regular cannon
 * slow-ish
 * ok-ish fuel usage
 * ok-ish health
 * main bread-and-butter cannon fodder unit
* Scout
 * laser
 * longer vision
 * low fuel usage
 * low health
* Heavy Tank
 * heavy cannon
 * same speed as regular tank
 * slightly worse fuel usage, but more DPS, for a worse fuel to DPS ratio than regular tank
 * better health than regular tank
* Artillery
 * artillery gun
 * slower than tanks
 * about the same fuel to DPS ratio as a tank
 * better health than regular tank
* Heavy Artillery
 * heavy artillery gun
 * same speed as artillery
 * more fuel usage than artillery, about the same fuel to DPS ratio as a heavy tank.
 * high health
 * OK-ish vision, however attack range is farther than vision, so combo with other units.
* anti-air
 * flak gun
 * about as fast as a tank
 * more health than a tank
 * about as much fuel usage as a tank
* Builder
 * no attack
 * faster than transport, slower than tank
 * can construct buildings
 * no iron storage, has to have a nearby storage unit for resources.
* Transport
 * no attack
 * slower than builder
 * can carry resources to make buildings.
 * can transfer iron between buildings either once manually, or on an automatic supply route.


### Air

* Air Scout
 * laser
 * attack both air and ground/naval
 * very fast
 * high fuel usage
 * weak defense
* Plane
 * Cannon
 * attacks both air and ground/navel
 * Fast (but slower than air scout)
 * very high fuel usage
 * weak defense
* Bomber
 * Very heavy attack, mainly for buildings (can one-shot most/all units)
 * slow reload
 * can only attack ground/naval
 * slower than planes
 * very high fuel usage
 * weak defense
* Air Transport
 * no attack
 * can transport 1 ground unit
 * weak defense
 * obscene fuel usage
 * high cargo capacity
 * slow

### Naval

* Small Ship
 * artillery gun
 * flak cannon
 * can attack long range land/naval or close range air
 * ok fuel usage
 * ok speed
 * better fuel to DPS ratio than most units
* Large Ship
 * Heavy artillery gun
 * can only attack air/naval
 * ok fuel usage
 * slightly slower than small ship
 * best fuel/dps ratio of all units
* Transport Ship
 * no guns
 * ok fuel usage
 * slower than small ship
 * can transport several ground units
 * can transport an insane amount of resources
 * good defense

## Buildings

* Wall
 * stationary high-HP unit with no vision
* Gate
 * like a wall, except it only allows allies through. slightly weaker than a normal wall.
* Storage
 * Stores resources and supplies them to the nearby area
* Factory
 * Makes ground units
* Command Center? (not sure on this one)
 * Possible 'base definer' unit that combines resource stores of everything within range.
 * makes base layout simpler. this building would define the resource area instead of storage.
 * What to do if bases overlap?  maybe don't allow this?
* Airport
 * makes air units
* Shipyard
 * makes naval units
* Defense Cannon
 * great bang for buck defensive unit
 * can attack ground/naval and air
* Power Plant? (not sure on this one)
 * use fuel and provide power to the base for factories and defenses