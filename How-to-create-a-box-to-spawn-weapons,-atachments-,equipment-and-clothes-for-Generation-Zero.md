**1.First open deca and go to editor\entities\loot\loot_containers and chose loot_container_ammobox_handgun_starterpack.epe**

**2.Go to tab Modding and hit PREP MODD**

![](https://github.com/kk49/apex_engine_info/blob/master/PREP%20MODD.png)

**3.Download the .xml file that i make it to be easy to add up to 250 items.**

[Dowload the xml file.](https://github.com/kk49/apex_engine_info/blob/master/Script%20to%20Spawn%20250%20Items%20.zip)

**4.Extract the .xml file in work\gz\mod\editor\entities\loot\loot_containers and delete the loot_container_ammobox_handgun_starterpack.epe**

**5.Edit the .xml file adding what you want , adding the data names of items not the ingame names:**

![](https://github.com/kk49/apex_engine_info/blob/master/Spawn%20Box.png)

**Names of items are listed in equipment.bin  from settings\hp_settings**

**6.After you finish editing , save it ,open Ashen-Mod-Tools-for-JC4 and drag the loot_container_ammobox_handgun_starterpack.xml over PropertyContainer.exe to repack.**

[Download Ashen-Mod-Tools-for-JC4](https://github.com/kk49/apex_engine_info/blob/master/Ashen-Mod-Tools-for-JC4.zip)

**7.Draging loot_container_ammobox_handgun_starterpack.xml over PropertyContainer.exe will result the** **loot_container_ammobox_handgun_starterpack.epe **

**8.Now delete loot_container_ammobox_handgun_starterpack.xml and hit Build Modded Files button from deca.**

**9.After deca finish the build go to work\gz\build\editor\entities\loot\loot_containers and copy loot_container_ammobox_handgun_starterpack.ee an add it, for exemple to dropzone\editor\entities\equipment , and rename it for exemple boombox_01_thrown.ee**

**Everytime you drop Boombox , a box will apear full with items that you added in loot_container_ammobox_handgun_starterpack.xml**
**You can use other than boombox_01_thrown : lure_radio_thrown ,ammo_station_01_thrown and field_radio_01_thrown**
