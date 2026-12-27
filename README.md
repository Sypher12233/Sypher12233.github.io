# Sypher Sec

My personal website: **[sypher12233.github.io](https://sypher12233.github.io)**

I'm Uzair Khan, or Sypher. I'm a 2nd year network engineering student who builds the fix when something annoys me.

| Dark | Light |
| --- | --- |
| ![The site in dark mode](docs/dark.png) | ![The site in light mode](docs/light.png) |

## Try to break it

- **The network:** click a line to cut it, and the traffic finds another way. Cut enough and my projects go offline.
- **Hush:** try my Mac app's scenes, spotlight and reading strip on the page itself.
- **NoKVM:** click the keys to switch one monitor between two computers.
- **The help desk:** answer five IT support tickets, or find the broken part in five PCs.
- **Dark and light mode:** the new look spreads out from the button, and the site remembers your choice.

## Projects on the site

- [Hush](https://github.com/Sypher12233/hush): a free Mac app that softens a bright screen
- [NoKVM](https://github.com/Sypher12233/NoKVM): two computers, one monitor, no KVM box
- Sal's till: a replacement till that a kebab shop uses every day (private code)

## How it works

It's one HTML page with plain CSS and JavaScript. There's no framework and no build step.

| Path | What it is |
| --- | --- |
| `index.html` | All the text, styling and animations |
| `img/` | Pictures and logo |
| `fonts/` | Schibsted Grotesk and Sometype Mono, with their licences |
| `docs/` | Screenshots for this README |

- **The network** uses Dijkstra's algorithm to find the shortest path, and works it out again each time a link is cut or repaired.
- **The Hush scenes** use colours worked out by the app's own code.
- **Less motion:** if your device has Reduce Motion on, the page keeps still and the mode switch fades instead.

## Run it yourself

```
git clone https://github.com/Sypher12233/Sypher12233.github.io.git
cd Sypher12233.github.io
python3 -m http.server
```

Then open http://localhost:8000.

## Credits

Built by [Uzair Khan](https://www.linkedin.com/in/uzair-khan-2655a2386/) with [Claude](https://claude.ai). My videos are on [YouTube](https://youtube.com/@syphersec).
