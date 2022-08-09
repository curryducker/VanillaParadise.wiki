Vanilla Paradise Installation Guide
## **Client Installation**

* Download the modpack from [CurseForge](https://www.curseforge.com/minecraft/modpacks/vanillaparadise) and install it using a compatible launcher, be sure to use Java 8.

## **Server Installation**

* Download the serverpack from [CurseForge](https://www.curseforge.com/minecraft/modpacks/vanillaparadise)
* Unzip the pack and install [Forge 36.2.39](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.16.5.html) for server.
* Make a file named start.sh or start.bat (depending on your OS). The recommended start script is

`java -Xmx8G -Xms8G -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M -XX:+UseG1GC -jar forge-1.16.5-36.2.39.jar nogui`

## **Updating**
When updating, be sure to make a backup of your world and be sure swap out the folders that come delivered with the pack! Updates may include updates to datapacks, be sure to reload them!