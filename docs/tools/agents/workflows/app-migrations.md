---
title: https://developer.android.com/tools/agents/workflows/app-migrations
url: https://developer.android.com/tools/agents/workflows/app-migrations
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/llms.txt

> [!NOTE]
> **Note:** Views to Compose migration is available starting with Android Studio Rabbit 3 for projects that are built with Gradle.

Android Studio can migrate your View-based UI to Jetpack Compose. The migration
uses the AI agent to convert an XML layout into composable functions and to
connect them to the activity, fragment, or other code that hosts the layout. The
agent then verifies the result: it compares screenshots of the original UI with
screenshots of the migrated UI, fixes the differences that it finds, and adapts
and runs your tests.

The migration performs most of the conversion and verification work and produces
a Compose screen, along with the evidence that you need to review it.

> [!NOTE]
> **Note:** Before you get started, [configure the agent of your choice](https://developer.android.com/studio/gemini/get-started.md.txt).

## Migration workflow

A migration runs as a multi-step task in the **Agent** tool window. The agent
plans the work with you before it changes any code, and it doesn't move on to
the next stage until the current stage meets its completion criteria. Each
migration goes through the following stages:

| Stage | What the agent does |
|---|---|
| Discovery and planning | Analyzes the layout and the code that hosts it, including state, interactions, custom drawing, and animations. Writes a migration plan and waits for your approval. |
| Baseline screenshots | Captures screenshots of the existing View-based UI before it changes any code. |
| Code migration | Converts the layout into composables, maps your XML themes and styles to your Compose theme, migrates the interaction logic, and connects the composables to the host. Builds the module to verify that the code compiles. |
| Visual parity verification | Captures screenshots of the Compose UI in the same states, and compares them with the baseline. Fixes the differences and verifies again. |
| Functional parity | Adapts your unit and UI tests to the Compose UI and runs them. |
| Cleanup and final verification | Removes the original layout if you chose to replace it. Runs a final build and your tests, and writes a summary of the migration. |

The migration converts the following parts of your UI:

- **Layouts, styles, and themes:** XML layouts are converted into `@Composable` functions with [Compose previews](https://developer.android.com/develop/ui/compose/tooling/previews.md.txt). XML themes and styles are mapped to a Compose theme. If your project already has a Compose theme, the agent reuses it.
- **Hosting code:** The activity, fragment, `RecyclerView` adapter, view holder, or custom view that hosts the layout is updated to display the new composables. New UI code is written in Kotlin. Hosting code that is written in Java stays in Java.
- **View binding and interaction logic:** View binding code and interaction logic, such as click listeners, are migrated to state and event handlers for the new composables.
- **Tests:** Existing unit and UI tests that cover the layout are adapted to the Compose UI. The agent doesn't delete or disable existing tests.
- **Build configuration:** If the module doesn't use Compose yet, the agent adds the Compose dependencies and build configuration that the migration needs.

## Choose a migration strategy

During planning, the agent asks how you want to introduce the Compose UI. Choose
one of the following strategies:

- **Feature flag:** The agent adds the Compose UI behind a feature flag, and the hosting code displays either the original layout or the Compose UI, depending on the flag. The original XML layout and View code aren't changed, and continue to work when the flag is off. If your project already uses a feature flag framework, the agent detects it and uses it. Otherwise, the agent proposes a new local flag. Your original tests are kept, and the agent adds a Compose version of each test that runs with the flag turned on.
- **Direct replacement:** The hosting code is switched to the Compose UI. At the end of the migration, the agent deletes the migrated XML layout and its configuration variants, removes code that is no longer used, such as adapters and view holders, and adapts your tests to the Compose UI. If you migrate only part of a layout, the agent keeps the parent layout and replaces the migrated part with a `ComposeView`.

Use a feature flag if you want to roll out the Compose UI gradually, or keep the
original UI as a fallback. Use direct replacement for screens where you're
confident about switching in a single change.

## Prepare your project

To get the most out of the migration, prepare your project as follows:

- **Start from a clean working tree.** We recommend that your project has no uncommitted changes, as seen by your version control system. This lets you review the migration as a single set of changes, and revert it if you need to.
- **Make sure that your project builds.** The agent builds your project and runs tests to verify the migration, so resolve any existing sync or build errors first.
- **Make sure that existing tests pass.** If you have UI or screenshot tests for the screen that you want to migrate, the agent uses them to capture the baseline screenshots and to verify behavior.
- **Choose where to start.** For your first migration, choose a self-contained screen that has few dependencies on the rest of your app, such as a settings screen. For guidance about the order in which to migrate an app, see [Migration strategy](https://developer.android.com/develop/ui/compose/migrate/strategy.md.txt).

## Migrate a layout

To migrate an XML layout, follow these steps:

1. Start the migration in one of the following ways:

   - In the **Project** tool window, right-click the layout XML file, and then select **Migrate to Compose**.
   - In the editor, right-click in the layout XML file, and then select **AI \>
     Migrate to Compose**.
   - In the editor, click the **Migrate to Compose** icon in the gutter on the first line of the layout XML file.

   When you open a layout XML file, Android Studio might also show a
   notification that suggests the migration. To start the migration from the
   notification, click **Migrate Now**.

   The migration starts in a new conversation in the **Agent** window, with the
   agent that you last selected.
   ![](https://developer.android.com/static/tools/agents/images/migrate-to-compose-action.png) **Figure 1.** The Migrate to Compose action in the context menu of an XML layout.
2. When the agent asks, choose a migration strategy.

3. Review the migration plan that the agent proposes. To change the plan, you
   can leave comments on it to tell the agent what to adjust. When the plan
   looks right, approve it. The agent doesn't change your code until you approve
   the plan.

   ![](https://developer.android.com/static/tools/agents/images/agent-migration-plan.png) **Figure 2.** A migration plan ready for review in the Agent window.
4. Wait for the agent to work through the stages of the migration. If the agent
   needs a decision from you, it pauses and asks. For example, the agent asks
   how to continue if it can't capture baseline screenshots.

5. When the migration is complete, [review the results](https://developer.android.com/tools/agents/workflows/app-migrations.md.txt#review-results).

## Plan a migration for your project

If you don't know which layout to migrate first, the agent can analyze your
project and recommend an order. Follow these steps:

1. From the main menu, select **Code \> Migrate Project to Compose** . To limit the analysis to part of your project, select `layout*` or `res` directories in the **Project** window, right-click, and then select **Migrate
   Project to Compose** . Alternatively, in the **Find Action** palette, you can type *Migrate Project to Compose*.
2. Review the migration roadmap that the agent creates. The roadmap groups your layouts by priority. Self-contained screens that have few dependencies come first.
3. When the agent asks, choose the layout to migrate and a migration strategy.
4. Continue with the migration plan, as described in the previous section.

> [!TIP]
> **Tip:** You don't have to migrate your whole project at once. Because Compose and Views are [interoperable](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis.md.txt), you can migrate one screen at a time and continue to release your app between migrations.

## How the agent verifies the migrated UI

A successful build shows that the migrated code compiles, but not that the UI is
the same. To verify the UI, the agent compares screenshots that it takes before
and after the migration. The agent does this by following these steps:

1. **Capture the baseline.** Before the agent writes any Compose code, it captures screenshots of the View-based UI. If your project has UI or screenshot tests for the layout, the agent runs them without changing them. Otherwise, the agent writes a screenshot test that renders the layout in representative states. For example:
   - The initial state, and the states after important interactions.
   - Enabled, disabled, selected, and checked states of interactive elements.
   - Small and large sets of data, long text, and error states.
2. **Capture the Compose UI.** After the code is migrated, the agent runs the same scenarios against the Compose UI with the same test runner and display configuration so that each screenshot has a matching baseline screenshot.
3. **Compare the screenshots.** Android Studio compares each pair of screenshots pixel by pixel, calculates how similar they are, and saves an image that highlights the differences. The results are written to a visual audit report.
4. **Fix the differences.** The verification passes only when the screenshots match. Minor rendering differences, such as anti-aliasing or subpixel text rendering, can be accepted. Differences in color, shape, size, text, visibility, spacing, or component style are treated as defects. For each defect, the agent identifies the cause in the Compose code, fixes it, rebuilds, and compares the screenshots again.

If differences remain after several attempts, the agent marks the stage as
failed, continues with the migration, and lists the remaining differences in the
summary. If the agent can't capture baseline screenshots, it asks you how to
continue. You can fix the problem and try again, connect a device or emulator,
provide baseline screenshots yourself, or continue without visual verification.
In that case, the stage is marked as skipped. The agent doesn't report that the
UI matches unless it has screenshots of both versions.

After the visual verification, the agent adapts your existing unit and UI tests
and runs them against the Compose UI to verify that the screen behaves in the
same way.

## Track progress

A migration runs for longer than a typical agent task, so Android Studio tracks
it in **Task Progress** , which appears in the **Agent** window when the
migration starts. **Task Progress** has two views:

- **Collapsed:** A bar at the top of the conversation shows the name of the task, the current step, such as **Step 3/6** , the elapsed time, and the status of the current stage. To open the timeline, click **Expand Task Progress**.
- **Expanded:** A resizable panel lists the six stages of the migration in order. Each stage shows its status, the time that the agent spent on it, and a message from the agent, such as the layout and strategy that you selected, or the reason that a stage failed. To see a long message in full, click **Show
  more** . To return to the bar, click **Collapse Task Progress**.

![](https://developer.android.com/static/tools/agents/images/migration-task-progress.png) **Figure 3.** Task Progress during a migration.

The stages always run in order, and each stage has one of the following
statuses:

| Status | Description |
|---|---|
| Pending | The stage hasn't started. |
| In Progress | The agent is working on the stage. |
| Action Required | The agent is waiting on you; for example, to answer a question or to grant a permission. |
| Stopped | The agent stopped before the stage was finished. This happens when you stop the agent, when a request to the model fails, or when you reopen the conversation after you restart Android Studio. |
| Completed | The stage met its completion criteria. |
| Failed | The stage didn't meet its completion criteria. For example, visual differences remain after the agent's attempts to fix them. The migration continues with the next stage. |
| Skipped | The stage didn't run. For example, visual parity verification is skipped if you continue without baseline screenshots. |

The elapsed time counts only the time that the agent spends working. The timers
pause while a stage is **Stopped** , or while it waits for you with **Action
Required**.

### Resume a stopped migration

If a stage shows **Stopped** , type a message to the agent in the same
conversation, such as *Continue the migration*. The agent resumes from the stage
where it stopped.

Progress is saved with the conversation. You can close the **Agent** window or
restart Android Studio, and then reopen the conversation to continue. After a
restart, the stage that was running shows **Stopped** until you send a message.

### Close Task Progress

To hide the timeline while the migration runs, click **Collapse Task Progress**.

After the migration is complete, you can close **Task Progress** without a
confirmation. **Task Progress** also closes when you send your next message in
the conversation.

## Review the results

When the migration is complete, the agent summarizes the files that it created,
changed, and deleted; the strategy that it used; and the result of each
verification. The summary also lists any stage that failed or was skipped, and
the reason.

The agent saves its working files in the `migration_artifacts` directory in your
project. This directory is excluded from version control. It contains the
following:

- The migration plan and a summary of the migration.
- `before_screenshots` and `after_screenshots`, two directories which contain screenshots of the original UI and the migrated UI respectively.
- `visual_audit_report.md`, which lists each pair of screenshots, how similar they are, and the verdict.

The migrated code is Kotlin code in your project, which you review in the same
way as any other change. Before you commit the migrated code, do the following:

1. **Review the visual audit report.** Compare the screenshots yourself, and check any differences that the agent reported.
2. **Run your app.** Navigate to the migrated screen and check the states and interactions that the screenshot tests don't cover, such as animations and transitions.
3. **Check the code against your conventions.** Make sure that the composables use your app's theme and design system components, and that they follow your team's Compose conventions.
4. **If you used a feature flag, test both states of the flag.** When the Compose UI is fully rolled out, remove the flag, the original layout, and the View code.

If something isn't right, describe the problem to the agent in the same
conversation and ask it to fix the issue.

## Use a different agent

Views to Compose migration works with the built-in agent and with any agent that
you've added through Bring Your Own Agent. To add an agent, open **Settings \>
Tools \> AI \> Agents** . A migration starts with the agent that you last selected
in the **Agent** window, so select the agent that you want to use before you
start the migration.

To give the agent project-specific guidance for a migration, such as the design
system components to use, add the guidance to an [`AGENTS.md` file](https://developer.android.com/studio/gemini/agent-files.md.txt),
or comment on the migration plan.

## Limitations

Keep the following in mind when you use Views to Compose migration:

- **Gradle projects only.** The migration isn't available for projects that use other build systems.
- **Review is recommended.** The migration is designed to do most of the conversion and verification work, not to replace your review. Always review and test the migrated screen before you release it.
- **Visual verification covers the captured states.** The agent compares the states that the screenshot tests render. States that aren't captured can't be compared, and neither can motion such as animations and transitions.
- **The migration is intended to convert UI code.** While the agent will attempt to handle it, screens where business logic is implemented inside View classes or that depend on the internal behavior of Views might need to be refactored before you migrate them, or might need manual adjustment afterward.
- **Complex screens can take more than one pass.** For screens with a lot of interaction logic, you might need to work with the agent over several turns to complete the migration.

## Additional resources

To learn more about migrating to Compose, see the following guide pages:

- [Migrate XML views to Jetpack Compose](https://developer.android.com/develop/ui/compose/migrate/migrate-xml-views-to-jetpack-compose.md.txt)
- [Migration strategy](https://developer.android.com/develop/ui/compose/migrate/strategy.md.txt)
- [Interoperability APIs](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis.md.txt)
- [Other considerations](https://developer.android.com/develop/ui/compose/migrate/other-considerations.md.txt)
- [Agent Mode](https://developer.android.com/studio/gemini/agent-mode.md.txt)

If you use an agent outside of Android Studio, you can use the **Migrate XML
Views to Jetpack Compose** Android skill as a lighter-weight alternative for
simpler migrations. To install the skill from the Android CLI, run the following
command:

```bash
android skills add migrate-xml-views-to-jetpack-compose
```