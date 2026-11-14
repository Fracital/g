# g

Fracital's game store. The app's Download tab (`src/components/GameInstaller.tsx` in Fracital/Fracital) reads
[`store.json`](store.json) from this repo's `main` branch and installs games from the files under `games/`.

## Adding a game

1. Put its files in `games/<id>/`: the game, `index.json` (its details) and `index.png` (its thumbnail).
2. Add an entry to `store.json`'s `games`, pointing at the raw files:

```json
{
	"id": "run3",
	"title": "Run 3",
	"description": "…",
	"author": "Joseph Cloutier",
	"version": "1.0.0",
	"type": "flash",
	"tags": ["platformer"],
	"thumbnail": "https://raw.githubusercontent.com/Fracital/g/main/games/run3/index.png",
	"swfUrl": "https://raw.githubusercontent.com/Fracital/g/main/games/run3/run3.swf"
}
```

HTML5 games use `"type": "html5"` with `filesUrl` and `gameFile` instead of `swfUrl`.

The repo has to stay public: the app fetches these files without signing in.
