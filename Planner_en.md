# SRC Character Planner Tutorial

The character planner feature follows given planner target, will go to the corresponding dungeon to farm materials needed.

1. It can take over character raising about half of a game version, without the need to switch dungeons manually.
2. It can greatly reduce material overflow and save trailblaze power.

> Character planner requires the *in-game* material calculation.
>

## Use Game Tools

#### First, enter the `Game Tools` in game.

>NOTE: The in-game text language needs to be English or Simplified Chinese.

![MENU](Planner_en.assets/MENU.png)

#### Switch to the `Material Calculation` tab.

![GAME_TOOLS](Planner_en.assets/GAME_TOOLS.png)

#### Add the character you would like to upgrade.

![PLANNER](Planner_en.assets/PLANNER.png)

#### Set your planning goal.

1. Set character, (optional) set light cone.
2. (optional) set trace levels, default to all level-max.
3. Click the `Start Calculating` button.

![PLANNER_TARGET](Planner_en.assets/PLANNER_TARGET.png)

#### Generate Planner result.

Material calculation will calculate the needed materials based on your current level, target level and materials in inventory.

![PLANNER_RESULT](Planner_en.assets/PLANNER_RESULT.png)

## Use Character Planner in SRC

#### Scan planner results

Keep the game on the previous `Calculation Results` page.

1. In SRC, switch to `Character Planner`.
2. Click the `Start` button.

> If your SRC is already running, you need to stop the scheduler before running a tool.

>NOTE: Using the scanner requires emulator DPI 240.

3. Wait for the SRC scan to complete and print out the scan results.

![SRC_SCAN](Planner_en.assets/SRC_SCAN.png)

#### Run Character Planner

1. Switch to `Dungeon` task.
2. A new group `Character Planner Progress` will be added.

Character planning will be executed in the `Dungeon` and `Echo of War` tasks, so you need to keep the SRC scheduler running.

> Each material has its own percentage progress. The materials in Echo of War are subject to the weekly limit, some materials aren't farmable in dungeon. When the progress of all farmable materials is full, character planner is considered completed and Dungeon task falls back to the normal dungeon settings.

> When any material is full, SRC will accurately synthesize low-level materials into high-level materials. The only thing you need to do is level up after character planner completed. Please do not synthesize materials yourself, because high-level materials cannot be decomposed into low-level materials. If you mistakenly synthesize too much, you will have to farm it again.

> If you upgrade the character yourself before the character planner is completed, you need to goto material calculation, recalculate and rescan, because SRC can only track changes in material quantity and cannot track character upgraded.

![SRC_DUNGEON](Planner_en.assets/SRC_DUNGEON.png)