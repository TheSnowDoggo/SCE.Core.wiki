### Intro
This page is designed to help get you started with using SCE.Core. An intermediate understanding of C# is assumed.

To get started, you need to first install SCE.

### GameHandler
The core of well SCE.Core is the **GameHandler** which in a nutshell just calls updates.

It stores **Scenes (IScene)** which receive an initial start call and then subsequent update calls and **Updates (IUpdate)** which only receive the update calls.

There are built in Scenes (such as the Display or InputHandler) but you can also make your own Scenes to receive calls by either inheriting **SceneBase** or implementing the **IScene** interface.

`internal class MyScene : SceneBase
    {
        public override void Start()
        {
            // Called once when the GameHandler starts
        }

        public override void Update()
        {
            // Called every frame
        }
    }`

You can then add your custom Scenes to the GameHandler and call the **GameHandler.Start()** function start the update thread.


