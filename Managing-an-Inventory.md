### Relevant scripts:
- [**Data.cs**](https://github.com/ErikOverflow/YardDefender/blob/master/YardDefender/Assets/Scripts/Data/Data.cs)
- [**InventoryInfo.cs**](https://github.com/ErikOverflow/YardDefender/blob/master/YardDefender/Assets/Scripts/Data/InventoryInfo.cs)
- [**EquipmentInfo.cs**](https://github.com/ErikOverflow/YardDefender/blob/master/YardDefender/Assets/Scripts/Data/EquipmentInfo.cs)

### General Overview:

Inventory scripts are built using a combination of the 3 categories: [**Data**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Data), [**Controllers**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Controllers), and [**Templates**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Templates).

**_Concept: code agnosticism:_** _Data classes (usually monobehaviours ending in Info.cs) should never have circular references. In this example, EquipmentInfo needs to reference InventoryInfo, but InventoryInfo does not even need to know it exists._

[**InventoryInfo.cs**](https://github.com/ErikOverflow/YardDefender/blob/master/YardDefender/Assets/Scripts/Data/InventoryInfo.cs) contains all inventory items with their current "equipped" and "unequipped" state. The inventory items ... to be continued.