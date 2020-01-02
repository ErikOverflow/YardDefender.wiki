Components can only reference up the hierarchy. If a component requires data from a child, uncle, or niece/nephew, then it must ask the common ancestor for the data (NOT a reference to the component) OR the common ancestor should become the owner of the data. Sibling references and parent references are allowed to be direct. 

I.e. 

1. EquipmentController's Reroll happens. 
2. EC Asks EquipmentStats for the equipped item ID.
3. EC asks EquipmentStats from the Item reference based on the Item ID.
   3b. EquipmentStats fetches the ItemData using ID, then fetches the Item reference from the GlobalItemList. The Item reference is returned.
3. EC grabs the min/max values and cost for the roll from the returned Item Reference.
4. EC gets the GameStats's gold, deducts the cost, then sets GameStats's gold.
5. EC passes the ID and struct containing values to EquipmentStats for update.
6. EquipmentStats triggers the OnItemChanged value to trigger database updates and any calculations.

```
Stats: Data changes
Controller: Game interaction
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