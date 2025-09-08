# This list features all the information for making attachments.

## Attachment Modeling.
Let's say that you want to make a a Grip, Or a stock.
Well how would you make it go on the Gun?
You should make a cube in Blockbench, And then group it. For this example, We will be making a Grip. Name the group "_ca_grip" inside the model file of the grip you want to make. As a side note:``
"ca" refers to the Attachment's connector point. "cb" refers to the connector point of the thing that it'll attach to.``
Place the Group of the connector point of the grip in this case in a spot where it would make sense, For example. The middle of the Grip's model.

## Pip Scopes. 
Pip Scopes are a way of making Scope attachments with a "Picture in Picture" reticle.
This will mostly talk about how you can make a pip scope attachment, The most basic part of it.

1. Make a cube, It should be even in width and height, the depth of the cube isn't important, It can be any value.
2. Make a Reticle texture, There's 2 variants of this. A Iris version, And a default one. The difference being that Iris can't use transparency. And the default one can. The iris version should be the same name except for "iris" with an underscore before it at the end of the file before the file extension (.png)
3. Next add the lines to get it to work in the Gun/Attachment (Both work), That being:
    `aimingZoom:` `Example: aimingZoom: 0.6,` 
    This is used for the general aiming zoom. This is how much the camera itself zooms in. a higher value means more zoom. 

    `pipScopeZoom:` `Example: pipScopeZoom: 0.9,`

    Used for the Zooming of the PIP scope, a higher value means more zoom.

    `bobbingOnAim:` `Example: bobbingOnAim: 0.1,`

    How much the aiming moves when walking, Reducing it from 1 is recommended.

    `reticleOverlay:` `Example: reticleOverlay: "textures/gui/your_sample_reticle.png",`

    The Reticle texture used for the scope, Takes a file path, see example above to know what it should look like in the file.

    `scopeOverlay:` `Example: scopeOverlay: "textures/gui/your_sample_scope.png",`

    The texture that gets used if PIP scopes have been turned off. A static texture overlay, Similar to the scopes of Halo CE for example.
### (This is highly unfinished, Info may be inaccurate. - Resonance.)
