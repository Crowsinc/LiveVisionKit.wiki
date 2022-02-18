**A lightweight de-noising filter built to lessen H.264 blocking artifacts.**

An H.264 encoder operates on a grid of 16x16 pixels called macroblocks. When the bitrate is insufficient, their boundaries become visible and a distracting grid pattern (blocking artifact) appears on your stream. IRL backpacks make use of variable bitrate encoding which allocates more 'bitrate' to more complex parts of the scene by pulling it out of low detail areas. This results in grid patterns often appearing in flat colored parts of the scene such as the sky. The adaptive de-blocker aims to make blocking artifacts less noticeable by smoothing out low detail parts of the stream, while avoiding all detailed areas.

  

 

