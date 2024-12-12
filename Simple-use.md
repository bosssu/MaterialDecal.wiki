### Common
1. Export an assetbundle with some materials from unity. The material can be a standard material or a custom shader material.
2. Import the assetbundle exported in the first step. Materials that can be used for projection will appear in the options.

![image](https://github.com/user-attachments/assets/870ceb3a-4f46-401f-a2fa-b2be60725d90)

3. Depending on the type of material (custom material, standard material), you may need additional operations.

### For standard materials:

![image](https://github.com/user-attachments/assets/e6ae99e2-0b6d-4ba0-95dc-28c4dfc70241)

You don't need to do other extra operations. When you select a material, the corresponding adjustable options will appear under Dynamic Parameter. You can adjust the corresponding parameters in real time.

![image](https://github.com/user-attachments/assets/483dfa56-fb66-481d-a924-e84d97162297)


### For custom materials, you may need to know something about unity material:
1. If you want to adjust your custom material properties in real time, you need to make a file for material property configuration first. [Refer to here for details on how to make it](https://github.com/bosssu/MaterialDecal/wiki/How-to-make-a-material-configuration-file).

> Of course, if you just need to project the material, you don't need to adjust the material properties. There is no need to create a configuration file.
2. put the configuration file in the same directory as assetbundle. And keep the file name the same. Plug-ins will read this configuration file and generate corresponding parameter mappings for adjustment.

![image](https://github.com/user-attachments/assets/05f7cef4-458f-42c2-ba5d-f3fb0e712fbc)

3. When you select a material, the corresponding adjustable options will appear under Dynamic Parameter. You can adjust the corresponding parameters in real time.

