# Small Circles

Small Circles is a study app for practising engineers who want to rebuild their fundamentals and keep them. It covers a core curriculum, from engineering math to electronics packaging, in short units with spaced review. It runs as a single web page, in English and Hebrew, and needs no install, no account and no server.

**Version 1.43** (1 December 2026), by Yehuda.

---

## What's inside

| | |
|---|---|
| Tracks | 11 |
| Modules | 49 |
| Units | 271, one idea each |
| Problems | 813, each with a hint and a worked answer |
| Second versions | 715 problems with a different set of numbers for review |
| Figures | 206 |
| Formula cards | 271, one per unit |
| Paths | 22, each ending in a capstone problem |
| Languages | English and Hebrew, switchable at any time |

### Tracks

| Track | Units | What it covers |
|---|---:|---|
| Engineering math | 34 | Foundations, derivatives, integrals, linear algebra, differential equations, transforms, multivariable calculus, probability |
| Mechanical engineering | 34 | Statics, mechanics of materials, kinematics, dynamics, thermodynamics, fluid mechanics, heat transfer, mass transfer |
| Physics | 18 | Electricity and magnetism; waves, sound and optics; the physics of measurement |
| Materials and chemistry | 17 | Inside materials, phases and heat treatment, chemistry for engineers |
| Tolerancing | 23 | Size tolerances, stack-ups, ISO GPS geometrical tolerancing and its use in practice |
| Design analysis | 45 | Bolted joints, fatigue and fracture, finite elements, vibration and shock, Shigley's machine design, Tom Irvine's vibration and shock methods |
| Hardware practice | 33 | Surface metrology, electronics cooling, machine elements, materials and processes, and cooling in an airframe |
| Electronics | 18 | Circuit fundamentals, analog electronics, electronics for packaging |
| Mechatronics | 13 | Control systems and motion systems |
| Statistics and numerical methods | 12 | Statistics and reliability, numerical methods in practice |
| Engineering programming | 24 | NumPy foundations, signal processing in code, numerical solvers, engineering software practice |

### Paths

Paths are short routes across tracks to one outcome, for when you need a result this quarter more than a whole track. Each runs in the order its ideas depend on each other, and ends with a capstone problem that uses every unit on the path.

- **Vibration, shock and finite elements:** Random vibration and fatigue · Shock and isolation · Compute a shock response spectrum · Trust a finite element result
- **Electronics packaging:** Qualify an electronics box · Cool an electronics box · Cool a box in an airframe · Keep a sealed box dry and clean · Make a solder joint last · Electronics for the packaging engineer
- **Machine design:** Design a bolted joint · Size a shaft, its bearings and fits · Tolerance a bolted interface · Specify a part with geometrical tolerances · Choose a metal and its heat treatment · Size and tune a servo axis
- **Test, data and code:** From sensor to number · Judge measurement data · Plan and read a reliability test · Find what drives a result · Process test data in Python · Write engineering code you can trust

---

## How a unit works

Each unit teaches one idea, on the smallest case that contains it.

1. **Hook:** one or two sentences on why the idea matters at work.
2. **Try first:** you attempt the first problem before reading anything. Getting it wrong here is useful.
3. **The idea:** a short explanation, with a figure and a worked simplest case.
4. **Three problems:** each with a hint and a worked answer. Grade yourself honestly as **Solid**, **Shaky** or **Missed**.
5. **Own it:** explain the idea in plain words, then find it in your own work.

A unit closes only when all three of its problems are Solid. Missed and Shaky problems come back on a spaced schedule, often with new numbers. The formula sheet asks you one formula per unit from memory at the start of a session.

## The method

The study method follows two books, put in my own words in the app's Guide:

- **Josh Waitzkin, *The Art of Learning*,** shapes how each session runs: depth before breadth, starting from the simplest position, treating losses as information, a fixed short routine at the start of a session, and stopping when the session ends.
- **Tim Ferriss, *The 4-Hour Chef*,** shapes what you study and in what order: cut the subject into small pieces and pick the few that matter, learn them in the right order, compress what you must remember onto a page, and put something at stake.

**When you are stuck:** redo the simplest case with different numbers, watch one of the module's free sources, ask for a hint (not the solution), or mark the problem Missed and move on. It will come back.

---

## Using the app

| Page | What it does |
|---|---|
| **Today** | Your session: formula recall, reviews that are due, then the next new unit |
| **Roadmap** | Every track and module, what each builds on, and your progress. Its Paths tab holds the 22 paths and their capstones |
| **Reference** | The formula sheet, printable per track, and the reading list: free sources for every module |
| **Notes** | Your recurring mistakes by theme, and how often a problem you called Solid was later missed |
| **Guide** | How to study with the app, which track to start with, and the method |
| **Settings** (gear icon) | Sessions per week, review problems per session, language and theme, saving or loading your progress, and About |

Every unit has its own address (`#u/<unit id>`, for example `#u/H5.3`), so you can bookmark or send a link to a single unit.

## Your progress

- Progress is saved in your browser on your own device. Nothing is sent anywhere.
- To move to another device or browser, use **Settings → Save or load progress**. Save to a file or copy as text, then load it on the other device.
- In the version hosted on Claude, a signed-in viewer's progress also syncs to their own account. Each person's progress is private to them; the app's owner cannot see it.
- Clearing your browser's site data erases your progress, so keep a backup.

---

## Sharing it

The whole app is one self-contained file, `index.html`. Anyone can open it in a browser, on a computer or a phone. It works offline; without internet it only falls back to the system fonts.

**On GitHub Pages (free):**

1. Create a public repository on GitHub, for example `small-circles`.
2. Upload `index.html` and this `README.md` to it.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two, the app is live at `https://<your-user-name>.github.io/small-circles/`.

To publish a new version, upload the new `index.html` over the old one. Each person's progress is stored in their own browser, so it survives updates.

**Other ways:** drag the file onto Netlify Drop, put it on a shared drive, or send the Share link of the version hosted on Claude.

---

## Sources and credits

- Content is written fresh for this app, in its own words. The vibration and shock material follows the methods of Tom Irvine; machine design follows Shigley.
- Every module lists free sources for further reading: open textbooks, articles and videos. They are under **Reference → Reading**.
- Figures are drawn in code for this app and follow the light or dark theme.

Numbers taken from standards (ARINC 600, DO-160, VITA 47 and others) come from public summaries and qualification sheets, not from the standards themselves. Check them against your own copies before using them in a design.

## Version history

The full changelog is in the app, under **Settings → About → Earlier versions**. The latest entry:

**1.43, 1 December 2026.** Cooling in an airframe, in English and Hebrew. Module H5 covers thin air at altitude, cooling air from the aircraft under ARINC 600, conduction-cooled cards and wedge locks, liquid cooling with PAO, and DO-160 hot starts and loss of cooling. A new path, *Cool a box in an airframe*, ends in a capstone that sizes a sealed 360 W chassis.
