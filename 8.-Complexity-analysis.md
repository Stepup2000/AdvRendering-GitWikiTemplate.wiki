Complexity analysis
We can describe the performance of both Sobel and Laplacian edge detection shaders using Big-O notation by looking at how much work is done each frame.
Both shaders process the image in a fragment shader, meaning every pixel on the screen is handled individually. For an image with width W and height H, that’s W×H pixels per frame.

For each pixel, the shader samples a neighborhood using a k×k kernel. This means it reads k^2texture values per pixel to calculate the final edge result.
Because of this, the overall time complexity per frame can be written as:

O(W×H×k^2)

This shows that performance mainly depends on two things:
	Resolution (W×H)

Higher resolutions mean more pixels to process. If both width and height are doubled, the number of pixels becomes roughly four times larger, which directly increases frame time. 

	Kernel size (k^2)

A larger kernel means more texture samples per pixel. For example, a 3×3 kernel uses 9 samples, while a 7×7 kernel uses 49, which significantly increases the work done per pixel. 

Together, these factors multiply each other, which explains why both higher resolutions and larger kernels lead to lower FPS in the results. This means the complexity is multiplicative. The runtime scales linearly with the number of pixels and also linearly with the number of samples per pixel (kernel size squared). Because these factors multiply each other, increases in either resolution or kernel size have a combined effect on performance.

The measurements in the experiment match this fairly well. Increasing resolution consistently reduces FPS, and increasing kernel size also lowers performance across all resolutions. The fact that the performance curves look similar at each resolution also supports the idea that both shaders scale mainly based on pixel count and kernel size, as expected for a per-pixel post-processing effect.
