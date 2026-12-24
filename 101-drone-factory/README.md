# 101: Drone Factory

Build a small stealth game in Unreal Engine 5.9. Collect the pickups without being spotted by a patrolling drone.
The drone starts out blind, and a free AI helps you give it sight.

**Watch the tutorial:** https://youtu.be/wzkGwPxzUxY

## Download

Get these from the [101 release page](https://github.com/realityforgetv/unreal-tutorials/releases/tag/101):

| File | What it is | Size |
|---|---|---|
| `DroneFactory_00_Start.zip` | **Start here.** The factory and a blind drone | 62 MB |
| `DroneFactory_01_VideoEnd.zip` | The project as it is at the end of the video | 62 MB |

## What you need

- Unreal Engine 5.9
- Visual Studio 2022 with the **Game development with C++** workload
- An AI you can chat with. The video uses Codex on ChatGPT's free plan.

## Open the project

1. Unzip it to a short path, such as `D:\DroneFactory`.
2. Double-click `RF_101_DroneFactory.uproject`.
3. If Unreal says modules are missing and asks to rebuild them, click **Yes**. This can take a few minutes.
4. The level `L_Factory` opens. If it doesn't, open it from `Content/maps`.

The full steps are in the `README.md` inside each zip.

## The levels

| Level | You build | It works when |
|---|---|---|
| 1. Make it see (in the video) | One C++ function | The drone turns amber, then red, and chases you |
| 2. Make it search (your turn) | One C++ task and one State Tree state | It turns purple and checks where it last saw you |
| 3. Make it yours | Anything you like | You decide |

Copy the prompts from [PROMPTS.md](PROMPTS.md). Your AI should read the project's `AGENTS.md` first.

## If something doesn't work

- **The score is blank when you press Play:** open `UMG_SimpleUI`, select the **Score Binding Text** variable and set its default value to 0.
- **The drone doesn't move:** check that its **Patrol Route** is set in Details, under **Drone > Patrol**.
- **It won't compile:** paste the errors into your AI. There's a prompt for that in [PROMPTS.md](PROMPTS.md).
