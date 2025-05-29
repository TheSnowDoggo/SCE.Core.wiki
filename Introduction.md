## Intro
This page is designed to help get you started with using SCE.Core. An intermediate understanding of C# is assumed.

To get started, you need to first install SCE.

You can run the following command in the Package Manager Console to install the latest NuGet package
```
dotnet add package SCECore
```
[Click  here](https://learn.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio) for more information on installing NuGet packages.

## GameHandler
The core of well SCE.Core is the **GameHandler** which in a nutshell just calls updates.

It stores **Scenes (IScene)** which receive an initial start call and then subsequent update calls and **Updates (IUpdate)** which only receive the update calls.

There are built in Scenes (such as the Display or InputHandler) but you can also make your own Scenes to receive calls by either inheriting **SceneBase** or implementing the **IScene** interface.

```
internal class MyScene : SceneBase
{
    public override void Start()
    {
        // Called once when the GameHandler starts
    }

    public override void Update()
    {
        // Called every frame
    }
}
```

You can then add your custom Scenes to the GameHandler and call the **GameHandler.Start()** function start the update thread.

```
MyScene myScene = new();

GameHandler.Scenes.Add(myScene);

GameHandler.Start();
```
## Display
The Display is a Singleton Scene used for rendering.

You can get the Display using **Display.Instance.** and as the Display is a Scene you can add it to the GameHandler to receive updates and start rendering.
```
GameHandler.Scenes.Add(Display.Instance);
```

If you run your program now, you won't see anything as we havn't added anything to render and the Display defaults to black.

This line sets the base color of the Display to Cyan
```
Display.Instance.BasePixel = new(SCEColor.Cyan);
```

### TextBoxUI
Textboxes are useful for displaying text.

This code creates a 20 wide 1 high textbox.
```
TextBoxUI tb = new(20, 1)
{
    Text = "Hello, world!",
    Anchor = Anchor.Center | Anchor.Middle,
};
```
Anchors are used to anchor UI elements to parts of the Display.
By default anchors are Top Left and you can combine anchors using the bitwise OR operator.

To render the text box, you need to add it to the Display.
```
Display.Instance.Renderables.Add(tb);
```

Your code should produce this:
![Screenshot 2025-05-28 224034](https://github.com/user-attachments/assets/b9072e3d-bf19-4af5-b609-780a3dbaf567)
