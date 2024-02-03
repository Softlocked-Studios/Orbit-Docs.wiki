# Map Display
`Map display` is a library that allows you to use Minecraft maps to display images.

**Maps have a resolution of 128x128 pixels.** (coordinates 0-127)


Note that the map display is also accessible through JavaLib, even though it is called specifically a MAP display.

## Creating a map display
A map display can be created using `mapdisplay.create()` function.

This is required to be called before using any other map display functions.

```c
mapdisplay.create();
```

## Drawing
There are several functions that allow you to draw on the map display.

### mapdisplay.poke
```c
void mapdisplay.poke(int x, int y, int color);
```

> Draws a single pixel on the map display.

### mapdisplay.rect
```c
void mapdisplay.rect(int x1, int y1, int x2, int y2, int color);
```

> Draws a rectangle on the map display with the top left corner at `(x1, y1)` and the bottom right corner at `(x2, y2)`.

### mapdisplay.line
```c
void mapdisplay.line(int x1, int y1, int x2, int y2, int color);
```
> Draws a line on the map display from `(x1, y1)` to `(x2, y2)`.

### mapdisplay.fill
```c
void mapdisplay.fill(int color);
```
> Fills the entire map display with the specified color.

## Rendering
After drawing on the map display, to show the changes on the map, you need to call the `mapdisplay.render()` function.

```c
void mapdisplay.render();
```

> Renders the map display to the client.

> Keep in mind that rendering the map display is slow as it requires sending a lot of data to the client. It is recommended to limit your FPS to 30 or less.

## Stopping
If you want to close the map display, you can use the `mapdisplay.stop()` function.

```c
void mapdisplay.stop();
```

> Stops the map display and removes the map from the client.

## Drawing from a URL
You can draw an image from a URL. This is done by using the `mapdisplay.fromUrl()` function.

```c
void mapdisplay.fromUrl(string url);
```
> Draws an image from the specified URL on the map display.

> Keep in mind that drawing an image from a URL is really slow as it requires downloading the image.

## Drawing from Base64
Besides drawing from a URL, you can also draw an image from a base64 string. This is useful if you want to transfer images asynchronously.

```c
void mapdisplay.fromBase64(string base64);
```

> Draws an image from the specified base64 string on the map display.

## Colors
The map display uses all Minecraft map colors to display images. Use the following table to find them.

Use the index as the color value in the draw functions.

| Index | RGB | Color |
| --- | --- | --- |
| 0 | 0, 0, 0 | Transparent |
| 1 | 0, 0, 0 | Transparent |
| 2 | 0, 0, 0 | Transparent |
| 3 | 0, 0, 0 | Transparent |
| 4 | 89, 125, 39 | ![](https://placehold.co/16x16/597d27/597d27.png) |
| 5 | 109, 153, 48 | ![](https://placehold.co/16x16/6d9930/6d9930.png) |
| 6 | 127, 178, 56 | ![](https://placehold.co/16x16/7fb238/7fb238.png) |
| 7 | 67, 94, 29 | ![](https://placehold.co/16x16/435e1d/435e1d.png) |
| 8 | 174, 164, 115 | ![](https://placehold.co/16x16/aea473/aea473.png) |
| 9 | 213, 201, 140 | ![](https://placehold.co/16x16/d5c98c/d5c98c.png) |
| 10 | 247, 233, 163 | ![](https://placehold.co/16x16/f7e9a3/f7e9a3.png) |
| 11 | 130, 123, 86 | ![](https://placehold.co/16x16/827b56/827b56.png) |
| 12 | 140, 140, 140 | ![](https://placehold.co/16x16/8c8c8c/8c8c8c.png) |
| 13 | 171, 171, 171 | ![](https://placehold.co/16x16/ababab/ababab.png) |
| 14 | 199, 199, 199 | ![](https://placehold.co/16x16/c7c7c7/c7c7c7.png) |
| 15 | 105, 105, 105 | ![](https://placehold.co/16x16/696969/696969.png) |
| 16 | 180, 0, 0 | ![](https://placehold.co/16x16/b40000/b40000.png) |
| 17 | 220, 0, 0 | ![](https://placehold.co/16x16/dc0000/dc0000.png) |
| 18 | 255, 0, 0 | ![](https://placehold.co/16x16/ff0000/ff0000.png) |
| 19 | 135, 0, 0 | ![](https://placehold.co/16x16/870000/870000.png) |
| 20 | 112, 112, 180 | ![](https://placehold.co/16x16/7070b4/7070b4.png) |
| 21 | 138, 138, 220 | ![](https://placehold.co/16x16/8a8adc/8a8adc.png) |
| 22 | 160, 160, 255 | ![](https://placehold.co/16x16/a0a0ff/a0a0ff.png) |
| 23 | 84, 84, 135 | ![](https://placehold.co/16x16/545487/545487.png) |
| 24 | 117, 117, 117 | ![](https://placehold.co/16x16/757575/757575.png) |
| 25 | 144, 144, 144 | ![](https://placehold.co/16x16/909090/909090.png) |
| 26 | 167, 167, 167 | ![](https://placehold.co/16x16/a7a7a7/a7a7a7.png) |
| 27 | 88, 88, 88 | ![](https://placehold.co/16x16/585858/585858.png) |
| 28 | 0, 87, 0 | ![](https://placehold.co/16x16/005700/005700.png) |
| 29 | 0, 106, 0 | ![](https://placehold.co/16x16/006a00/006a00.png) |
| 30 | 0, 124, 0 | ![](https://placehold.co/16x16/007c00/007c00.png) |
| 31 | 0, 65, 0 | ![](https://placehold.co/16x16/004100/004100.png) |
| 32 | 180, 180, 180 | ![](https://placehold.co/16x16/b4b4b4/b4b4b4.png) |
| 33 | 220, 220, 220 | ![](https://placehold.co/16x16/dcdcdc/dcdcdc.png) |
| 34 | 255, 255, 255 | ![](https://placehold.co/16x16/ffffff/ffffff.png) |
| 35 | 135, 135, 135 | ![](https://placehold.co/16x16/878787/878787.png) |
| 36 | 115, 118, 129 | ![](https://placehold.co/16x16/737681/737681.png) |
| 37 | 141, 144, 158 | ![](https://placehold.co/16x16/8d909e/8d909e.png) |
| 38 | 164, 168, 184 | ![](https://placehold.co/16x16/a4a8b8/a4a8b8.png) |
| 39 | 86, 88, 97 | ![](https://placehold.co/16x16/565861/565861.png) |
| 40 | 106, 76, 54 | ![](https://placehold.co/16x16/6a4c36/6a4c36.png) |
| 41 | 130, 94, 66 | ![](https://placehold.co/16x16/825e42/825e42.png) |
| 42 | 151, 109, 77 | ![](https://placehold.co/16x16/976d4d/976d4d.png) |
| 43 | 79, 57, 40 | ![](https://placehold.co/16x16/4f3928/4f3928.png) |
| 44 | 79, 79, 79 | ![](https://placehold.co/16x16/4f4f4f/4f4f4f.png) |
| 45 | 96, 96, 96 | ![](https://placehold.co/16x16/606060/606060.png) |
| 46 | 112, 112, 112 | ![](https://placehold.co/16x16/707070/707070.png) |
| 47 | 59, 59, 59 | ![](https://placehold.co/16x16/3b3b3b/3b3b3b.png) |
| 48 | 45, 45, 180 | ![](https://placehold.co/16x16/2d2db4/2d2db4.png) |
| 49 | 55, 55, 220 | ![](https://placehold.co/16x16/3737dc/3737dc.png) |
| 50 | 64, 64, 255 | ![](https://placehold.co/16x16/4040ff/4040ff.png) |
| 51 | 33, 33, 135 | ![](https://placehold.co/16x16/212187/212187.png) |
| 52 | 100, 84, 50 | ![](https://placehold.co/16x16/645432/645432.png) |
| 53 | 123, 102, 62 | ![](https://placehold.co/16x16/7b663e/7b663e.png) |
| 54 | 143, 119, 72 | ![](https://placehold.co/16x16/8f7748/8f7748.png) |
| 55 | 75, 63, 38 | ![](https://placehold.co/16x16/4b3f26/4b3f26.png) |
| 56 | 180, 177, 172 | ![](https://placehold.co/16x16/b4b1ac/b4b1ac.png) |
| 57 | 220, 217, 211 | ![](https://placehold.co/16x16/dcd9d3/dcd9d3.png) |
| 58 | 255, 252, 245 | ![](https://placehold.co/16x16/fffcf5/fffcf5.png) |
| 59 | 135, 133, 129 | ![](https://placehold.co/16x16/878581/878581.png) |
| 60 | 152, 89, 36 | ![](https://placehold.co/16x16/985924/985924.png) |
| 61 | 186, 109, 44 | ![](https://placehold.co/16x16/ba6d2c/ba6d2c.png) |
| 62 | 216, 127, 51 | ![](https://placehold.co/16x16/d87f33/d87f33.png) |
| 63 | 114, 67, 27 | ![](https://placehold.co/16x16/72431b/72431b.png) |
| 64 | 125, 53, 152 | ![](https://placehold.co/16x16/7d3598/7d3598.png) |
| 65 | 153, 65, 186 | ![](https://placehold.co/16x16/9941ba/9941ba.png) |
| 66 | 178, 76, 216 | ![](https://placehold.co/16x16/b24cd8/b24cd8.png) |
| 67 | 94, 40, 114 | ![](https://placehold.co/16x16/5e2872/5e2872.png) |
| 68 | 72, 108, 152 | ![](https://placehold.co/16x16/486c98/486c98.png) |
| 69 | 88, 132, 186 | ![](https://placehold.co/16x16/5884ba/5884ba.png) |
| 70 | 102, 153, 216 | ![](https://placehold.co/16x16/6699d8/6699d8.png) |
| 71 | 54, 81, 114 | ![](https://placehold.co/16x16/365172/365172.png) |
| 72 | 161, 161, 36 | ![](https://placehold.co/16x16/a1a124/a1a124.png) |
| 73 | 197, 197, 44 | ![](https://placehold.co/16x16/c5c52c/c5c52c.png) |
| 74 | 229, 229, 51 | ![](https://placehold.co/16x16/e5e533/e5e533.png) |
| 75 | 121, 121, 27 | ![](https://placehold.co/16x16/79791b/79791b.png) |
| 76 | 89, 144, 17 | ![](https://placehold.co/16x16/599011/599011.png) |
| 77 | 109, 176, 21 | ![](https://placehold.co/16x16/6db015/6db015.png) |
| 78 | 127, 204, 25 | ![](https://placehold.co/16x16/7fcc19/7fcc19.png) |
| 79 | 67, 108, 13 | ![](https://placehold.co/16x16/436c0d/436c0d.png) |
| 80 | 170, 89, 116 | ![](https://placehold.co/16x16/aa5974/aa5974.png) |
| 81 | 208, 109, 142 | ![](https://placehold.co/16x16/d06d8e/d06d8e.png) |
| 82 | 242, 127, 165 | ![](https://placehold.co/16x16/f27fa5/f27fa5.png) |
| 83 | 128, 67, 87 | ![](https://placehold.co/16x16/804357/804357.png) |
| 84 | 53, 53, 53 | ![](https://placehold.co/16x16/353535/353535.png) |
| 85 | 65, 65, 65 | ![](https://placehold.co/16x16/414141/414141.png) |
| 86 | 76, 76, 76 | ![](https://placehold.co/16x16/4c4c4c/4c4c4c.png) |
| 87 | 40, 40, 40 | ![](https://placehold.co/16x16/282828/282828.png) |
| 88 | 108, 108, 108 | ![](https://placehold.co/16x16/6c6c6c/6c6c6c.png) |
| 89 | 132, 132, 132 | ![](https://placehold.co/16x16/848484/848484.png) |
| 90 | 153, 153, 153 | ![](https://placehold.co/16x16/999999/999999.png) |
| 91 | 81, 81, 81 | ![](https://placehold.co/16x16/515151/515151.png) |
| 92 | 53, 89, 108 | ![](https://placehold.co/16x16/35596c/35596c.png) |
| 93 | 65, 109, 132 | ![](https://placehold.co/16x16/416d84/416d84.png) |
| 94 | 76, 127, 153 | ![](https://placehold.co/16x16/4c7f99/4c7f99.png) |
| 95 | 40, 67, 81 | ![](https://placehold.co/16x16/284351/284351.png) |
| 96 | 89, 44, 125 | ![](https://placehold.co/16x16/592c7d/592c7d.png) |
| 97 | 109, 54, 153 | ![](https://placehold.co/16x16/6d3699/6d3699.png) |
| 98 | 127, 63, 178 | ![](https://placehold.co/16x16/7f3fb2/7f3fb2.png) |
| 99 | 67, 33, 94 | ![](https://placehold.co/16x16/43215e/43215e.png) |
| 100 | 36, 53, 125 | ![](https://placehold.co/16x16/24357d/24357d.png) |
| 101 | 44, 65, 153 | ![](https://placehold.co/16x16/2c4199/2c4199.png) |
| 102 | 51, 76, 178 | ![](https://placehold.co/16x16/334cb2/334cb2.png) |
| 103 | 27, 40, 94 | ![](https://placehold.co/16x16/1b285e/1b285e.png) |
| 104 | 72, 53, 36 | ![](https://placehold.co/16x16/483524/483524.png) |
| 105 | 88, 65, 44 | ![](https://placehold.co/16x16/58412c/58412c.png) |
| 106 | 102, 76, 51 | ![](https://placehold.co/16x16/664c33/664c33.png) |
| 107 | 54, 40, 27 | ![](https://placehold.co/16x16/36281b/36281b.png) |
| 108 | 72, 89, 36 | ![](https://placehold.co/16x16/485924/485924.png) |
| 109 | 88, 109, 44 | ![](https://placehold.co/16x16/586d2c/586d2c.png) |
| 110 | 102, 127, 51 | ![](https://placehold.co/16x16/667f33/667f33.png) |
| 111 | 54, 67, 27 | ![](https://placehold.co/16x16/36431b/36431b.png) |
| 112 | 108, 36, 36 | ![](https://placehold.co/16x16/6c2424/6c2424.png) |
| 113 | 132, 44, 44 | ![](https://placehold.co/16x16/842c2c/842c2c.png) |
| 114 | 153, 51, 51 | ![](https://placehold.co/16x16/993333/993333.png) |
| 115 | 81, 27, 27 | ![](https://placehold.co/16x16/511b1b/511b1b.png) |
| 116 | 17, 17, 17 | ![](https://placehold.co/16x16/111111/111111.png) |
| 117 | 21, 21, 21 | ![](https://placehold.co/16x16/151515/151515.png) |
| 118 | 25, 25, 25 | ![](https://placehold.co/16x16/191919/191919.png) |
| 119 | 13, 13, 13 | ![](https://placehold.co/16x16/0d0d0d/0d0d0d.png) |
| 120 | 176, 168, 54 | ![](https://placehold.co/16x16/b0a836/b0a836.png) |
| 121 | 215, 205, 66 | ![](https://placehold.co/16x16/d7cd42/d7cd42.png) |
| 122 | 250, 238, 77 | ![](https://placehold.co/16x16/faee4d/faee4d.png) |
| 123 | 132, 126, 40 | ![](https://placehold.co/16x16/847e28/847e28.png) |
| 124 | 64, 154, 150 | ![](https://placehold.co/16x16/409a96/409a96.png) |
| 125 | 79, 188, 183 | ![](https://placehold.co/16x16/4fbcb7/4fbcb7.png) |
| 126 | 92, 219, 213 | ![](https://placehold.co/16x16/5cdbd5/5cdbd5.png) |
| 127 | 48, 115, 112 | ![](https://placehold.co/16x16/307370/307370.png) |
| 128 | 52, 90, 180 | ![](https://placehold.co/16x16/345ab4/345ab4.png) |
| 129 | 63, 110, 220 | ![](https://placehold.co/16x16/3f6edc/3f6edc.png) |
| 130 | 74, 128, 255 | ![](https://placehold.co/16x16/4a80ff/4a80ff.png) |
| 131 | 39, 67, 135 | ![](https://placehold.co/16x16/274387/274387.png) |
| 132 | 0, 153, 40 | ![](https://placehold.co/16x16/009928/009928.png) |
| 133 | 0, 187, 50 | ![](https://placehold.co/16x16/00bb32/00bb32.png) |
| 134 | 0, 217, 58 | ![](https://placehold.co/16x16/00d93a/00d93a.png) |
| 135 | 0, 114, 30 | ![](https://placehold.co/16x16/00721e/00721e.png) |
| 136 | 91, 60, 34 | ![](https://placehold.co/16x16/5b3c22/5b3c22.png) |
| 137 | 111, 74, 42 | ![](https://placehold.co/16x16/6f4a2a/6f4a2a.png) |
| 138 | 129, 86, 49 | ![](https://placehold.co/16x16/815631/815631.png) |
| 139 | 68, 45, 25 | ![](https://placehold.co/16x16/442d19/442d19.png) |
| 140 | 79, 1, 0 | ![](https://placehold.co/16x16/4f0100/4f0100.png) |
| 141 | 96, 1, 0 | ![](https://placehold.co/16x16/600100/600100.png) |
| 142 | 112, 2, 0 | ![](https://placehold.co/16x16/700200/700200.png) |
| 143 | 59, 1, 0 | ![](https://placehold.co/16x16/3b0100/3b0100.png) |
| 144 | 147, 124, 113 | ![](https://placehold.co/16x16/937c71/937c71.png) |
| 145 | 180, 152, 138 | ![](https://placehold.co/16x16/b4988a/b4988a.png) |
| 146 | 209, 177, 161 | ![](https://placehold.co/16x16/d1b1a1/d1b1a1.png) |
| 147 | 110, 93, 85 | ![](https://placehold.co/16x16/6e5d55/6e5d55.png) |
| 148 | 112, 57, 25 | ![](https://placehold.co/16x16/703919/703919.png) |
| 149 | 137, 70, 31 | ![](https://placehold.co/16x16/89461f/89461f.png) |
| 150 | 159, 82, 36 | ![](https://placehold.co/16x16/9f5224/9f5224.png) |
| 151 | 84, 43, 19 | ![](https://placehold.co/16x16/542b13/542b13.png) |
| 152 | 105, 61, 76 | ![](https://placehold.co/16x16/693d4c/693d4c.png) |
| 153 | 128, 75, 93 | ![](https://placehold.co/16x16/804b5d/804b5d.png) |
| 154 | 149, 87, 108 | ![](https://placehold.co/16x16/95576c/95576c.png) |
| 155 | 78, 46, 57 | ![](https://placehold.co/16x16/4e2e39/4e2e39.png) |
| 156 | 79, 76, 97 | ![](https://placehold.co/16x16/4f4c61/4f4c61.png) |
| 157 | 96, 93, 119 | ![](https://placehold.co/16x16/605d77/605d77.png) |
| 158 | 112, 108, 138 | ![](https://placehold.co/16x16/706c8a/706c8a.png) |
| 159 | 59, 57, 73 | ![](https://placehold.co/16x16/3b3949/3b3949.png) |
| 160 | 131, 93, 25 | ![](https://placehold.co/16x16/835d19/835d19.png) |
| 161 | 160, 114, 31 | ![](https://placehold.co/16x16/a0721f/a0721f.png) |
| 162 | 186, 133, 36 | ![](https://placehold.co/16x16/ba8524/ba8524.png) |
| 163 | 98, 70, 19 | ![](https://placehold.co/16x16/624613/624613.png) |
| 164 | 72, 82, 37 | ![](https://placehold.co/16x16/485225/485225.png) |
| 165 | 88, 100, 45 | ![](https://placehold.co/16x16/58642d/58642d.png) |
| 166 | 103, 117, 53 | ![](https://placehold.co/16x16/677535/677535.png) |
| 167 | 54, 61, 28 | ![](https://placehold.co/16x16/363d1c/363d1c.png) |
| 168 | 112, 54, 55 | ![](https://placehold.co/16x16/703637/703637.png) |
| 169 | 138, 66, 67 | ![](https://placehold.co/16x16/8a4243/8a4243.png) |
| 170 | 160, 77, 78 | ![](https://placehold.co/16x16/a04d4e/a04d4e.png) |
| 171 | 84, 40, 41 | ![](https://placehold.co/16x16/542829/542829.png) |
| 172 | 40, 28, 24 | ![](https://placehold.co/16x16/281c18/281c18.png) |
| 173 | 49, 35, 30 | ![](https://placehold.co/16x16/31231e/31231e.png) |
| 174 | 57, 41, 35 | ![](https://placehold.co/16x16/392923/392923.png) |
| 175 | 30, 21, 18 | ![](https://placehold.co/16x16/1e1512/1e1512.png) |
| 176 | 95, 75, 69 | ![](https://placehold.co/16x16/5f4b45/5f4b45.png) |
| 177 | 116, 92, 84 | ![](https://placehold.co/16x16/745c54/745c54.png) |
| 178 | 135, 107, 98 | ![](https://placehold.co/16x16/876b62/876b62.png) |
| 179 | 71, 56, 51 | ![](https://placehold.co/16x16/473833/473833.png) |
| 180 | 61, 64, 64 | ![](https://placehold.co/16x16/3d4040/3d4040.png) |
| 181 | 75, 79, 79 | ![](https://placehold.co/16x16/4b4f4f/4b4f4f.png) |
| 182 | 87, 92, 92 | ![](https://placehold.co/16x16/575c5c/575c5c.png) |
| 183 | 46, 48, 48 | ![](https://placehold.co/16x16/2e3030/2e3030.png) |
| 184 | 86, 51, 62 | ![](https://placehold.co/16x16/56333e/56333e.png) |
| 185 | 105, 62, 75 | ![](https://placehold.co/16x16/693e4b/693e4b.png) |
| 186 | 122, 73, 88 | ![](https://placehold.co/16x16/7a4958/7a4958.png) |
| 187 | 64, 38, 46 | ![](https://placehold.co/16x16/40262e/40262e.png) |
| 188 | 53, 43, 64 | ![](https://placehold.co/16x16/352b40/352b40.png) |
| 189 | 65, 53, 79 | ![](https://placehold.co/16x16/41354f/41354f.png) |
| 190 | 76, 62, 92 | ![](https://placehold.co/16x16/4c3e5c/4c3e5c.png) |
| 191 | 40, 32, 48 | ![](https://placehold.co/16x16/282030/282030.png) |
| 192 | 53, 35, 24 | ![](https://placehold.co/16x16/352318/352318.png) |
| 193 | 65, 43, 30 | ![](https://placehold.co/16x16/412b1e/412b1e.png) |
| 194 | 76, 50, 35 | ![](https://placehold.co/16x16/4c3223/4c3223.png) |
| 195 | 40, 26, 18 | ![](https://placehold.co/16x16/281a12/281a12.png) |
| 196 | 53, 57, 29 | ![](https://placehold.co/16x16/35391d/35391d.png) |
| 197 | 65, 70, 36 | ![](https://placehold.co/16x16/414624/414624.png) |
| 198 | 76, 82, 42 | ![](https://placehold.co/16x16/4c522a/4c522a.png) |
| 199 | 40, 43, 22 | ![](https://placehold.co/16x16/282b16/282b16.png) |
| 200 | 100, 42, 32 | ![](https://placehold.co/16x16/642a20/642a20.png) |
| 201 | 122, 51, 39 | ![](https://placehold.co/16x16/7a3327/7a3327.png) |
| 202 | 142, 60, 46 | ![](https://placehold.co/16x16/8e3c2e/8e3c2e.png) |
| 203 | 75, 31, 24 | ![](https://placehold.co/16x16/4b1f18/4b1f18.png) |
| 204 | 26, 15, 11 | ![](https://placehold.co/16x16/1a0f0b/1a0f0b.png) |
| 205 | 31, 18, 13 | ![](https://placehold.co/16x16/1f120d/1f120d.png) |
| 206 | 37, 22, 16 | ![](https://placehold.co/16x16/251610/251610.png) |
| 207 | 19, 11, 8 | ![](https://placehold.co/16x16/130b08/130b08.png) |
| 208 | 133, 33, 34 | ![](https://placehold.co/16x16/852122/852122.png) |
| 209 | 163, 41, 42 | ![](https://placehold.co/16x16/a3292a/a3292a.png) |
| 210 | 189, 48, 49 | ![](https://placehold.co/16x16/bd3031/bd3031.png) |
| 211 | 100, 25, 25 | ![](https://placehold.co/16x16/641919/641919.png) |
| 212 | 104, 44, 68 | ![](https://placehold.co/16x16/682c44/682c44.png) |
| 213 | 127, 54, 83 | ![](https://placehold.co/16x16/7f3653/7f3653.png) |
| 214 | 148, 63, 97 | ![](https://placehold.co/16x16/943f61/943f61.png) |
| 215 | 78, 33, 51 | ![](https://placehold.co/16x16/4e2133/4e2133.png) |
| 216 | 64, 17, 20 | ![](https://placehold.co/16x16/401114/401114.png) |
| 217 | 79, 21, 25 | ![](https://placehold.co/16x16/4f1519/4f1519.png) |
| 218 | 92, 25, 29 | ![](https://placehold.co/16x16/5c191d/5c191d.png) |
| 219 | 48, 13, 15 | ![](https://placehold.co/16x16/300d0f/300d0f.png) |
| 220 | 15, 88, 94 | ![](https://placehold.co/16x16/0f585e/0f585e.png) |
| 221 | 18, 108, 115 | ![](https://placehold.co/16x16/126c73/126c73.png) |
| 222 | 22, 126, 134 | ![](https://placehold.co/16x16/167e86/167e86.png) |
| 223 | 11, 66, 70 | ![](https://placehold.co/16x16/0b4246/0b4246.png) |
| 224 | 40, 100, 98 | ![](https://placehold.co/16x16/286462/286462.png) |
| 225 | 50, 122, 120 | ![](https://placehold.co/16x16/327a78/327a78.png) |
| 226 | 58, 142, 140 | ![](https://placehold.co/16x16/3a8e8c/3a8e8c.png) |
| 227 | 30, 75, 74 | ![](https://placehold.co/16x16/1e4b4a/1e4b4a.png) |
| 228 | 60, 31, 43 | ![](https://placehold.co/16x16/3c1f2b/3c1f2b.png) |
| 229 | 74, 37, 53 | ![](https://placehold.co/16x16/4a2535/4a2535.png) |
| 230 | 86, 44, 62 | ![](https://placehold.co/16x16/562c3e/562c3e.png) |
| 231 | 45, 23, 32 | ![](https://placehold.co/16x16/2d1720/2d1720.png) |
| 232 | 14, 127, 93 | ![](https://placehold.co/16x16/0e7f5d/0e7f5d.png) |
| 233 | 17, 155, 114 | ![](https://placehold.co/16x16/119b72/119b72.png) |
| 234 | 20, 180, 133 | ![](https://placehold.co/16x16/14b485/14b485.png) |
| 235 | 10, 95, 70 | ![](https://placehold.co/16x16/0a5f46/0a5f46.png) |
| 236 | 70, 70, 70 | ![](https://placehold.co/16x16/464646/464646.png) |
| 237 | 86, 86, 86 | ![](https://placehold.co/16x16/565656/565656.png) |
| 238 | 100, 100, 100 | ![](https://placehold.co/16x16/646464/646464.png) |
| 239 | 52, 52, 52 | ![](https://placehold.co/16x16/343434/343434.png) |
| 240 | 152, 123, 103 | ![](https://placehold.co/16x16/987b67/987b67.png) |
| 241 | 186, 150, 126 | ![](https://placehold.co/16x16/ba967e/ba967e.png) |
| 242 | 216, 175, 147 | ![](https://placehold.co/16x16/d8af93/d8af93.png) |
| 243 | 114, 92, 77 | ![](https://placehold.co/16x16/725c4d/725c4d.png) |
| 244 | 89, 117, 105 | ![](https://placehold.co/16x16/597569/597569.png) |
| 245 | 109, 144, 129 | ![](https://placehold.co/16x16/6d9081/6d9081.png) |
| 246 | 127, 167, 150 | ![](https://placehold.co/16x16/7fa796/7fa796.png) |
| 247 | 67, 88, 79 | ![](https://placehold.co/16x16/43584f/43584f.png) |
