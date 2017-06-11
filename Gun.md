Gun data is not actually the weapon itself as the Armory mod will create a new weapon instance per ItemStack. Rather data loaded describes all weapons of the same name. So make sure when creating data to give an average and generic take on the weapon. As modifications and upgrades can be implemented to make the weapon more specific.

# Requirements
Gun data requires that an ammo type be generated in order to accept ammo correctly. You will also need to create a least one ammo item for the weapon to be load. As well a clip type will need to be created if the weapon is not a breach or front loaded weapon.

# Clips
Clips are defined in a separate entry as weapons can normally accept several different clips.

# Reload Type
Reload type is how the weapon is reloaded by the user. 

* Front loaded - weapon can only accept one round from the front (Muskets, Cannons, RPG)
* Breach loaded - weapon can only accept one round from the back (Civil war rifles, bolt action rifle, Cannons)
* Hand feed - weapon has to be feed one round at a time (Shotguns, Revolvers)
* Clip -  weapon accept some kind of clip that contains any number of rounds (Most weapons)
* Belt - same as a clip but has slightly different handling and will accept clips additional

# Format
```json 
"gun": {
    "name": "translationName",
    "gunType": "typeOfGun",
    "ID": "modName:uniqueGunName",
    "ammoType": "idOfAmmo",
    "reloadType": "howTheGunReloads",
    "fallOff": "lossInAccuracyByDistance",
    "mass": WeightOfGunInGrams,
    "rateOfFire": NumberOfRoundsPerMin,
    "reloadTime": TimeInTicksToReload
  }
```
1. Name - translation key of the weapon, should be unique to your mod/package. Will be prefixed by mod ID and type.
2. gunType - does not affect the weapon logic. Is used by other tools to help ID and determine how the weapon should be used. Will affect AI logic later down the road and side arm logic.
3. ID - unique ID to reference the weapon and save it to the world.
4. ammoType - type of ammo used by the weapon. Ex. 9mm, 5.56, .308, .22L, 12g, 20mm, HE 120mm
5. reloadType - how does the gun reload, see reload types for options
6. fallOff - optional, how much accuracy does the weapon lose per meter of travel
7. mass - optional, how much does the weapon weight (unloaded no upgrades) in grams
8. rateOfFire - how many rounds can the weapon fire in a minute, ignoring clip size
9. reloadTime - how long does it take in ticks to reload the weapon, 20 ticks equal a second

# Format Rendering
```json 

"render": {
    "contentID": "idOfGun",
    "type": "gun",
    "states": [ .... states ....] }

```
states are different positions the weapon can be in for rendering. This can be 1st person, 3rd person, entity, etc. It also includes sub-states such as an empty weapon, no round chambered, aimed, fired from the hip, lowered, and much more.

See VoltzEngine wiki on how to implement states.

## List of states
* item.inventory
* item.equipped
* item.first
* item.entity

If any of these states is not provided a tempory render will be used.

Keep in mind most of the state system only works with 3D models. However, 2D textures can still be used but include no customization such as scale, rotation, and position. 

## List of sub-states
Add .gun.stateName to the end of any normal state
* aimed or sighted - aimed, default is fire from the hip
* empty - nothing loaded in the gun, chamber & clip
* lowered - lowered aiming at the ground
* chamber.none - no round chambered with bolt back
* clip.none - no clip loaded
* clip.empty - clip is loaded but empty

If one of these states is not included the default state will be rendered. It is idea to at least include an aimed and unaimed state for players. As most 3D weapons do not render well without extra changes. 
