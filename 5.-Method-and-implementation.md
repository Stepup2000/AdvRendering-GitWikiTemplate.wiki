## Method and implementation

In this paper, both Sobel and Laplacian edge detection shaders will be implemented and tested within a custom rendering engine based on OpenGL. The engine is built from a provided handout from a previous module “Rendering Engines” and extended to support post-processing effects, user interface controls, and performance logging.

The goal of the testing is to compare how Sobel and Laplacian behave under different kernel sizes and rendering resolutions, and how these changes affect both visual output and performance. 

Each shader will be tested using three kernel configurations: 3×3, 5×5, and 7×7. These variations are primarily used to evaluate how increasing the sampling range affects computational cost and overall rendering efficiency. While some minor observations will be made regarding visual differences, the main focus is on performance impact. In addition to this, the scene will be rendered at three different resolutions (400×300, 800×600, and 1600×1200) to measure how resolution scaling influences frame time and FPS under each shader and kernel configuration. 

To ensure consistent and repeatable results, the test scene will consist of a single rotating cube. The rotation will be reset at the start of each capture to maintain identical starting conditions across tests. Each configuration will run for over 100 frames, during which performance data such as frame time (delta time) and frames per second (FPS) will be recorded and exported to a CSV file for later analysis.

User interface buttons will be used to switch between shaders. kernel sizes and to start the capture. This allows for efficient testing without restarting the application and ensures consistent comparison between configurations.

Additionally, a baseline measurement will be recorded for each resolution without any edge detection applied. This provides a reference point to evaluate the performance change introduced by both Sobel and Laplacian shaders.

Overall, this setup allows for a structured comparison of visual quality and performance trade-offs between the two edge detection methods under varying levels of detail and rendering load.
