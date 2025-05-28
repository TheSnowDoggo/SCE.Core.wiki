### Intro
This page is designed to help get you started with using SCE.Core. An intermediate understanding of C# is assumed.

### GameHandler
The core of well SCE.Core is the **GameHandler** which in a nutshell just calls updates.

It stores **Scenes (IScene)** which receive an initial start call and then subsequent update calls and **Updates (IUpdate)** which only receive the update calls.

There are built in Scenes (such as the Display or InputHandler) but you can also make your own Scenes to receive calls by either inheriting **SceneBase** or implementing the **IScene** interface.

![Screenshot 2025-05-28 205359](https://github.com/user-attachments/assets/15c9dcf0-c506-4474-b279-7d04f69b1b5f)

To start GameHandler you simply call the **GameHandler.Start()** function.

![Screenshot 2025-05-28 204855](https://github.com/user-attachments/assets/c55a9515-ab82-4b77-a650-5e6e2d9618f2)
