# Defining The Node

All nodes are defined in a header file with the name `nodedefinitions.h`.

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

# Creating A Shader

Shaders for Cascade are written in GLSL and can be compiled to SPIR-V for Vulkan with GlslangValidator. Precompiled binaries of the tool can be downloaded from the [Khronos Group's Github](https://github.com/KhronosGroup/glslang/releases/tag/master-tot).

For this example I will be working on Windows 10, but the process is the same for Linux.

Note: Cascade exclusively uses compute shaders for all processing. Adapting an existing fragment shader is pretty simple though.

As a starting point we are using the NoOp shader. It contains the minimum viable code to get a working shader:

```
#version 430

layout (local_size_x = 16, local_size_y = 16) in;
layout (binding = 0, rgba32f) uniform readonly image2D inputImageBack;
layout (binding = 1, rgba32f) uniform readonly image2D inputImageFront;
layout (binding = 2, rgba32f) uniform image2D resultImage;

void main()
{   
    ivec2 pixelCoords = ivec2(gl_GlobalInvocationID.xy);

    vec4 rgba = imageLoad(inputImageBack, pixelCoords).rgba;  

    imageStore(resultImage, pixelCoords, rgba);
}
```

Let's look at it line by line again.

***

`#version 430`

The GLSL version to be used. You can just keep this as is.

***

`layout (local_size_x = 16, local_size_y = 16) in;`

The size of the patches of pixels the GPU processes. For more elaborate shaders this number can be optimized for speed but most of the time 16x16 is fine.

***

```
layout (binding = 0, rgba32f) uniform readonly image2D inputImageBack;
layout (binding = 1, rgba32f) uniform readonly image2D inputImageFront;
layout (binding = 2, rgba32f) uniform image2D resultImage;
```

This binds the input and output images that exist on the GPU to the compute pipeline. Meaning it gives the shader access to those images. The Front and Back image are read-only. We will only be using the Back and the Result image for this shader. The format of the images is also defined with `rgba32f`, as in Red, Green, Blue, Alpha with 32 bits float per channel.

***

`void main()`

The entry point for the execution of the shader.

***

`ivec2 pixelCoords = ivec2(gl_GlobalInvocationID.xy);`

Stores the current pixel position in a two-dimensional integer-vector named `pixelCoords`. This is just for convenience.

***

`vec4 rgba = imageLoad(inputImageBack, pixelCoords).rgba;`

Loads the RGBA components of the current pixel from `inputImageBack` into a vector named `rgba`.

***

`imageStore(resultImage, pixelCoords, rgba);`

Stores the pixel we just loaded in the result image at the current pixel location.

***

Earlier I said this shader does nothing. That is not exactly true. It copies the input to the output. You just won't see anything happening.

Now we see how we could do all kinds of image processing operations in this shader. But the problem is it's all hard-coded. For interaction with the GUI/user we need variables. 

On every update the CPU passes a settings buffer to the GPU. That is just a bunch of numbers that get pulled from the GUI logic and updated on every frame. Here we can store our variables. Let's add the buffer, containing three values, for our three checkboxes.

```
layout(set = 0, binding = 3) uniform InputBuffer
{
    layout(offset = 0) float red;
    layout(offset = 4) float green;
    layout(offset = 8) float blue;
} sb;
```
Line by line:

***

`layout(set = 0, binding = 3) uniform InputBuffer`

Defines the buffer and assigns it to the correct binding.

***

```
layout(offset = 0) float red;
layout(offset = 4) float green;
layout(offset = 8) float blue;
```

Our three variables. We are using floats here. The offset is the distance from the start of the buffer and makes sure the shader looks in the right place to find the correct value. Since our floats are 32 bits each, the values are spaced four bytes apart.

***

`} sb;`

We name the buffer, for later reference.

***

The values coming from the checkboxes are 1, if checked and 0, if not checked. So our logic could look like this:

`vec4 pixel = vec4(rgba.r * sb.red, rgba.g * sb.green, rgba.b * sb.blue, rgba.a);`

We take the red channel from the current pixel (`rgba.r`) and multiply it by the red value from the settings buffer (`sb.red`).

If the checkbox is not checked, the result is 0 (=black). If the checkbox is checked, the result is our original value multiplied by 1 (unchanged).

We do this for all channels, except Alpha, which just gets passed through.

Finally we have to make sure the pixel we just computed gets stored to the result image:

`imageStore(resultImage, pixelCoords, pixel);`

Here is the entire shader:

```
#version 430

layout (local_size_x = 16, local_size_y = 16) in;
layout (binding = 0, rgba32f) uniform readonly image2D inputImageBack;
layout (binding = 1, rgba32f) uniform readonly image2D inputImageFront;
layout (binding = 2, rgba32f) uniform image2D resultImage;

layout(set = 0, binding = 3) uniform InputBuffer
{
    layout(offset = 0) float red;
    layout(offset = 4) float green;
    layout(offset = 8) float blue;
} sb;

void main()
{   
    ivec2 pixelCoords = ivec2(gl_GlobalInvocationID.xy);

    vec4 rgba = imageLoad(inputImageBack, pixelCoords).rgba;  

    vec4 pixel = vec4(rgba.r * sb.red, rgba.g * sb.green, rgba.b * sb.blue, rgba.a);

    imageStore(resultImage, pixelCoords, pixel);
}
```

***

To compile the shader we can just copy the `glslangvalidator.exe` to the folder where our shader is and run 

`glslangValidator.exe -V mute.comp -o mute_comp.spv`

If all goes well we should have a binary file called `mute_comp.spv`.

To make it available to our program, in Qt Creator, expand the `resources.qrc` file under `Resources`, right-click on `shaders` and then `Add Existing Files...`

Don't forget to swap out the NoOp shader we used earlier in the file `nodedefinitions.h`, so that the line in `muteNodeInitProperties` looks like:

`":/shaders/mute_comp.spv"`

Now you should have a working Mute Node. Yey!