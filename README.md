# Deadwood Township

A browser-based 2D zombie survival game with a top-down, isometric view. Set in an abandoned coastal town in the United States after a pandemic, the game focuses on exploring and surviving in a hostile world.

## About the game

Explore neighborhoods, streets, and dangerous secured areas to search for food, weapons, and vehicles. Every sound you make can attract nearby zombies, so plan movement and combat carefully as you try to survive through the day and night.

Deadwood Township is an independently created project inspired by the top-down survival genre. It is not affiliated with or endorsed by Project Zomboid or its creators.

## Technology

- **Platform and languages:** A self-contained HTML file using HTML5 and CSS3, with TypeScript bundled as JavaScript (ES6+) for the browser. No installation or server is required.
- **Rendering:** HTML Canvas 2D with a custom isometric renderer (`IsoRenderer`), including day/night lighting, dynamic shadows, and roof/visibility handling.
- **Graphics:** Procedurally drawn sprite atlas for characters, zombies, vehicles, interiors, and vegetation, generated with canvas APIs rather than separate image files.
- **UI:** React and ReactDOM with Tailwind CSS v4.
- **Audio:** Web Audio API for synthesized game sounds, including weapons, footsteps, vehicles, and doors.
- **Save data:** Browser `localStorage` for progress, player position, inventory, vehicles, and world state.

## Play

Open [`valoi.html`](./valoi.html) in a modern browser. The game is packaged as one HTML file and has no external script or stylesheet dependencies, so it can be opened locally.

## License

This project is released under the MIT License. See [`LICENSE`](./LICENSE).
