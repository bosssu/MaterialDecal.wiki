### Resources
* standard materials

[standard material package](https://drive.google.com/file/d/1Fb2GHFzH0xg0vsD389OnGK_TVO74vlvC/view?usp=sharing)
* custom material

[You can refer to this resource.](https://drive.google.com/file/d/1nVRh5ji7IND3epmVtQnGjhvWOzrqjq4R/view?usp=sharing)

[This is the original unity resource.](https://drive.google.com/file/d/1C3zpUv6EH346-3-WIXUU-lis8bN56pqa/view?usp=drive_link)
### Typical configuration file

The following figure is a typical material attribute configuration file. A configuration file can define the attributes of multiple materials in the assetbundle package. The following is a brief explanation of each label.

![image](https://github.com/user-attachments/assets/0c655cf0-047c-473d-b355-14fe737f0c6f)


1: Material name.
2: Attribute name, which is the name of the parameter in the material Shader.
3: Attribute type.
4: Attribute default value.
5: Value range.

Attribute types are divided into these categories: Color, Float, Scaleoffsetfloat, Texture, Vector.

Color: "1,1,1 ",corresponding to R,G,B G and B of colors respectively.

![image](https://github.com/user-attachments/assets/5accb5e4-0505-4809-ae01-ce0fff1c67a6)


Float : "1"

![image](https://github.com/user-attachments/assets/5fa5ad5d-ba3f-40fc-9197-17c7e97993ea)

ScaleOffsetFloat : "1"

![image](https://github.com/user-attachments/assets/8c08b210-6006-4727-974c-2fa3a90335c3)

Texture: it can contain three additional attributes: texturetype, wrapmode and defaultvalue.

![image](https://github.com/user-attachments/assets/48287e3f-b786-4959-838c-c8436f13224d)

Vector: "1,1,0,1 ":indicates a Vector4, which corresponds to X, Y, Z and W respectively.

![image](https://github.com/user-attachments/assets/a4f2bcde-3fc4-4205-bce4-d7a7dcba6078)


When making the configuration file, please ensure that the material name, attribute name and type are completely correct, otherwise the plug-in may not work properly.