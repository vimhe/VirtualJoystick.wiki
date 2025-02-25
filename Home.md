Welcome to the VirtualJoystick wiki!

# Early preparation for run project,There are two ways (choose one)

1. download example project and add plugin to project: https://github.com/vimhe/VirtualJoystick/

2. Modify your project setting 

![image](https://github.com/user-attachments/assets/446c312c-965a-49dc-b4a6-3fbda57d9093)

Clear "Default Touch Interface" and Open "Use Mouse for Touch".

# How to  run example project .

 1.  Buy plugins "Virtual Joystick", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "VirtualJoystick" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "VirtualJoystick" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/16d2585a-0d0b-4616-9d84-9c1ac95c331b)

# How to add Ability Cooldown data.

1. Open DT_Consume. Set RowName to GameplayAbility Name.

![image](https://github.com/user-attachments/assets/0c012808-472d-4487-9959-036655c3e302)

2. Modify Cooldown Type.

# How to add new key-Ability data.

1.Create new Input Action IA_AttackB, add it to "IMC_Default", set press key

![image](https://github.com/user-attachments/assets/7f0695b8-2cb4-412b-b872-98976f06b87f)
![image](https://github.com/user-attachments/assets/14e355d2-20ce-4096-9a93-025e730887e8)

2. add new ActGameplayAbility data, new montage data 

![image](https://github.com/user-attachments/assets/7b489cb5-a0e1-4916-9d57-6f7b10f2e22c)
![image](https://github.com/user-attachments/assets/a72ee412-57e8-44f4-b6d9-77a41fb0b1b4)

3. Open DT_CharacterPrototype , add default skill

![image](https://github.com/user-attachments/assets/5f0578e6-ef88-43fc-b90b-8637015754a1)

4.Find BP_Player, Add Key input map

![image](https://github.com/user-attachments/assets/110ecd74-ffda-4ed7-be88-16122ca6a1b0)

# Blueprint Description

* Assets: Character Skelemesh,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage
* Config: Character Data, Consume data
* Input : Input Actions
* Map: Test Map


[Youtube](https://youtu.be/fVbpvw5AKmA)