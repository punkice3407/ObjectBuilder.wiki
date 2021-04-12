### Compilation
1. Now you will need to generate self signed certificate(if you already have it then skip this step), so open command terminal(as administrator) and go to Apache Flex/bin, my is _C:\Apache Flex\bin_
   * Here's a simple command you will need _**adt -certificate -cn YOUR_NAME 2048-RSA object_builder.p12 YOUR_PASSWORD**_
   * example command _**adt -certificate -cn whiteblXK 2048-RSA object_builder.p12 123456789!**_
   * For mor info go here: [Adobe AIR ADT](https://help.adobe.com/en_US/air/build/WS901d38e593cd1bac1e63e3d128fc240122-7ffc.html)
   * Copy newly created object_builder.p12 file into source folder

   ![](https://i.imgur.com/pHM6xo6.png)

1. Open source folder in Visual Studio Code and open asconfig.json file, then set SDK
   ![](https://i.imgur.com/HvyAMe6.png)

   * Click _Add more SDKS to this list_ and find main Apache Flex folder then select it.
   ![](https://i.imgur.com/pfdtOcM.png)
   ![](https://i.imgur.com/7N4D67N.png)

2. Now you will need to _Configure Default Build Task_
   * Go to _Terminal_, and _Configure Default Build Task_

   ![](https://i.imgur.com/bI6RgLg.png)
   * Select _**Adobe Air: package Windows release (captive runtime)**_

   ![](https://i.imgur.com/IafUPSZ.png)

3. Now you are ready to compile this project.
   * Go to _Terminal_ and _Run Task_

   ![](https://i.imgur.com/yY1LNgZ.png)

   * It will open terminal at the bottom of VS Code
   * And ask for password, password is always hidded
   ![](https://i.imgur.com/4GqaVEZ.png)

   * Compiled without problems
   ![](https://i.imgur.com/AFVJLKi.png)

   * You can find ObjectBuilder.exe in source/bin folder
   ![](https://i.imgur.com/VHLjqg9.png)
   ![](https://i.imgur.com/dabYhU9.png)






   