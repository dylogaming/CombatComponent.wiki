## Tutorial Videos

[Custom Melee](https://youtu.be/ihc1jHAkpck)

## Create a child from BP_Weapon 

| ![image](https://github.com/user-attachments/assets/bf799aa1-b736-4e70-8977-d6d91fd2b2de) | ![image](https://github.com/user-attachments/assets/63793347-1d0d-49bb-9e23-a91ba737e8ce) |
| --- | --- | 

## 1. Weapon Type

The first thing you need to decide is if it's going to be a melee or ranged weapon

![image](https://github.com/user-attachments/assets/29eb9451-26b6-40d3-9914-0f1a654e0494)

## 2. Weapon Socket

Then decide the primary socket where the weapon will attach to

Hide bones under the skeleton window & you can see where each preset socket is


<img src="https://github.com/user-attachments/assets/a1564476-5996-41a8-b849-f72cce920ba2" width=50%>

## 3. Other Settings

Set up the rest of the variables respective to your weapon type


## Melee

If creating a melee weapon, I recommend looking to Sword (2 Hand)/Sword & Shield/Fists as examples

Inside BP_Sword 🧩 Attack Pattern we can see 4 attacks have been set


| ![image](https://github.com/user-attachments/assets/ddc938b0-5a0e-44c8-b687-493d9d70dcce) | ![image](https://github.com/user-attachments/assets/117752e2-d148-4803-91f8-b2d601cd657d) |
|---|---|
| ![image](https://github.com/user-attachments/assets/1ca25f06-1879-451d-b0d3-a8863f3c95f2) | ![image](https://github.com/user-attachments/assets/efb4a6d7-6dce-4240-b10a-8ad077865d55) |

The first attack in the array will be used for the default attack. This example is named "1"

Upon attacking, the montage plays and several notify windows run executing additional logic



|<div align="left"> ANW_Damage| <div align="left"> Deals damage to any hit actor during window | <img src="https://github.com/user-attachments/assets/97a50140-90e3-4467-9dca-27af6515caec" width=75%> |
|---|---|---|
|ANW_NextAttack| <div align="left"> If attack input is pressed during this window, the next attack specified, in this example "2" is played | ![image](https://github.com/user-attachments/assets/ae0c0b61-31ef-45b9-985a-05d31180c70e)|
| ANW_WeaponTrail (Name gets changed when you assign trail particle)| Spawns a weapon trail following weapon during attack animation |![image](https://github.com/user-attachments/assets/c3afac0e-bc93-4d68-bf71-814be11655c3)|



#### ⚠️ Note ⚠️

If you set "👾 Debug" to true, you will see the collision generate during damage window

|<img src="https://github.com/user-attachments/assets/847aad0a-025f-4294-baa9-a7172b1773e4" width=60%>|<img src="https://github.com/user-attachments/assets/77497786-0bd5-4f66-b706-cc0d90cce765" width=100%> |
|---|---|





















