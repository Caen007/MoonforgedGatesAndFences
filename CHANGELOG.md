# v1.0.0

* Initial upload

# v1.0.1

* Fixed an issue where prefabs would be registered twice when reloading worlds in the same game session, making the pieces unbuildable and undestroyable.

# v1.0.4

* Fixed the icon for Black Fence.
* Fixed price for Viking Gate

# v1.0.5

* Added Wolf Gate

# v1.0.6

Added 5 new gates :

M\_MedievalMetalDoor
M\_GargoyleFence\_5m
M\_Hobbit\_Door
M\_Garden\_Gate\_Arch
M\_Gargoyle\_Gate

# v1.0.7

* Added Moonforged Swamp Gate.
* Tweaked prices for some of the older gates and fences.
* Revamped the old Viking gate.
* Fixed the shader for the Hobbit Door window.



v1.0.

* Rebuilt AssetBundle for the latest Valheim / Unity version (Vulkan compatible).
* Dverger Gate is now double-sided and placed as a single complete gate.
* Silver Gate is now double-sided and placed as a single complete gate.



v1.0.9

* Added Fenrir Gate ( stone gate )
* Added Meadows Fences and Gates for gardens big and small.
* Optimized files for latest version of Valheim.
* The mod works also for Mac users now.



v1.1.0

* Updated Moonforged Gates \& Fences for the latest Valheim and Unity versions.
* Updated build piece registration for the current Valheim build system.
* Fixed gate and door open/close sounds after the Unity / Valheim update.
* Gate and door sounds are now assigned from Valheim at runtime instead of relying on old bundled SFX prefab references.
* Added metal gate open/close sounds to metal gates, including the Gargoyle Gate and Wolf Gate.
* Added normal door open/close sounds to garden-style gates, the Medieval Metal Door, and the Viking Arch Gate.
* Added darkwood gate open/close sounds to the remaining heavy wooden gates.
* Preserved the Wolf Door custom open/close sounds.
* Fixed Wolf Gate mesh import issues for the newer Unity version.
* Improved compatibility with the current Jötunn build menu system.
* No existing prefab names, recipes, build costs, placement sounds, destruction sounds, or build pieces were removed.



v1.1.1

* 
* \* Fixed spelling issues in the README file.
* \* Updated internal Jötunn piece registration to avoid unnecessary mock-reference processing.
* \* Reduced Jötunn MockManager warning spam during piece registration.
* \* No prefab names, recipes, build costs, crafting stations, placement effects, destruction effects, or gate/door sound logic were changed.



# v1.1.2

* Added Moonforged Twin Dragon Castle Gate (M_Twin_Dragon_Castle_Gate).
* Added Moonforged Twin Dragon Door (M_Twin_Dragon_Door).
* Added Moonforged Dragon Door (M_Dragon_Door).
* Added Moonforged Green Twig Fence (M_Green_Twig_Fence).
* Added Moonforged Twig Fence (M_Twig_Fence).
* Numbered all build piece registrations for easier reference.
* Corrected the display name "Moonforged Archgate" to "Moonforged Arch Gate".
* Updated the README with the new pieces, screenshots, default hammer tab name, and config file path.

# v1.1.3

* Added Moonforged FineWood Terrace Door (M_Finewood_Terrace_Door).
* Added Moonforged FineWood Terrace Arch Door (M_Finewood_Terrace_ArchDoor).
* Added Moonforged FineWood Terrace Door with Fanlight (M_Finewood_Terrace_Door_Arched).
* Build each terrace door at a Workbench for 15 FineWood.
* All three doors use custom balcony opening and closing sounds without added echo or reverb.
* Added Valheim's wood placement and destruction sounds and visual effects to all three terrace doors.
* Updated the mod's BepInEx and Jötunn build references.
