# Get ready with VLC.package

Donwload VLC.package and create a project to then add the package, follow the steps:

1. Crear repositorio en Github
2. Clonar repositorio
3. Crear proyecto de Unity, con template URP, en la carpeta del repositorio
4. Meter paquetes GLTFUtility, localization, TMP: https://github.com/Siccity/GLTFUtility.git , com.unity.localization , com.unity.textmeshpro

To install any package we go to window -> Package Manager

![image](https://github.com/Capi-Metaverse/Template/assets/119490912/2ed9a801-fab6-4a15-b905-9324c74d8f9a)

Inside of Package Manager we go to UnityRegistry and we can either add from a git url on the upper left corner or we can search for a known package on the upper right corner:

![image](https://github.com/Capi-Metaverse/Template/assets/119490912/80967a94-54f7-4ec4-bd5a-829320964334)
![image](https://github.com/Capi-Metaverse/Template/assets/119490912/f7ee3ebb-aa43-43f7-8e80-c07894ce7084)


5. Drag the VLC.package to the Assets folder  and import the package

6. Añadir layers y tags necesarias: Interact e interactive en todos los objetos intereactables como las puertas

![image](https://github.com/Capi-Metaverse/Template/assets/119490912/5e3ad23f-a90f-4eb2-9f83-9503b6a65650)

## Hoteling reservation

To add the Hoteling, just import the hoteling.prefab and adapt the logic if needed.

HotelingCanvas is formed by 96 buttons, each one corresponding to one seat in the office. Seats have numbers from 0 to 95

![image](https://github.com/Capi-Metaverse/Template/assets/119490912/8d8a3dab-410e-46a0-9114-b5986b0a9c27)
![image](https://github.com/Capi-Metaverse/Template/assets/119490912/03b4298f-339f-4b25-8475-8c6f02c69dc7)

Chairs are stored in a list of gameobjects, each one of those gamobjects is a 3D Chair inside the virtual representation of Valencia Office. You as a player can interact with the chair also without clicking the hoteling map just pressing E when near a chair.

[Header("ChairList")]
[SerializeField]  private List<GameObject> _seatList;

 //Sit Character
 GameObject seatGameObject = _seatList[_seatNumberSelected];
 seatGameObject.GetComponent<ChairInteraction>().SitCharacter(FindObjectOfType<CharacterControllerScript>().gameObject);

![image](https://github.com/Capi-Metaverse/Template/assets/119490912/f1b8cfb1-a5ab-4e36-9658-d5ed37441289)
![image](https://github.com/Capi-Metaverse/Template/assets/119490912/a5501a3c-4cc0-4caf-aeda-91ef0bdcf594)



