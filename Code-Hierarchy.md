Components can only reference up the hierarchy. If a component requires data from a child, uncle, or niece/nephew, then it must ask the common ancestor for the data (NOT a reference to the component) OR the common ancestor should become the owner of the data. Sibling references and parent references are allowed to be direct. (I.e. EquipmentController's Reroll needs to reroll. Then it must ask the EquipmentStats for the reroll cost.

```
Stats: Data and Triggers on change of data
Controller: Action
|-- GameStats (GameData)
   |-- Player (no data)
      |-- InventoryStats (ItemData)
         |-- EquipmentStats
         |-- EquipmentController //Strictly actions
            - Equip
            - Unequip
            - Reroll
      |-- InventoryController
         - Pick up
         - Sell
      |-- PlayerStats (PlayerData)
         |-- MovementStats (PlayerData)
         |-- MovementController //Strictly actions
      |-- BarkStats //StrictlyData (driven by PlayerStats and EquipmentStats)
      |-- BarkController

```