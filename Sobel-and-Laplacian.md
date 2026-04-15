## Sobel operator

The Sobel operator is an edge detection technique that works by measuring how quickly image intensity changes in different directions. It does this by applying two small filters (kernels) to an image: one detects changes horizontally, and the other detects changes vertically (Gonzalez & Woods, 2018). By combining these two results, the shader can estimate the strength of edges at each pixel.

In practice, the Sobel shader samples the surrounding pixels in a 3×3 grid and calculates gradients along the x and y axes. These gradients represent how much the brightness changes in each direction. The final edge strength is then computed by combining these values, usually resulting in smoother and more continuous edges (Sobel, 1970).

Because the Sobel operator takes direction into account, it produces more stable and less noisy results compared to simpler methods (Gonzalez & Woods, 2018). This makes it especially useful in games for effects like object outlines, highlighting interactable elements, or stylized rendering such as toon shading. However, it is slightly more computationally expensive than simpler filters due to the multiple calculations involved.

## Laplacian operator

The Laplacian operator is another edge detection method, but instead of looking at directional changes, it focuses on how much a pixel differs from its surrounding pixels overall (Gonzalez & Woods, 2018). It uses a single filter to detect areas where the rate of change itself changes rapidly.

Like Sobel, the Laplacian shader also samples neighboring pixels in a small grid, typically 3×3. However, instead of separating horizontal and vertical gradients, it compares the center pixel directly to its neighbors. If the difference is large, the pixel is likely part of an edge.

This approach allows the Laplacian operator to detect edges in all directions equally, often producing sharper and more defined results. However, because it is very sensitive to small changes, it can also pick up noise and fine details that may not be desirable in a game setting (Gonzalez & Woods, 2018). This can make the output look harsher or more cluttered if not properly filtered or combined with other techniques.

Despite this, the Laplacian operator is useful in cases where fine detail and strong edge definition are important, or when a more aggressive visual style is desired.
