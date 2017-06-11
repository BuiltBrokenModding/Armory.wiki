Gun data is not actually the weapon itself as the Armory mod will create a new weapon instance per ItemStack. Rather data loaded describes all weapons of the same name. So make sure when creating data to give an average and generic take on the weapon. As modifications and upgrades can be implemented to make the weapon more specific.

##Requirements
Gun data requires that an ammo type be generated in order to accept ammo correctly. You will also need to create a least one ammo type for the weapon to be load. As well a clip type will need to be created if the weapon is not a breach or front loaded weapon.

##Clips
Clips are defined in a separate entry as weapons can normally accept several different clips.

##Reload Type
Reload type is how the weapon is reloaded by the user. 

* Front loaded - weapon can only accept one round from the front (Muskets, Cannons, RPG)
* Breach loaded - weapon can only accept one round from the back (Civil war rifles, bolt action rifle, Cannons)
* Hand feed - weapon has to be feed one round at a time (Shotguns, Revolvers)
* Clip -  weapon accept some kind of clip that contains any number of rounds (Most weapons)
* Belt - same as a clip but has slightly different handling and will accept clips additional

##Format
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

##Format Rendering
```json 

"render": {
    "contentID": "idOfGun",
    "type": "gun",
    "states": [ .... states ....] }

```