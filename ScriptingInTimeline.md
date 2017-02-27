# Introduction
Timeline scripting is the essential way of producing and driving demos in Pegasus. Pegasus utilizes blockscript as its core scripting language, which is developed inhouse (all its source included).
To learn about blockscript, check the blockscript guide: [BlockScript](https://github.com/PegasusEngine/Pegasus/wiki/BlockScript)

There are 2 types of script entry points:

* Master Blockscript
* Block Blockscript

We will revise what these mean.

# Callbacks
The following callbacks are provided inside blockscript:

```C
int Timeline_Update(beat : float)
{
}

int Timeline_Render(beat: float)
{
}
```

Timeline_Update is called once per frame, before rendering, for the entire demo once the timeline establishes a tick.
Timeline_Render is called for every viewport / window opened in the editor.

It's important to understand that state change in the Timeline_Render call is discouraged, make sure all state / offscreen rendering (such as a compute pass that produces some mesh) is done in Timeline_Update.

All the rest of rendering must be done in Timeline_Render (explicitly utilizing buffers etc).

beat contains the current beat. Use this value to procedural generate anything you need.

# The global scope
The global scope is and should be utilized for creation of render targets / resources or anything of such matter. For example the following snippet creates a render target:

```C
tmpConfig = RenderTargetConfig(500, 50, FORMAT_RGBA_8_UNORM);
tempTarget1 = CreateRenderTarget( tmpConfig );

int Timeline_Render(beat: float)
{
    SetRenderTarget(tempTarget1);
    DoSomeRendering();
}
```

# Attaching scripts to Blocks
To attach a new script in a block, click on the block area at the end of a block in the timeline:

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//newblockscript.png)

To remove the script click again and hit remove. To open a script, simply double click the block and this will open the code editor.

# Attaching the Master script
The master script is that one that always runs its callbacks. Blocks only run the callback when the cursor of the timeline is scrolling on it. The order of the callbacks goes like this

* Timeline global scope runs once if it has never ran (loading occurs here)
* Every single block's global scope is run once if it has never ran
* Update is called for the timeline
* Update is called for every block in the cursor
* Render is called for the timeline
* Render is called for every block in the cursor.

To attach a new master blockscript, click on the master blockscript button in the timeline:

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//newmasterblock.png)

To remove or edit an attached blockscript, click on the active blockscript icon (the green light):

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//removemasterblock.png)

# Properties from blockscript
We love properties! To create a new property on the block or in the timeline, use the extern keyword provided in BlockScript in a masterscript or a blockscript, in the global scope:

```C
@(EditorType=EDITOR_TYPE_COLOR)
extern PropertyA = float3(1.0,0.0,0.0);
@(EditorType=EDITOR_TYPE_CHECKBOX)
extern SomeBar = 0;
```

Once you compile the script you should see the properties alive:

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//objectProps.png)

For now, the only annotations supported are EDITOR_TYPE_COLOR and EDITOR_TYPE_CHECKBOX.

# Sharing Resources
As you can see, every block is completely isolated from other blocks from the perspective of memory. In Pegasus, we offer a mechanism to be able to access a global resource from any block. For example, a frame buffer declared globally.

To do this first, in the Pegasus master script, declare and register the mentioned resource as follows:
```C
tmpConfig = RenderTargetConfig(500, 50, FORMAT_RGBA_8_UNORM);
tempTarget1 = CreateRenderTarget( tmpConfig );
GlobalRegisterRenderTarget("temp1", tempTarget1);
```

In any blockscript, in the global scope, we proceed to now extract the resource in the global scope as follows:
```C
tmpRenderTarget = GlobalFindRenderTarget("temp1");
```

If the render target is not found, there will be an error in the console. Pegasus also will handle initialization dependencies. For example if the master script is recompiled, only those blocks dependent on the global targets will get reinitialized.

