# satisfactory_production_planning

A browser-based production planner for the factory game *Satisfactory*. Pick what you want to make and how fast,
and it works out the chain of buildings, inputs and power you need to get there.

## Running it

It's a single static page (React, Babel and Tailwind load from CDNs). Because it loads its scripts with Babel, it
has to be served over HTTP rather than opened as a file:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Features

- **Production lines:** plan several lines, each with one or more target items and rates per minute.
- **Recipes:** choose which alternate recipes you've unlocked, with search.
- **Global settings:** belt tier (Mk.1–Mk.6), pipe tier, miner tier (Mk.1–Mk.3) and resource node purity
  (impure, normal, pure).
- **Buildings and power:** how many of each building a line needs, from Smelters to Quantum Encoders, and how much
  power they use.
- **Built tracker:** record how many of each building you've built so far.
- **Filter:** show everything, or just Space Elevator parts.
- **Saving:** your plan is saved in the browser automatically, and can be exported to and imported from a JSON file.

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `satrunner.js` | The planner UI and calculations |
| `satdata.js` | Game data: items, recipes, alternate recipes, buildings, belt and pipe tiers |

## License

Artistic License 2.0. See [LICENSE](LICENSE). *Satisfactory* is a game by Coffee Stain Studios; this is an
unofficial fan tool.
