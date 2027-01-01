# Visual Studio Code Snippets

Custom code snippets for Visual Studio, created using [Snippet Generator](https://tools.unitycoder.com/VisualStudioSnippetsGenerator/).

```csharp
// dbl
Debug.Log("$end$");

// getc
GetComponent(<$end$>);

// sfpr
[SerializeField] private $end$;

// stco
StartCoroutine($end$());

// ston
public static $end$ Instance;

private void Awake()
{
    if (Instance != null)
    {
        Destroy(gameObject);
    }
    else
    {
        Instance = this;
    }
}

// stondd
public static $end$ Instance;

private void Awake()
{
    if (Instance != null)
    {
        Destroy(gameObject);
    }
    else
    {
        Instance = this;
	DontDestroyOnLoad(gameObject);
    }
}

// prie
private IEnumerator $end$()
{
    yield return new WaitForSeconds(waitTime);
}

// einit (Custom events)
private void OnEnable()
{
    EventBus.Subscribe<$end$>();
}

private void OnDisable()
{
    EventBus.Unsubscribe<>();
}

// epub (Custom events)
EventBus.Publish(new $end$());

// esub (Custom events)
EventBus.Subscribe<$end$>();

// euns (Custom events)
EventBus.Unsubscribe<$end$>();
```

## About Me

I go by MadChirpy and I'm a indie game developer and content creator. I stream on [Twitch](https://www.twitch.tv/madchirpy), post videos on [YouTube](https://www.youtube.com/@MadChirpy), and I'm currently working on a point-and-click adventure called [Shroud of Gloom](https://store.steampowered.com/app/3453420/Shroud_of_Gloom/).