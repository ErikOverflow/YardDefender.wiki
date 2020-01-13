### Relevant Scripts:

- [Data.cs](https://github.com/ErikOverflow/YardDefender/blob/master/YardDefender/Assets/Scripts/Data/Data.cs)
- [DataService.cs](https://github.com/ErikOverflow/YardDefender/blob/master/YardDefender/Assets/Scripts/Data/DataService.cs)

### Relevant Plugins:

- [SQLite4Unity3d](https://github.com/robertohuertasm/SQLite4Unity3d)

### Usage:

DataService.cs should be configured in the execution order to run before any other scripts. This ensures that the script is available for reading/writing to a DB, even during Awake.

The abstract class Data is the root class for all other data classes that contains only 1 colum: Id. If something is to be stored to the DB, it should implement Data to be used in generic CRUD methods in DataService:
```
public abstract class Data
{
    [SerializeField] int id;
    [AutoIncrement, PrimaryKey] public int Id { get => id; set => id = value; }
}
```

If your game contains multiple save slots, it is advisable to store data alongside a "GameId". To make CRUD methods that pull only from a specific save slot, an abstract class GameData is created that additionally holds a SaveId:
```
[Serializable]
public abstract class GameData : Data
{
    [SerializeField] int saveId;
    public int SaveId { get => saveId; set => saveId = value; }
}
```

Assuming all data classes implement Data or GameData, DataService should not require any additional extending except in very specific use cases.

### Examples:

Reading data by Id.
```
saveData = DataService.instance.ReadRowById<SaveData>(saveId);
```

Read data by GameId (A specific save slot):
```
PlayerData playerData = DataService.instance.ReadRowByGameId<PlayerData>(saveId);
```

Update data:
```
DataService.instance.UpdateRow<PlayerData>(playerData);
```

Create Data:
```
PlayerData playerData = DataService.instance.CreateRow<PlayerData>();
playerData.SaveId = saveData.Id;
DataService.instance.UpdateRow<PlayerData>(playerData);
```