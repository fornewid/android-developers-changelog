---
title: https://developer.android.com/studio/gemini/generate-compose-previews
url: https://developer.android.com/studio/gemini/generate-compose-previews
source: md.txt
---

> Documentation index: https://developer.android.com/studio/llms.txt

[Compose previews](https://developer.android.com/develop/ui/compose/tooling/previews.md.txt) are a powerful tool for
visualizing composables at design time in Android Studio, but manually setting
up mock data for the preview parameters can be time-consuming. AI in Android
Studio includes a feature that solves this problem: automated Compose preview
generation.

You can access this tool in two ways:

- Within any composable, right-click and navigate to **AI \> Generate Compose
  Preview for "\<composable\>"** ; or, select **Generate Preview for Composable**
  and then select a composable.

  ![Compose preview generation from context menu](https://developer.android.com/static/studio/gemini/images/generate-compose-preview-menu.png)

When you ask the agent to generate Compose previews, you get a diff view with
the agent's suggested Compose preview code where you can accept or reject the
proposed changes. The agent's code should provide a valuable starting point to
accelerate your development workflow.

## Prototype UI designs with the agent

The agent in Android Studio can prototype UI in a sandbox, rendering Jetpack
Compose previews without creating or modifying any file in your project. Try
asking for a design change, a new screen, or several variations of a component.
The agent compiles its proposals in memory against your module---using your real
composables, theme, and resources---and shows them as a gallery in the agent tool
window for you to compare. You can keep iterating on the proposals, and nothing
is written to your source code until you accept a design. When you do, the agent
applies the change to your project.
![The agent displays design iterations in the agent tool window](https://developer.android.com/static/studio/releases/assistant/images/ui-sandbox.png)