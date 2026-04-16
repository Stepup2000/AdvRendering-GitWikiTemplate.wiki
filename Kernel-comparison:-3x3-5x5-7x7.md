
<img width="1498" height="825" alt="image" src="https://github.com/user-attachments/assets/50d392e9-42b9-4648-ae00-e8295506b5dd" />


Increasing kernel size impacts Sobel and Laplacian differently. While both filters become slower with larger kernels, Sobel shows a steep performance drop (approximately halving in FPS with each increase), whereas Laplacian degrades much more gradually.

This is due to Sobel performing two convolutions and additional gradient computations per pixel, amplifying the cost of larger kernels. In contrast, Laplacian uses a single convolution and remains relatively efficient even at larger sizes. Notably, Sobel with a 3×3 kernel (~50 FPS) is still slower than Laplacian with a 7×7 kernel (~75 FPS), demonstrating that algorithmic complexity dominates over kernel size in this comparison.