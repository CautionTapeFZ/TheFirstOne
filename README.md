# Survive

A desktop browser prototype of the Survive vertical slice. It uses a real-time WebGL 3D arena powered by Three.js, with vanilla HTML, CSS, and JavaScript around it. No build step is required.

## Run

Run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000` in a desktop browser. The 3D scene imports Three.js from jsDelivr, so the browser needs an internet connection on first load.

## Controls

- Select a card in Build Menu, then click a clear spot inside your green base boundary.
- `Esc` cancels structure placement; `B` scrolls to the build menu.
- `W`, `A`, `S`, `D` move your player through the 3D arena.
- Drag the 3D arena to orbit the camera; scroll to zoom.
- `E` or click near a rival loot cache to attempt a theft. Stay close until the interaction completes.
- Repair spends $150 to restore base integrity and player health.

You begin with $0 and no structures. Loot Road starts with random cash bundles and free structure pickups, then replenishes with random drops during preparation. Walk over a drop to collect it; cash pickups add to your wallet and structure pickups give you one free placement. The prototype also includes a five-minute preparation phase, a short disaster phase, income structures, defensive structures, rival bases, theft, repair, and round resets. Multiplayer networking and server-authoritative state are not implemented in this browser slice.
