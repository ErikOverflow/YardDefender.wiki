DataService.cs
```
public DataService instance;

void Awake()
{
    instance = this;
    string databasePath = string.Format("{0}/{1}", Application.persistentDataPath, databaseName);
    if (!File.Exists(databasePath))
    {
        using (FileStream fs = File.Create(databasePath))
        {
            fs.Close();
        }
    }
    _connection = new SQLiteConnection(databasePath);
    CreateDB();
}
```

Game.cs
```
GameData gameData;

public Action DataLoaded;

void Awake()
{
    // Get selected game from playerprefs and set gameData.id;
}

void LoadData()
{
    gameData = DataService.instance.ReadGameData<GameData>(gameData.id);
}
```

Player.cs
```
PlayerData playerData;

public static Action DataChanged;

void Awake()
{
    gameData.DataLoaded += LoadData;
}

void LoadData()
{
    playerData = DataService.instance.ReadGameData<PlayerData>(gameData.id);
}
```

Inventory.cs
```
IEnumerable<ItemData> itemData;

public Action<ItemData> ItemEquipped;
```

Equipment.cs
```
WeaponData weaponData;

public Action EquipmentChanged;

void Awake()
{
    inventory.ItemEquipped += Equip;
}

void Equip(ItemData itemData)
{
    if(itemData is WeaponData wd)
        weaponData = wd;
    EquipmentChanged?.Invoke();
}
```

Make DataService listen to all of the high-level objects!
