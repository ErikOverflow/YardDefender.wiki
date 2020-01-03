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

GameData.cs
```
int gameId;
string name;
bool newGamePlus;

public static Action DataChanged;
```

Player.cs
```
int level;
int experience;

public static Action DataChanged;

void Awake()
{
    GameData.DataChanged += LoadData();
}

void LoadData()
{
    DataService.
}
```

Make DataService listen to all of the high-level objects!
