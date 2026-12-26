# Virtual FIU

[Explore the Modesto A. Maidique Campus](https://emonte02.github.io/virtual-fiu/) in a WebGL 2 browser.

Choose from 156 destinations, including six parking garages. Select **Walk** to explore on foot. Drag to look around and use WASD, arrow keys or the on-screen controls to move. Hold Shift to run. Press H to hide or restore controls.

- From **Walk**, select **Aerial** for a bird’s-eye view. Click the **LiDAR** reading to toggle terrain contours.
- Select **Dusk** to change the lighting.

## Free Flight

Virtual FIU opens in **Free Flight** facing Green Library. Fly through walls, above roofs, below terrain or beyond campus. The height display measures metres above the local terrain. Select **Walk** to return to the last walking position.

- Use **W/S** to fly forward or back and **A/D** to turn. The arrow keys work too. On touch screens, drag vertically to fly and sideways to turn. Release to hover.
- Hold **Space** or **E** to climb and **Shift** or **Q** to descend. On screen, hold **Up** or **Down**.
- Right-drag to look around, or turn on **Look** and drag. Use **Slow** for close inspection at one metre per second.
- Press **C** to switch between forward and top-down views. Press **H** for the full campus and again to return. Moving from the overview starts flight there.
- Choose a landmark to move to its starting viewpoint and continue flying.

## Offline use

[Download the standalone HTML](https://github.com/emonte02/virtual-fiu/raw/refs/heads/main/Virtual-FIU.html) and open it locally. The campus model, textures and controls are embedded in the file.

This repository distributes the playable build. The model is an illustrative reconstruction, and routes and elevations may differ from campus conditions. For official campus information, visit [FIU](https://www.fiu.edu/).

## Releases

This repository distributes two builds from the same source. The explorer runs on Pages and [Roary’s Class Dash](https://github.com/emonte02/roary-class-dash) consumes the compiled campus package.

On a new publishing checkout, sign in with `gh auth login` using an account that can run Class Dash workflows and run `git config --local core.hooksPath .githooks` once. Use command-line Git with reflogs enabled, Node 24 and a source checkout with dependencies installed in `../virtual-fiu`. Set `VIRTUAL_FIU_SOURCE` for a different source directory.

After verifying the source build, replace and stage `Virtual-FIU.html`, then commit and push to `main` as usual. The pre-commit hook rebuilds the explorer, checks it against the staged file and stages the matching `campus.tgz` and checksums. Use a regular commit without a filename so it includes all three files.

GitHub Actions verifies the checksums before publishing the explorer and [release metadata](https://emonte02.github.io/virtual-fiu/campus.json). After a successful push that changes `campus.tgz` on `origin/main`, the local reference-transaction hook triggers Class Dash’s test and deployment workflow. There is no periodic check.

Pushes from the GitHub web UI or a checkout without the hooks skip the trigger. To retry or sync those changes, run `gh workflow run pages.yml --repo emonte02/roary-class-dash --ref main -f sync_campus=true`.
