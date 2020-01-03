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

public static Action DataChanged;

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
    GameData.DataChanged += LoadData();
}

void LoadData()
{
    playerData = DataService.instance.ReadGameData<PlayerData>(gameData.id);
}
```

Make DataService listen to all of the high-level objects!
