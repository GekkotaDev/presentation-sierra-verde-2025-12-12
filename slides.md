---
addons:
  - fancy-arrow
  - rabbit

theme: neversink
fonts:
  sans: Atkinson Hyperlegible
  mono: Fira Code

mdc: true
transition: view-transition
layout: cover
color: navy
---

# Sierra Verde {.font-black.inline-block.view-transition-title}

Presented by ~~**Dreadbytes Softworks**~~{data-id="label-ruby"} ==**Bitflip Softworks**=={data-id="label-team"}

:fancy-arrow{from="[data-id='label-ruby']" to="[data-id='label-team']@(50%, 100%)" arc="-1" color="red"}

:: note ::

\* Presented with [Slidev](https://sli.dev), also available in `PPTX` format \
\* Viewable (w/o downloading) @ ***gekkotadev.github.io/presentation-sierra-verde-2025-12-12***

<!--
Good morning `<...professors>`, I'm here to present and demonstrate the game
Sierra Verde ~~or at least in the current state that it is in~~

These slides have been deployed as a website for the audience's convenience at
`gekkotadev dot github dot io slash presentation sierra verde 2025 12 12`; all
words in the link after the slash are dash separated, and the slides are
complete with speaker notes.

Let's begin.
 --->


---
layout: two-cols-title
---

:: title ::

# Concept & Story {.font-black.inline-block.view-transition-title}

:: left ::

### Concept

You're a sentient car in an open world roleplaying game engaging with and
helping the locals, and inadvertently get dragged up into an adventure

As the player you have free agency as to what their fate is with your actions
influencing the plot of the story.

:img{src="/images/reddit-TunaNOR-road-trip-adventure.webp" .opacity-1.-translate-y-1/2}

:: right ::

### Story

You're a fresh face in the state of Sierra Verde starting a new life in this
humble little place with your Uncle Rover helping you get to grips with your
new home

Of course though a newcomer like you needs cash so get a move on with finding
whatever odd-jobs you can

Perhaps you'll get your name out there! Make an impact on this place! ~~Please
the capitalist overlords who wish to only eek profits out of the land much to
the locals' detriment~~. **Adventures awaits!**

<!--
# REFER TO SLIDE

# . . .

🎬 *NEXT SLIDE*
 --->


---
layout: two-cols-title
---

:: title ::

# Action & Objectives

:: left ::

### Actions

- Brake, throttle, and steer
- Converse with non-player characters
- Non-linear exploration
- ~~Engage in quests~~
- ~~Customize vehicles~~
- ~~Deploy powerups a la Mario Kart~~

:: right ::

### Objectives

- **Completionist Perspective**: Unlock everything on offer and achieve 100% progression
- **Story Perspective**: Achieve the desired ending — even if it may be subjectively considered bad
- **Subjective Perspective**: “Am I bored of this game yet?”

<!--
The actions the player can take so far admittedly are in an incomplete state of
implementation, half of it not even implemented yet as seen in the slide.

These would be the objectives if the game is a satisfactory state of completion

🎬 *NEXT SLIDE*
 --->


---
layout: two-cols-title
---

:: title ::

# Assets & Software

Page `01`/`02`: 

:: left ::

### Assets

:img{src="/images/muscle-car.png"}
:img{src="/images/kenney-logo.png" .block.w-1/2.ml-1/4.mt-4}

:: right ::

### Applications

- Godot
- Blockbench
- Material Maker
- Engine Simulator
- GitHub
  - GitHub Actions + Docker (via images)
- Visual Studio **Code**

<!--
Assets that have been downloaded online primarily are sourced from Kenney under
a public domain equivalent license (Creative Commons Zero) with additional
royalty free assets acquired from `itch dot io`

What had been designed in-house primarily relates to the default player character
model, in-game textures, and engine sounds which brings us to the next topic.

These in-house assets have been made with Blockbench, Material Maker, and the
last open source version of Engine Simulator to be used within Godot with an
IDE used in conjuction with Github where source code is committed to whilst
running any automated processes.

🎬 *NEXT SLIDE*
 --->


---
layout: two-cols-title
---

:: title ::

# Software (cont.)

Page `02`/`02`: Non-comprehensive set of libraries used

:: left ::

- .NET **9** Software Development Kit
- Heightmap Terrain
- Dialogic
- Godot Easy Vehicle Physics
- Nodot
- Panku Console
- Proton Scatter
- `shomykohai/quest-system`

:: right ::

- Road Generator
- `glass-brick/road-generator`
- Shaker
- Nathan Hoad's Sound Manager
- Sphynx Motion Blur Toolkit
- Zylann's Heightmap Terrain
- Python (development only)

<!--
This game prominently uses libre and open source software libraries where they
have been proven to be solid enough solutions to problems that may have been
encountered throughout development.

Here's some of the libraries that are in use, installed using a quick and dirty
script written in Python to automate an otherwise manual process with future
plans to rewrite it either to a standalone program written in Rust or as a
plugin written in GDScript with direct integration.

🎬 *NEXT SLIDE*
 --->


---
layout: two-cols-title
---

:: title ::

# Game Principles

:: left ::

### MDA Framework

- Brainstorming and prototyping aid
- Reveals immediate requirements
- Outlines premise and implementation details
- Prerequisite to detailed formalization (GDD)

:: right ::

### Approachability

- Conventional, low overhead controls
- Low and forgiving penalties
- Simple User Interface
- Prominent audio-visual feedback

<!--
Now comes application of game principles.

The MDA Framework had definitely come into use as the group considers it to be
so quintessential to game development that it would be impossible **not** to
find some form of MDA Framework.

Aside from a brainstorming tool it had helped to reveal immediate requirements
particularly mechanics and outlines the details prior to formalization with
the Game Design Document.

But of course only just a blueprint doth not make a game, and even if a game
has been implemented it would not be a good experience without some form of
approachability principles applied; these exist in the game to the extent that
could be completed.

🎬 *NEXT SLIDE*
 --->


---
layout: two-cols-title
---

:: title ::

# Game Programming {.inline-block.view-transition-title}

:: left ::

### Approaches

- Avoid reinventing the wheel
- Someone already built a well-working wheel {v-click}
- Are you making a game engine? {v-click}
- Open source, open for reuse {v-click}
- Also an open exchange of ideas {v-click}
- Type Systems + Composition > Inheritance {v-click}
-  Practice mise en place; setup before dev. {v-click}

:: right ::

### Challenges

:br

::hgroup{.flex.flex-col.w-full v-click}

  # MANAGEMENT {.text-center}

  :img{src="/images/benson.jpg" .block.w-1/2.ml-1/4}

  I'm not Superman, no producer is.{.font-black.italic.text-center}

::

<!--
**Approaches**

- Avoid reinventing the wheel
- Because someone had already built a good enough, working wheel
- Unless you truly need something bespoke or you're building a game engine
- There's a ton of open source projects open for reuse and studying
- And inherently are open to an exchange of ideas even if at times one sided
- Now for scalability aside from your typical architecturing of the project
  you'd want to avoid untyped data and function signatures, and to prefer the
  composition of modules over inheritance as it enables for a more easily
  testable and modular codebase adaptable to rapid changes.
- And do of course set up your development environment, your tooling, and
  your dependencies as to not

**Challenges**

To tell the truth, the problems that Bitflip Softworks had encountered was not
of a technical challenge but rather managerial mishaps. These mishaps had been
discussed in great detail privately but nevertheless it must be acknowledged
that these had been a massive time and morale sink, the very definition of one
may have won the battle but had lost the war.

And as such, the group requests the judges to take it easy given time that could
have been spent on actual development had instead turned into what boils down
into free tutoring, janitorial jobs, and a glimpse to what it's like to fight
over the legal rights to a game through mediation with an authority.

🎬 *NEXT SLIDE*
 --->


---
layout: section
---

# Closing Remarks {.text-center.block.view-transition-title}

<!--
Before we end these slides I'd like to make some closing remarks.
 --->


---
layout: section
---

# I'M DISAPPOINTED {.text-center.block.view-transition-title}

*I could've handled this fiasco better*{.text-center.block}

<!--
It's a shame it had come down to this.

I'd like to issue an apology in advance given the sorry state that the game to
be presented exists in, and let it be known this is a lesson that I needeth to
grow a spine — that is, to be more assertive whilst still remaining amiable

 --->


---
layout: section
---

# GAME'S FUTURE? {.text-center.block.view-transition-title}

*Too much stigma. Rework it.* {.text-center.block.view-transition-subtitle}

<!--
This game as it exists carries too much of a negative connotation for me to
continue working on it during the break, and as such changes will be made.

Most notably the change from sentient cars inspired by Choro-Q Road Trip
Adventure to something more akin to Paper Mario or Bug Fables, retaining the
RPG mechanics and other parts of the codebase with the side effect that this
should have a simpler implementation.

 --->


---
layout: credits
color: black
---

# END OF SLIDES {.text-center.block.animate-bounce.view-transition-title}

<!-- # **DEMO‼️** -->
