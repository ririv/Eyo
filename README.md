# Eyo

**English** · [简体中文](README.zh-CN.md)

**An AI agent that gets work done on your phone or tablet.**

Eyo runs the agent and local tools on your device. You choose the model, whether local or hosted. Ask it to research a topic, work with a file, or run a script. Follow its progress and open the results without leaving the conversation.

[Download for Android](https://github.com/ririv/Eyo/releases/latest)

![Eyo’s interactive ECharts chart and rendered equations in two iPhone frames](demos/media/eyo-iphone.png)

![Eyo’s wide workspace with a task sidebar and an SVG energy diagram in an iPad frame](demos/media/eyo-ipad.png)

## What to try

- **Make sense of data.** “Plot these seven meter readings. Which day was unusual?” Explore the interactive ECharts chart or ask for an SVG diagram you can read inline.
- **Work through a calculation.** “Show me how much this heater costs to run for a month.” Read the rendered equations and copy the LaTeX if you need it elsewhere.
- **Make something with your files.** “Summarize this CSV by month and save the result as a new file.” Eyo can run a script and return the resulting file.

## Get started

1. Download `Eyo-arm64-v8a.apk` from [Releases](https://github.com/ririv/Eyo/releases/latest) and open it to install. It requires a 64-bit ARM Android device running Android 8.0 or later.
2. In **Settings → Models**, sign in with ChatGPT or configure an API provider. Eyo uses the model you choose; it does not bundle a model.
3. Start a task. For a first run, attach a CSV with a date column and a numeric column, then try:

   > Summarize this CSV by month, chart the totals, and save the summary as a new CSV.

   You can review the chart and open the new file from the conversation. No phone control or Termux setup is needed for this task.

## Android

- **Control apps on your phone.** After you set up phone control and grant the required permissions, Eyo can read the screen, tap controls, and enter text. You can keep phone control off if you only want to use the workspace.
- **Termux integration.** Connect a separately installed Termux environment to run software from an Eyo task:
  - **Termux software.** Run commands, scripts, and tools installed in Termux.
  - **Windows software through Wine.** Set up compatible Wine in Termux to run supported Windows programs. Wine is not included.
  - **Linux GUI software.** Set up the graphical environment in Termux to open and interact with Linux desktop apps on Eyo’s secondary display.
- **Run a Godot project on your phone.** Open a compatible Godot 4 project, start a preview in Eyo, and try the result in its preview window. For example, ask Eyo to adjust the controls and run the project again.
- **Work in the built-in browser.** Ask Eyo to open pages, read what’s on them, or interact with page controls. Try giving it three product links and asking for a comparison with sources.

## iOS and iPadOS

Eyo supports iPhone and iPad, with a wider workspace on iPad. Neither version has been publicly released yet, but we plan to open the TestFlight beta in the next few days. Stay tuned!

## Privacy and risks

Eyo runs on your device. Hosted models and online tools send requests to the services you use.

AI can make mistakes. Commands and phone control can affect real files and accounts. Review sensitive actions before approving them and back up important files. See [LICENSE](LICENSE), sections 7–8, for warranty and liability terms.

## Open source

We’re preparing the code for public release and will open-source Eyo’s components in stages.

## Built on Codex

Eyo is independently developed using the open-source [OpenAI Codex](https://github.com/openai/codex) project. It is not the official Codex app and is not affiliated with or endorsed by OpenAI.
