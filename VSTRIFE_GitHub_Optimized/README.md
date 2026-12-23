# VSTRIFE — optimized web build

## Publish with GitHub Pages
1. Upload `index.html` to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Open the Pages URL GitHub displays.

## Performance changes
- Capped rendering to about 60 FPS to avoid wasting GPU work on high-refresh displays.
- Reduced device pixel ratio to lower GPU fill-rate cost.
- Disabled real-time shadows in the lobby and limited shadow maps in matches.
- Made the automatic optimizer monitor performance in the lobby too.
- Pauses scene updates while the browser tab is hidden.

This is still a browser-side prototype. Actual performance depends on the computer, browser, and GPU.
