# Introduction
The timeline provides a visual representation of the frame. Each timeline is a set of lanes, with a Beats Per Minute tempo.
Below is the representation of the timeline Widget:

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//timeline.png)

# Time in Pegasus
Time in pegasus is measured in Beats. The rate of Beats Per Minute determines how fast a demo will go.
Right now, every Beat represents 128 Ticks. A tick is a single call to Render().

# Timeline
The timeline asset is hard coded to an asset, which is Imported\Timeline\mainTimeline.pas for now. In the future we will add support for multiple timelines.
The timeline properties can be edited by clicking anywhere in the blank timeline, and proceed to edit them.
For further information on how to add properties in the timeline make sure to read [Scripting in the timeline.](ScriptingInTimeline)

# Lanes
Lanes represent the order of rendering. In pegasus, dont think them like your typical timeline layers, think of them as render ordering, starting from the lane on top. In the following example, the timeline cursor is on Beat 13:2.1, and according to the lane order, "Test", then "Test2" then "BlockSegment" will get executed in such order.
![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//timelineBeatExample.png)

# Blocks
Blocks are specific pieces of timeline that perform a rendering operation. You can render geometry / do a post effect / access a render buffers all from the timeline. You dont have to render to the main render frame, you could do say, a shadow pass in a block. Its up to the demo writer to figure out how it will be done.

## Creating blocks
There are many types of blocks, to create blocks, access the create block menu button. It will create a block in the current timeline's position. Clicking on this button will display all the block types available.

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//creatingBlock.png)

The default type of block is called "Block". The only way to get this block working is by attaching a blockscript with the corresponding code to perform rendering.

The other type of blocks are system defined, and perform computation that will vary depending on the block's implementation. 

To delete blocks, simply select the blocks desired to be deleted and press "Del" key or the XB button.

## Block properties
To access block properties, click on a block in the timeline, then you will get access to the property grid on the right side panel.

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//selectingBlock.png)
