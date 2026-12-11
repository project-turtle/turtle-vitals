# System Vitals

System Vitals puts small live meters for CPU, memory, temperature and network in the
[Turtle Shell](https://github.com/project-turtle/turtle-shell) top bar. Click it for a
menu with every reading your computer reports: each CPU core, memory pressure, GPU load,
battery health, fan speeds and disk space.

![The System Vitals menu](docs/menu.png)

## Install

In Turtle Shell, open Settings → Extensions, click **+**, choose **GitHub Repository…**
and enter `project-turtle/turtle-vitals`. You can also run this in a terminal:

```sh
turtle-ext install github:project-turtle/turtle-vitals
```

Turtle Shell checks for a new release once a day and installs it for you.

## The top bar

The first time it runs, System Vitals adds itself to the right side of the top bar.
Right-click it to choose what it shows. The **Top Bar** submenu in its menu has the same
settings, and the menu stays open while you change them.

| Label | What it shows |
|---|---|
| CPU | How busy the processor is, overall or one bar per core |
| CPU°C | The processor temperature |
| GPU | How busy the graphics card is (AMD and NVIDIA) |
| GPU°C | The graphics card temperature |
| RAM | Memory in use, with swap next to it (a thin bar, or its own SWAP gauge in the Gauge style) and a colored dot for memory pressure |
| ↑ ↓ | Upload and download speed |
| R W | Disk reads and writes per second (off at first) |
| PWR, CHG | Power use: the battery's draw (CHG while charging), or the processor plus graphics card on a desktop |

CPU, GPU and RAM come in four styles.

| Style | Example |
|---|---|
| Bars (the default) | ![Bars](docs/bars.png) |
| Value | ![Value](docs/value.png) |
| Precise Value | The same as Value with one decimal, like "7.0%" |
| Gauge | ![Gauge](docs/gauge.png) |

Fills are light blue, turn yellow at 60% and red at 85%. Numbers stay white until they
reach yellow or red. Turn off **Colors** to make everything white.

The dot next to RAM shows memory pressure, which is how often programs wait for memory.
It is green below 5% of the time, yellow below 20% and red above that. It also turns red
when every program is stuck waiting at least 5% of the time. The dot keeps its colors
even with **Colors** off.

With **CPU Usage → Per Core**, numbers add up across cores, so 4 busy cores read 400%.
In the Gauge style, Per Core shows CPU as bars, one per core.

If you turn everything off, a + in a circle stays in the top bar so you can still find
and right-click it.

## The menu

The menu starts with a graph of each CPU core. Below it are these sections:

- **Processor**: usage, clock speed, the fastest core, temperature and load.
- **Memory**: used, available, cached, swap and pressure.
- **Graphics**: the card's name, load, video memory, temperature and power.
- **Network**: upload and download speed, totals since startup and Wi-Fi signal.
- **Storage**: read and write speed, and the free space and size of `/`.
- **Power**: battery level, state, draw, time left, energy, health and charge cycles,
  plus processor and graphics card watts.
- **Sensors**: every temperature, fan and voltage sensor the system reports.
- **System**: uptime, process count and load average.

Graphics, Power and Sensors appear only when the computer has them. The button at the
bottom opens System Monitor.

## Settings

Right-click System Vitals, or open **Top Bar** in its menu, to change:

- which readings show in the top bar, and the style for CPU, GPU and RAM
- CPU usage as one bar or one per core
- colors, swap next to memory and the pressure dot
- network speed in bits or bytes
- °C or °F
- how often it updates: every 1, 2 (the default) or 5 seconds

## What it reads

System Vitals reads from `/proc` and `/sys` without blocking the shell. Some readings
appear only in the menu, like sensors, clock speeds, Wi-Fi and free space. It reads
those only while the menu is open. It never wakes a sleeping graphics card, so on a laptop with
two GPUs the second one stays off. It makes no network requests.

## Known limits

- It can't show GPU usage on Intel graphics. Intel drivers don't report it in a file the
  extension can read, so the GPU meter hides itself on Intel-only computers.
- Processor power on a desktop may be missing. Many distributions let only root read
  the processor's energy counter. Without it, the power reading counts only the
  graphics card.
- It doesn't show your public IP address, because looking it up needs a web service.

## Develop

Link your clone of this repository to load it from the folder, and reload it whenever a
file changes:

```sh
turtle-ext link .
turtle-ext watch org.turtleos.vitals
turtle-ext logs org.turtleos.vitals --follow
```

| File | What it does |
|---|---|
| `extension.js` | The top bar control, its menu and its right-click settings |
| `sensors.js` | Finds the sensors once, then reads them every update |
| `meters.js` | Draws the top bar meters with Cairo |
| `format.js` | Formats numbers like `754Kb`, `12W` and `52 °C` |

The shell draws the top bar shadow under the meters, so the extension draws none.
[Pomodoro Timer](https://github.com/project-turtle/turtle-pomodoro) has a step-by-step
guide to writing Turtle Shell extensions.

## Release

1. Change `"version"` in `manifest.json` and commit.
2. Tag the commit with the same version and push both:

   ```sh
   git tag v1.2.0
   git push origin main v1.2.0
   ```

The [release workflow](.github/workflows/release.yml) checks that the tag matches the
manifest. It then builds `org.turtleos.vitals-<version>.turtle-ext` and publishes it as a
GitHub release. `scripts/package.sh` builds the same file on your computer.

System Vitals is based on the [Vitals](https://github.com/corecoding/Vitals) GNOME
extension. It is licensed under GPL-2.0-or-later. See `LICENSE`.
