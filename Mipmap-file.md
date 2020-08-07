|Offset|Size|Description|
|-|-|-|
|0x0|0x4|Width|
|0x4|0x4|height|
|0x8|till EOF|data|
Data is a block of 4 images in ARGB1555 format
* 1st has size of width x height
* 2nd has size of width / 2 x height / 2
* 3rd has size of width / 4 x height / 4
* 4th has size of width / 8 x height / 8


Files extensions can be .0, .32, .64 and further multiplies of 32. If there is only .0 file with a certain name the image is static, otherwise it's an animation