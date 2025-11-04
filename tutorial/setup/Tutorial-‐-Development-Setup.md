To start developing a Boss, you should set up your development environment. While not required for actual development, this is the setup I use and recommend, including tools developed to support and speed up the process.

# IDE

For development, given that all development for Bosses is done with some XML and mostly Lua, I suggest using VSCode as your IDE. It's free and open source, and allows to add extensions. However, any IDE would work as long as you can use it comfortably.

## VSCode Extensions

Given the development scope, I recommend two extensions:

### - [XML Language Support](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) by Red Hat (XLS)  

Any XML-language extension could work instead, but this one seems to work well enough.  

### - [Lua Language Server](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) by sumneko (LLS)  

While any Lua extension could work, I strongly recommend this one specifically. It provides IntelliSense (code autocompletion, type hinting, annotations, etc) as well as links any definitions created to reuses, such that creating a function or variables will provide its definition to the autocomplete menu with accurate scope.

# Tools

These are additional things I suggest including or setting up to speed up and ease development.

## LLS: Bosses Helper Addon

If you choose to use VSCode with the LLS extension, there's a special tool specifically designed to help development on Bosses developed with Bosses Helper. The LLS extension provides a system to provide definition files. Through scripting and other manual work, I made a plugin to provide definition files for Lua Development.

### What the Addon contains

The addon provides many definition files, which will be then included through IntelliSense. These definition files include:

- Much of the Vanilla Celeste C# API
- Almost all of the Bosses Helper C# API
- Lua Helper Functions and global variables

Each of these C# APIs includes the following:

- Classes
- Static and Instance Fields
- Static and Instance Methods
- Constructors
- Full Namespace structure

All fields, method return values and method parameters have been provided with type hints as well, including if the types required are those that come from the C# APIs. This makes it much easier to know if the value being given to a function is accurate or if a method can be accessed from a given scope.

One note to make is that while NLua (the C# library that interprets and runs the Lua files for Celeste) allows it, the addon only includes static fields and methods within their static scope.

To separate the instance and static parts of a class, one "class" for each is provided, where applicable. They are both named the same, except the "static part"'s class starts with `c__`, like `CutsceneEntity` and `c__CutsceneEntity`, where `CutsceneEntity` has the `EndCutscene` instance method, but `c__` has the `CameraTo` static method. A given class's constructor will be part of its static class structure, if a constructor is provided.

### Adding the Addon to your Development Environment

1. Open your Mod's folder in VSCode, or wherever you plan on developing your Lua files.
2. Once LLS is installed into VSCode, open the command pallette.
    - `View` -> `Command Pallette...`
    - `Ctrl + Shift + P`
    - Click the top search bar, then input a `>`.
3. Select the `Lua: Open Addon Manager ...` command.
    ![Command Pallette](tutorial/setup/Setup_Command.png)
4. With the Addon Manager open, search for `Celeste - Dav's Bosses Helper: Lua Addon`.
5. Click `Enable`.
    ![LLS Addon Manager](tutorial/setup/Setup_Addon.png)

The addon will now be enabled for the workspace folder that was open. It will also create a `.vscode` folder with a `settings.json` file in the folder open/selected. This is what tells VSCode to enable specific addons for a given workspace, which in this case is what will provide the addon's utility to your development environment.

Alternatively, you could download the addon directly [from its source repository](https://github.com/TheDavSmasher/bosses-helper-addon) and enable it following the [LLS tutorial for addons](https://luals.github.io/wiki/addons).

### Using the Addon

Once the addon is enabled for your workspace, any global that comes from the helper can be used, and its fields and methods will be provided when attempting to autocomplete. The same thing goes for the helper methods (whether called with `helpers.` or not).

Another thing that is useful to do is annotate mod imports to know what is being included. This is useful to create variables that shorthand static fields or methods without having to directly provide the entire namespace of the class each time.

Example:
![Giving a require a module annotation](tutorial/setup/Setup_Module.png)

It can also be useful to annotate methods created for reuse to use them closer to how coding it in C# would look like.

### Improving the Addon

If you believe the addon doesn't contain all the definitions it could, or if it includes wrong information, please reach out to me over Discord ([davdualmain](https://discord.com/users/767063235110633512) or through the [Celeste Discord server](https://discord.com/invite/celeste)) with your suggestions or ideas.

Alternatively, you could submit a PR or issue to the [addon's source repository](https://github.com/TheDavSmasher/bosses-helper-addon) with your additions if you desire.
