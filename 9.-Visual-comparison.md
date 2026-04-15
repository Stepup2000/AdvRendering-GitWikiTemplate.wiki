## Visual comparison
When comparing the visual output of both methods, Sobel clearly produces more readable and immediate edge results than Laplacian. Even at a 3×3 kernel, Sobel gives strong, continuous outlines that are easy to see and work well in real time. Laplacian at 3×3, on the other hand, is much weaker, a lot of edges are barely visible or feel incomplete, which makes it less useful on its own for clear in-game visuals. When increasing the Laplacian kernel size to 7×7, the edges become much more noticeable and start to look usable, but they still tend to feel a bit sharper and noisier compared to Sobel.

From a performance and complexity point of view, Laplacian is generally lighter. Even at 7×7, it still ends up being less expensive than Sobel at 3×3, which shows that Sobel has more cost per pixel due to combining directional gradients. This makes Laplacian more attractive when raw performance or higher FPS is the priority, especially if you can afford slightly weaker or noisier edge output.

Sobel, on the other hand, costs more but gives better results right away. You don’t really need to increase its kernel size to get usable edges, since even 3×3 already looks clean and stable. That makes it more consistent for real-time applications where visual clarity matters more than squeezing out extra FPS.

Overall, Laplacian can be more efficient and scales better in terms of raw cost, but it needs larger kernels to become visually solid. Sobel is more expensive, but gives better-looking and more reliable edges at smaller configurations, which makes it the more practical choice when visual quality is the main goal.


Base scene
<img width="863" height="619" alt="image" src="https://github.com/user-attachments/assets/3faf6d7a-9cdc-4e57-989a-14b07efc82d1" />

Sobel 3x3
<img width="863" height="619" alt="image" src="https://github.com/user-attachments/assets/2ab4971d-0a93-44f4-9f71-2a43c644ec42" />

Sobel 5x5
<img width="863" height="619" alt="image" src="https://github.com/user-attachments/assets/f62bab60-b06c-427c-948f-0d4215224bb0" />

Sobel 7x7
<img width="863" height="619" alt="image" src="https://github.com/user-attachments/assets/e1d88722-86b9-471c-b213-76ba46e7941c" />

Laplacian 3x3
<img width="863" height="606" alt="image" src="https://github.com/user-attachments/assets/60ca72da-c896-48ad-a27c-68847e5bcb04" />

Laplacian 5x5
<img width="863" height="619" alt="image" src="https://github.com/user-attachments/assets/f659f3d5-9d47-4e91-beb8-588ff377c6bc" />

Laplacian 7x7
<img width="863" height="613" alt="image" src="https://github.com/user-attachments/assets/f20a53a2-4cdf-433c-aa8c-d1c57f4ac68c" />

