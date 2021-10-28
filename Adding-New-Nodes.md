# Defining the node

The nodes are defined in a header file with the name `nodedefinitions.h`.

Let's add a new node called **Mute Node** as an example. This node lets us mute (turn black) the selected color channels.

First, we add the new node type to the `enum NodeType`. This tells the program that this type of node now exists. We add the type as the last entry before `NODE_TYPE_MAX`, which marks the end of the enum and always has to be the last entry.

The enum now looks like this:

```
enum NodeType
{
    NODE_TYPE_CROP,
    NODE_TYPE_READ,
    NODE_TYPE_BLUR,
    NODE_TYPE_COLOR,
    NODE_TYPE_RESIZE,
    NODE_TYPE_ROTATE,
    NODE_TYPE_SHARPEN,
    NODE_TYPE_MERGE,
    NODE_TYPE_SHUFFLE,
    NODE_TYPE_PIXELATE,
    NODE_TYPE_SOLARIZE,
    NODE_TYPE_CONSTANT,
    NODE_TYPE_NOISE,
    NODE_TYPE_DIFFERENCE,
    NODE_TYPE_PREMULT,
    NODE_TYPE_UNPREMULT,
    NODE_TYPE_WRITE,
    NODE_TYPE_INVERT,
    NODE_TYPE_EDGE_DETECT,
    NODE_TYPE_DIRECTIONAL_BLUR,
    NODE_TYPE_CHANNEL_COPY,
    NODE_TYPE_RIVER_STYX,
    NODE_TYPE_CLAMP,
    NODE_TYPE_ERODE,
    NODE_TYPE_CHROMAKEY,
    NODE_TYPE_MUTE,
    NODE_TYPE_MAX
};
```

Next we have to choose the display name of the node in the `QMap<NodeType, QString> nodeStrings`. This maps the type we just created to a string that will be shown as the name of the node in the node graph, properties window and the menu.

The map holding the strings now looks like this (notice the Mute Node at the bottom):

```
const static QMap<NodeType, QString> nodeStrings =
{
    { NODE_TYPE_CROP, "Crop" },
    { NODE_TYPE_READ, "Read" },
    { NODE_TYPE_BLUR, "Blur" },
    { NODE_TYPE_COLOR, "Color" },
    { NODE_TYPE_RESIZE, "Resize" },
    { NODE_TYPE_ROTATE, "Rotate" },
    { NODE_TYPE_SHARPEN, "Sharpen" },
    { NODE_TYPE_MERGE, "Merge" },
    { NODE_TYPE_SHUFFLE, "Shuffle" },
    { NODE_TYPE_PIXELATE, "Pixelate" },
    { NODE_TYPE_SOLARIZE, "Solarize" },
    { NODE_TYPE_CONSTANT, "Constant" },
    { NODE_TYPE_NOISE, "Noise" },
    { NODE_TYPE_DIFFERENCE, "Difference Key" },
    { NODE_TYPE_PREMULT, "Premult" },
    { NODE_TYPE_UNPREMULT, "Unpremult" },
    { NODE_TYPE_WRITE, "Write" },
    { NODE_TYPE_INVERT, "Invert" },
    { NODE_TYPE_EDGE_DETECT, "Edge Detect" },
    { NODE_TYPE_DIRECTIONAL_BLUR, "Directional Blur" },
    { NODE_TYPE_CHANNEL_COPY, "Channel Copy" },
    { NODE_TYPE_RIVER_STYX, "River Styx" },
    { NODE_TYPE_CLAMP, "Clamp" },
    { NODE_TYPE_ERODE, "Erode" },
    { NODE_TYPE_CHROMAKEY, "Chroma Key" },
    { NODE_TYPE_MUTE, "Mute" }
};
```

Now, we can define the node. All information is held in a struct of the type `NodeInitProperties`.

The struct for this node looks like this:

```
const static NodeInitProperties muteNodeInitProperties =
{
    NODE_TYPE_MUTE,
    nodeStrings[NODE_TYPE_MUTE],
    NODE_CATEGORY_COLOR,
    { NODE_INPUT_TYPE_RGB_BACK },
    { NODE_OUTPUT_TYPE_RGB },
    {
        { UI_ELEMENT_TYPE_PROPERTIES_HEADING, nodeStrings[NODE_TYPE_MUTE] }
    },
    FRONT_INPUT_ALWAYS_CLEAR,
    BACK_INPUT_RENDER_UPSTREAM_OR_CLEAR,
    ALPHA_INPUT_ALWAYS_CLEAR,
    ALPHA_OUTPUT_RENDER_UPSTREAM_OR_CLEAR,
    OUTPUT_RENDER_UPSTREAM_OR_CLEAR,
    ":/shaders/noop_comp.spv",
    1
};
```

Let's look at it line by line.

***

`const static NodeInitProperties muteNodeInitProperties`

Defines the struct and gives it a name. This name will be referenced later.

***

`NODE_TYPE_MUTE`

The type we defined earlier.

***

`nodeStrings[NODE_TYPE_MUTE]`

Retrieves the display name we also defined above.

***

`NODE_CATEGORY_COLOR`

The category this node is part of. We want it to be part of the Color category, since it does something with color. The available categories are defined in the same header file and can be extended easily.

***

```
{ NODE_INPUT_TYPE_RGB_BACK },
{ NODE_OUTPUT_TYPE_RGB }
```

We define the inputs and outputs of the node. At the moment a node can have the following inputs:

* `NODE_INPUT_TYPE_NONE` - Node has no inputs
* `NODE_INPUT_TYPE_RGB_FRONT` - RGB Front input (think of it as foreground)
* `NODE_INPUT_TYPE_RGB_BACK` - RGB Back input (background)
* `NODE_INPUT_TYPE_ALPHA` - Alpha (or mask) input

The only available output type for now is `NODE_OUTPUT_TYPE_RGB`. 

Since we only need one RGB input for this node we have only defined `NODE_INPUT_TYPE_RGB_BACK`.

***

```
{ UI_ELEMENT_TYPE_PROPERTIES_HEADING, nodeStrings[NODE_TYPE_MUTE] },
{ UI_ELEMENT_TYPE_CHECKBOX, "Red,1," },
{ UI_ELEMENT_TYPE_CHECKBOX, "Green,1," },
{ UI_ELEMENT_TYPE_CHECKBOX, "Blue,1," }
```

This adds the UI elements that we want to use with this node in the properties window. Let's break it down below.

`{ UI_ELEMENT_TYPE_PROPERTIES_HEADING, nodeStrings[NODE_TYPE_MUTE] }`

Every node should have this. It defines the header with the node name that shows up in the properties window.

`{ UI_ELEMENT_TYPE_CHECKBOX, "Red,1," }`

Then we add three checkboxes that will let us turn color channels on and off. (TODO: Make list of available UI elements)

The string in the second field defines a name for the checkbox ("Red") and the number ("1") means the default state of the checkbox is checked.

***

```
FRONT_INPUT_ALWAYS_CLEAR,
BACK_INPUT_RENDER_UPSTREAM_OR_CLEAR,
ALPHA_INPUT_ALWAYS_CLEAR,
ALPHA_OUTPUT_RENDER_UPSTREAM_OR_CLEAR,
OUTPUT_RENDER_UPSTREAM_OR_CLEAR
```

These are the IO traits of the node that describe how it handles inputs and outputs. For a node with one input and one output these are the correct traits. (TODO: Describe how the traits work)

***

```
":/shaders/noop_comp.spv",
1
```

The file that contains the compiled shader code for this node. Since we don't have the shader code for this node yet, we use the NoOp shader, which is a placeholder and does nothing. Just so we can compile without errors.

The last line is the number of shader passes we need, in this case it is just one.

***

Lastly, at the bottom of the file, we add a new else if case for our new node type:

```
else if(t == NODE_TYPE_MUTE)
{
    return muteNodeInitProperties;
}
```

Now the program should compile and our node should show up in the menu. We still need to create the shader logic though...

# Creating a shader

Shaders for Cascade are written in GLSL and can be compiled to SPIR-V for Vulkan with GlslangValidator ([https://www.khronos.org/opengles/sdk/tools/Reference-Compiler/](https://www.khronos.org/opengles/sdk/tools/Reference-Compiler/). 

(TODO: Add tutorial on how to create a shader and compile it)

