# Mission VI · Build your own city

**CodeOHolics · Project Doomsday · Participant guide**

Build a small, playable GTA-inspired game that a judge can pick up in five minutes. Start with one neighbourhood, one vehicle and one job worth replaying. Your city’s name, people, look and rules belong to your team.

## 1. Give your city a rule

What choice can a player make in your city that they couldn’t make in another team’s game? A night-market courier might ring a bell to clear a lane, at the cost of attracting a longer queue at the next stop. In a rooftop delivery game, sharing battery power with a lift might open a shortcut but leave less charge for the ride home.

Fill these lines **in your copy of this file**. The examples above are invitations to invent your own.

| Team brief | Your choice |
| --- | --- |
| Game title, city and two landmarks | … |
| Who do you play, and what vehicle do you drive? | … |
| What is the job? How do you win, fail and retry it? | … |
| What makes the city react? How does that pressure escalate? | … |
| Our special rule | When the player …, the city …, so the player must choose between … and … |
| What does success earn, and what can you spend or unlock? | … |
| Look, sound and camera | … |

## 2. Set up your workspace

The repository supplies instructions your coding agent can use while building. Your own project folder holds the game. A first-time team can use **Phaser** for a top-down game that runs in a browser. If your team already knows another engine, run `npx skills add gamedev-skills/awesome-gamedev-agent-skills` in its project, select the router and your engine’s skills, and use that engine’s usual launch process. [Game-development skills repository](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

For the browser route, use a laptop with **Node.js 22.20 or later**, npm, Git and internet access for the initial downloads. Open a terminal where you want to keep your project. Run these commands once.

```sh
mkdir mission-vi-game
cd mission-vi-game
npm init -y
npm install phaser@4.2.1
npm install --save-dev vite@7
npm pkg set scripts.dev=vite "scripts.build=vite build" "scripts.preview=vite preview"
npx skills add gamedev-skills/awesome-gamedev-agent-skills -a opencode --skill router --skill phaser-core --skill phaser-arcade-physics --copy
```

Choose the **project** scope if asked. Copy your completed guide into `mission-vi-game` as `Mission-VI-Participant-Guide.md`. Open **that folder** in OpenCode. If you use another coding agent, omit `-a opencode` and select your agent in the installer. If skill discovery fails, give the agent the three linked files directly. [Router](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/router/SKILL.md) · [Phaser core](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web-engines/phaser-core/SKILL.md) · [Arcade physics](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web-engines/phaser-arcade-physics/SKILL.md) · [Install help](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/INSTALLATION.md)

## 3. Give your agent this prompt

```text
Read Mission-VI-Participant-Guide.md in this project. Build the game from our
completed Team brief. Ask us about any blank creative choices before coding.
Use the router from gamedev-skills/awesome-gamedev-agent-skills and read the
matching engine skills. Tell us which ones you used.

For the Phaser route, create index.html and src/main.js for the installed
Phaser and Vite project. Use local assets so the demo works after setup.
If we chose another engine, use that project's native entry point.

First make one street playable. Give us a launch command, controls and one
thing to test. Then follow the milestones below, keeping our game playable
after each change. Show our special rule early enough to try it twice.
Use original names and locally drawn shapes or sprites to start. Record
credits and licences for any third-party art or sound in CREDITS.md.
```

Once the agent creates the first street, run `npm run dev` **inside `mission-vi-game`**. Open the local URL printed in the terminal and leave the terminal running while you play. To rehearse the finished build, stop the server with Ctrl+C, run `npm run build`, then `npm run preview` and open the preview URL.

## 4. Build in playable passes

| Pass | What to make | Hand someone the keyboard and check… |
| --- | --- | --- |
| **One street** | Two recognisable places, a moving player, camera, walls and a drivable vehicle. | Can they cross beyond the first screen, enter, steer, stop and exit without getting stuck? |
| **One job** | A start point, destination, consequence for failure, retry and reward. | Can they finish once, then fail on purpose and restart with clean mission state? |
| **Your city’s rule** | Add the special rule, a reacting pedestrian or traffic vehicle, and a visible sign of rising pressure. | Can they take the same route twice, change one decision and discover two different outcomes? |
| **Readable at a glance** | Show controls, objective, status, money and radar. Add a meaningful reward and a visual or sound cue specific to the district. | Can a new player find the destination, recognise a change in heat or health, and use the reward without help? |

If the screen goes blank, give the agent the **first browser-console error**, the key you pressed and what you expected. If time gets tight, cut extra districts and extra missions first. Keep the working route, the retry and the decision that makes the city yours.

## 5. Rehearse the five-minute judging run

Judges score **12 items worth 10 points each, for 120 total**. Half marks are possible. They score what they can try in the build.

| Score-sheet item | What to put within reach |
| --- | --- |
| 1. Launch & stability | Start from a fresh launch. Aim for under 10 seconds to play and a crash-free first two minutes. |
| 2. Open world / map | Travel beyond the first screen into a distinct area. |
| 3. Player controls | Let the judge walk, run, try a jump or equivalent movement, and follow the camera. |
| 4. Vehicles | Enter, steer, brake and exit a vehicle. |
| 5. Mission | Show the start, objective, success, failure and retry. |
| 6. NPCs & city life | Show someone moving independently and reacting to the player. |
| 7. Action / interaction | Let the player act and see a consequence, such as a collision lowering vehicle health. |
| 8. Wanted / heat | Trigger an escalating response the judge can see or feel. |
| 9. HUD & mini-map | Show status, money, the current job and a working mini-map or radar. |
| 10. City atmosphere | Give a district its own identity through lighting, local signs, ambient sound or radio. |
| 11. Economy / progression | Earn something and use it for an upgrade, purchase or unlock. |
| 12. Unique feature | Demo the special rule twice so its effect on the player’s choice is unmistakable. |

Launch fresh, show the controls, then hand the keyboard to the judge. Put the vehicle, mission start and first meaningful decision close together. If total scores tie, the higher **Unique feature** score comes first, then **Launch & stability**, then a **two-minute live demo**.
