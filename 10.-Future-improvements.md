## Future improvements
One improvement would be to expand the shader implementations themselves. The current Sobel and Laplacian shaders could be optimized or extended. For example, Sobel could be implemented using a separable filter approach, reducing the number of texture samples. Laplacian could also be combined with a small blur (Gaussian pre-filter) to reduce noise and produce cleaner edges, especially at higher resolutions.

The experiment could also be improved by testing on more complex scenes. Using a single rotating cube makes results consistent, but it does not fully represent real game workloads. Adding scenes with multiple objects, different lighting conditions, and varying levels of detail would make the results more realistic and applicable to actual game development.

In addition, testing could be extended by including more kernel sizes and filter variations, or even comparing against other edge detection methods such as Prewitt or Canny-based approximations in shaders. This would provide a broader comparison of performance versus visual quality.

Finally, a useful improvement would be to include hardware and GPU profiling tools (such as OpenGL debug tools or GPU timers). This would give more precise insight into where the performance cost comes from, such as texture sampling, memory bandwidth, or shader instruction count.
