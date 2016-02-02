## Three shaders
* 1, polka dot: I also implement very simple anti-aliasing, you can switch this on or off by the checkbox on UI to see the difference.
* 2, noise: I made my own very simple algorithm to get the hint. I simply linear interpolation between some random value.
* 3, bump light: this only works correctly for the cube. Because the calculation of tangent should be consistent with the coordinate of synthetic bump pattern. I just want to get the idea, so I didn’t put effort to make the algorithm fit for all the case. I checked out the general algorithm based on texture coordination. But I was quite confused, because this method cannot even guarantee the normal, tangent and bitangent are orthogonal, I will discuss with you later.

## Using VBO
I also converted all the instant mode codes to VBO based code. The initial motivation is that I want to implement the bump light, so I need also to input the tangent of a vertex, I didn’t see that the instant mode can do this. And later, I figured that this is a good chance to make clear many of the basic things, like the variety of transform matrix, buffers and so on. Indeed, this took me quite a lot of time.

![](https://raw.githubusercontent.com/ziliwangmoe/procedural_texture_opengl/master/20160202130936.png)

Bumping procedural dot texture

![](https://raw.githubusercontent.com/ziliwangmoe/procedural_texture_opengl/master/20160202131012.png)

Noise procedural texture