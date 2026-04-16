
<img width="1498" height="825" alt="image" src="https://github.com/user-attachments/assets/50d392e9-42b9-4648-ae00-e8295506b5dd" />


Increasing kernel size impacts Sobel and Laplacian differently. While both filters become slower with larger kernels, Sobel shows a steep performance drop (approximately halving in FPS with each increase), whereas Laplacian degrades much more gradually.

This happens because Sobel does more work per pixel. It applies two separate filters—one for horizontal edges and one for vertical edges—and then combines them to calculate the final gradient. As the kernel size increases, each of these steps becomes more expensive, so the total cost rises quickly.

Laplacian is simpler in comparison. It only applies a single filter, so even with larger kernels, the amount of extra computation stays relatively low and the filter remains more efficient.