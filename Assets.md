Assets are single self contained json or raw files. The engine parses and reads these files to change blockscript behaviour. 
There are two main type of assets: .pas (Pegasus Asset Script) and raw (pure binary, any other file format). 

Currently the engine supports the following PAS asset types:

* Mesh - a graph that defines operators / generators that procedurally describe a mesh.
* Texture - a graph that defines operators / generators that procedurally describe a texture.
* Timeline - a set of nodes that describe a visual timeline composed of smaller blocks / tempo etc.
* Program - a set of a shader pipeline. It simply stores a reference to pixel / vertex / tesselation or compute shader.

Raw asset types:

* Blockscript (.bs) - a blockscript text file
* Shader (.cs,.vs,.ps,.tcs,.tes,.gs) - a programmable shader.
* ShaderHeader (.h) - a header file of a shader, use these as include files for shaders.
* BlockscriptHeader (.bsh) - a header file of a blockscript. Use this to include other blockscripts.


# Asset Library Widget

The asset library widget presents an easy way to explore / open / edit and organize assets. The demo has a root path in the file system, and this is ultimately used to open assets.

## Asset file filter
The *Assets* tab opens a file explorer that allows to browse the raw files. To open an asset, simply double click on the particular file and pegasus should open it with the corresponding widget. If the file is not supported by pegasus, nothing will occur.

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//assetByFile.png)

## Asset instance filter
The instances filter provides a view for all the assets that are currently loaded. By clicking on the *Instances* tab we will be able to visualize a set of filters that will help navigate assets.

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//assetByCategory.png)

The filter above is the "isntances by Categories". A category is what block currently owns such asset. As seen in this list, we can navigate which assets are owned by which block in the timeline. We can also jump to the owner block by right clicking the category and clicking "Highlight Block".

The next filter is the filter by type. As displayed below, this will sort the assets by their type. Notice that throughout these views we can also navigate the child assets by expanding the corresponding tree.

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//assetByType.png)

We have this way a full view of the dependency that each asset has with each other.

## New asset 
To create a new asset, click on the + sign, this will display the new asset wizard. Make sure to pick a file location to create such new asset. When clicked ok, the new asset should be automatically opened.

![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//assetlib1.png)
