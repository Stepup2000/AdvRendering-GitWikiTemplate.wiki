## Edge detection
Edge detection is a technique used in image processing to identify areas in an image where there is a sharp change in brightness or color. These changes usually represent the boundaries of objects, surface details, or important features within a scene (Gonzalez & Woods, 2018). In games, edge detection helps highlight the structure of objects, making scenes easier to read visually or enabling specific visual styles.

Instead of processing full textures or complex geometry, edge detection focuses only on where significant changes occur. This makes it useful for effects like outlining objects, enhancing contrast, or creating stylized visuals such as toon shading (Akenine-Möller et al., 2018). By detecting edges, developers can emphasize important elements in a scene without adding extra geometry or models.

## Shaders in games
Shaders are small programs that run on the GPU and control how things are rendered on the screen. In games, they are used to calculate things like color, lighting, shadows, and special effects in real time (Akenine-Möller et al., 2018). Because they run on the GPU, shaders are highly efficient and can process many pixels at once.

For edge detection, a specific type called a fragment shader is typically used. This shader processes each pixel on the screen and can sample neighboring pixels to detect differences in color or brightness (Rost et al., 2014). By comparing these values, the shader determines whether a pixel is part of an edge and adjusts its color accordingly.

This approach allows edge detection effects, such as Sobel and Laplacian filters, to be applied in real time during gameplay. As a result, games can achieve advanced visual effects without significantly impacting performance (Akenine-Möller et al., 2018).
