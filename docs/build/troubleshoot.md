---
title: https://developer.android.com/build/troubleshoot
url: https://developer.android.com/build/troubleshoot
source: md.txt
---

> Documentation index: https://developer.android.com/build/llms.txt

If you're experiencing issues in your build, whether that's failures or
unexpected successes (such as tests that should fail but are passing), the
techniques in this guide can help you diagnose the problem.

## Debug your build and the Android Gradle plugin

Follow these steps to debug your build.

### 1. Set some breakpoints

Breakpoints can be set in your build scripts or in the source code of the
plugins running as part of your build. To set a breakpoint, click in the gutter
where you want the process to pause. Here's an example of a breakpoint set in a
`build.gradle.kts` script:
![Breakpoint set on the compose() line of a build.gradle.kts file.](https://developer.android.com/static/studio/images/build/troubleshoot/breakpoint.png) **Figure 1.** Breakpoint in the `build.gradle.kts` file.

To set a breakpoint in the code of a plugin such as AGP, navigate to AGP's code by
right-clicking a DSL component, such as `android {}`, then click
**Go To \> Declaration or Usages**. Android Studio will take you into a Kotlin DSL
generated accessor like this:

```kotlin
fun org.gradle.api.Project.`android`(configure: Action<com.android.build.gradle.internal.dsl.LibraryExtensionImpl>): Unit =
    (this as org.gradle.api.plugins.ExtensionAware).extensions.configure("android", configure)
```

From there, follow the same procedure by right-clicking `LibraryExtensionImpl` and clicking
**Go To \> Declaration or Usages**, and then set breakpoints anywhere of interest.

### 2. Find the **Execute Gradle Task** action

Open **Help \> Find Action** and find **Execute Gradle Task**.
![Execute Gradle Task highlighted in the Find Action results.](https://developer.android.com/static/studio/images/build/troubleshoot/execute-gradle-task.png) **Figure 2.** The **Execute Gradle Task** action.

### 3. Type in the task you want to debug

![The Run Anything dialog showing gradle in the command field.](https://developer.android.com/static/studio/images/build/troubleshoot/run-anything.png) **Figure 3.** The **Run Anything** field.

After opening **Execute Gradle Task** , type in the task you want to debug
(for example `testDebugUnitTest` or `assembleDebug`). If you want to debug
build configuration, it's important to use `--no-configuration-cache`, otherwise
Gradle will skip your breakpoint (along with the rest of the configuration phase)
during later builds in your session.

### 4. Enter debug mode and execute the task

To enter debug mode, hold the <kbd>Shift</kbd> key. Then to execute the task, press
<kbd>Enter</kbd>.

Wait for the debugger to stop at your breakpoint.

## Diagnose causes of build failures

If your build is failing in an unexpected way (test failures are expected), first
run the build again with the `--stacktrace` (or `-s`) option enabled:

```bash
./gradlew :app:assembleDebug --stacktrace
```

If the build fails with the stacktrace enabled, Gradle emits a stacktrace pinpointing
the failure.

## Distinguish build failures by build phase

The Gradle build lifecycle has
[three distinct phases](https://docs.gradle.org/current/userguide/build_lifecycle.html):
initialization, configuration, and execution:

1. In the initialization phase, Gradle detects projects and configures included builds. You can think of this as evaluating the settings files (`settings.gradle.kts` or `settings.gradle` files).
2. In the configuration phase, Gradle configures projects and builds the task graph. Think of this as evaluating all of your project's build scripts (`build.gradle` or `build.gradle.kts` files) and constructing a task graph from the task request you provided, for example by running `./gradlew app:assembleDebug`.
3. In the execution phase, Gradle schedules and executes the task graph.

When debugging a build failure, it is important to know during which phase the
failure occurred.

### Initialization failure: a build failure during execution of an included build

The following example showcases a build failure during the initialization phase of
your main build. And while it manifests during the initialization phase, it's
really just an execution-phase failure of an included build. For reference, an
included build looks like this in the `settings.gradle.kts` file:

```kotlin
pluginManagement {
  includeBuild("build-logic")
}
```

Gradle refers to such builds as
[composite builds](https://docs.gradle.org/current/userguide/composite_builds.html).
A composite build is a build that includes other builds; those builds are known
as included builds. See Gradle's documentation for more information and
examples.

In the following example, the included build has experienced a compilation failure.

    $ ./gradlew :help

    > Task :build-logic:convention:compileKotlin FAILED
    e: build-logic/convention/src/main/kotlin/com/example/AndroidLibraryConventionPlugin.kt:45:1 Function 'foo' must have a body.

    FAILURE: Build failed with an exception.

    * What went wrong:
    Execution failed for task ':build-logic:convention:compileKotlin' (registered by plugin class 'org.jetbrains.kotlin.gradle.plugin.KotlinPluginWrapper').
    > A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
       > Compilation error. See log for more details

### Execution failure: "Task ... FAILED"

One of the most common kinds of build failure is a task execution failure. In
this case, Gradle will tell you exactly which task failed. For example:

    > Task :mylibrary:compileDebugKotlin FAILED
    e: mylibrary/src/main/kotlin/com/mycompany/Foo.kt:24:8 Class 'Foo' is not abstract and does not implement abstract member:
    fun bar(): Bar

    FAILURE: Build failed with an exception.

    * What went wrong:
    Execution failed for task ':mylibrary:compileDebugKotlin' (registered by plugin 'com.android.internal.library').
    > A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
       > Compilation error. See log for more details

Execution-time failures are usually easier to spot because the console message
includes the specific task that failed.

In contrast, configuration-time failures are more diverse. They might still
include information about failed tasks, however, in the case where you have a
composite build and one of your included builds fails during *its* execution
phase. The following section provides some examples of configuration-time failures.

### Configuration failures

The following are examples of failures that happen during the configuration phase.

#### "Failed to apply plugin"

A key signal that a failure has occurred during the configuration phase is the
text "Failed to apply plugin", as in the following example:

    * What went wrong:
    An exception occurred applying plugin request [id: 'com.example.android.library']
    > Failed to apply plugin class 'AndroidLibraryConventionPlugin'.
       > Expected project ':foo'. Was ':mylibrary'.

This could happen if a plugin throws an exception in its `apply()` function
(that is, during its configuration).

#### "A problem occurred configuring project"

Another key signal that the failure occurred during the configuration phase is
"A problem occurred configuring project", as in the following example:

    * What went wrong:
    A problem occurred configuring project ':mylibrary'.
    > Cannot query the value of property 'namespace' because configuration of project ':mylibrary' has not completed yet.

#### "Task with name ... not found"

Yet another way a build may fail during the configuration phase is when you try
to configure a task that doesn't exist (or doesn't exist yet):

    FAILURE: Build failed with an exception.

    * Where:
    Build file 'mylibrary/build.gradle.kts' line: 30

    * What went wrong:
    Task with name 'test' not found in project ':mylibrary'.

The signal here is the failure message specifies the error occurred on line 30
of a build script.

#### "Could not determine the dependencies of task ..."

A common way for builds to fail is a "variant-matching error." The following example
demonstrates the common case where an app module defines in the `app/build.gradle.kts`
file a build type with no matching build type in library modules, and also no defined
`matchingFallbacks`.

```kotlin
android {
  flavorDimensions += "element"
  productFlavors { create("fire") { dimension = "element" } }
  buildTypes { create("staging") {} }
}
```

    $ ./gradlew app:assembleFireStaging

    * What went wrong:
    Could not determine the dependencies of task ':app:compileFireStagingKotlin'.
    > Could not resolve all dependencies for configuration ':app:fireStagingCompileClasspath'.
       > Could not resolve project ':core'.
         Required by:
             project ':app'
          > The consumer was configured to find a library for use during compile-time, preferably optimized for Android, as well as attribute 'com.android.build.api.attributes.AgpVersionAttr' with value '9.3.1', attribute 'com.android.build.api.attributes.BuildTypeAttr' with value 'staging', attribute 'com.android.build.api.attributes.ProductFlavor:element' with value 'fire', attribute 'org.jetbrains.kotlin.platform.type' with value 'androidJvm'. There are several available matching variants of project ':core'

A possible solution for this specific situation is to define `matchingFallbacks`:

```kotlin
android {
  flavorDimensions += "element"
  productFlavors { create("fire") { dimension = "element" } }
  buildTypes { create("staging") { matchingFallbacks += listOf("debug", "release") } }
}
```

However, this is only one example, and there are many ways in which dependency
resolution can fail due to variant selection. See
[Variant Selection and Attribute Matching](https://docs.gradle.org/current/userguide/variant_aware_resolution.html)
in the Gradle user guide for more information.

## Investigate build issues involving the configuration phase

As with execution-phase failures, there are many ways a build can fail during
configuration. And similarly, there are many ways a build can do the wrong
thing without failing, due to configuration-time issues. Methods to debug and
understand such issues are widely varied. The following are some common ways to learn
more about what's happening during your build.

### More verbose console

Sometimes you need to see more clearly which tasks are running in your
build, perhaps to help pinpoint potential trouble spots.

```bash
$ ./gradlew :mylibrary:assembleDebug --console=verbose
```

By default, Gradle's
[console format](https://docs.gradle.org/current/userguide/command_line_interface.html#sec:command_line_customizing_log_format)
is "rich". Setting it to "verbose" maintains the rich progress bar and color
formatting, but prints each task on its own line without overwriting, letting
you clearly see which tasks were included in the build, and their status
(success, up-to-date, from-cache, and so on).

### More verbose logging

You can run your build with more verbose
[logging levels](https://docs.gradle.org/current/userguide/logging.html).
The default value is "lifecycle." The following are some examples.

Using `--info` is one step up from the default `--lifecycle` level and includes, for
example, the reason tasks were considered up to date or not.

```bash
$ ./gradlew :mytask --info
```

The `--debug` flag provides the most verbose log level, but can flood the terminal with more
output than can easily be buffered. If this happens to you, consider piping your
build through `tee`.

```bash
$ ./gradlew :mytask --debug

# or

$ ./gradlew :mytask --debug | tee output.txt
```

### Inspect Gradle daemon logs

The Gradle daemon process has its own logs, separate from those of your builds.
If you think you're experiencing issues with the daemon itself, you can inspect
its logs. They're stored in your Gradle user home in the `daemon/`
subdirectory. For example:

    ~/.gradle/daemon/9.7.0/daemon-13193.out.log
    ~/.gradle/daemon/9.7.0/daemon-1617.out.log
    ...

Where the logs path is
`$GRADLE_USER_HOME/daemon/gradle-version/daemon-pid.out.log`.
You can see the PID of all running Gradle daemons by running the following:

    $ ./gradlew --status

      PID STATUS   INFO
     13193 IDLE     9.7.0
     1617 IDLE     9.7.0
     25670 STOPPED  (by user or operating system)

## Investigate build issues involving the execution phase

There are many ways a build can fail during execution. The following guide
focuses on tasks that produce stale outputs, which is a common one.

If your build is failing during execution, or (even worse) not failing but
producing invalid output, you might want to investigate what's going on. A common
failure mode involves Gradle tasks with underdefined inputs. In this case, a
real "input" to the task might change, but because the task definition doesn't
define that input as such, Gradle might skip execution of the task and consider
it either up to date or pull it from the build cache. In either case, you have a
stale output. Here are some techniques for validating this hypothesis in your
own builds, and either resolving them or writing good bug reports.

For demonstration purposes, imagine this is your task:

```kotlin
@CacheableTask
abstract class BadTask : DefaultTask() {

  @get:Optional
  @get:Option(option = "yes", description = "")
  @get:Input
  abstract val yesOrNo: Property<String>

  @get:OutputFile abstract val output: RegularFileProperty

  @TaskAction fun action() {
    val isCi = System.getenv("CI") != null
    val yes = yesOrNo.getOrElse("false").toBoolean() xor isCi

    logger.quiet("CI: $isCi")
    logger.quiet("YES: $yes")

    val output = output.get().asFile
    output.writeText(yes.toString())
  }
}

tasks.register<BadTask>("badTask") {
  output.set(layout.buildDirectory.file("badtask"))
}
```

Now run this task twice:

    $ ./gradlew :badTask --yes true

    > Task :badTask
    CI: false
    YES: true

    BUILD SUCCESSFUL in 497ms
    1 actionable task: 1 executed

    $ CI=true ./gradlew :badTask --yes true
    BUILD SUCCESSFUL in 267ms
    1 actionable task: 1 up-to-date

The task is up to date despite the fact that its behavior "should" change, based
on the presence of the environment variable. In this simplified case, it's clear
that the environment variable is an input---but one that is not specified.
Therefore, Gradle ignores it for purposes of determining a task's up-to-date
status.

So, the first step is to run a suspect task twice, varying one or more of its
inputs. If the task is up to date on the second execution, it probably has
underspecified inputs. You can confirm that with one more test, this time adding
the `--rerun` flag.

    $ CI=true ./gradlew :badTask --yes true --rerun

    > Task :badTask
    CI: true
    YES: false

    BUILD SUCCESSFUL in 316ms
    1 actionable task: 1 executed

By including
[`--rerun`](https://docs.gradle.org/current/userguide/command_line_interface.html#sec:rerun_tasks),
you tell Gradle to rerun just that task, and the task has the expected
output.

> [!NOTE]
> **Note:** The `--rerun` flag is different from the `--rerun-tasks` CLI flag, which tells Gradle to rerun all tasks. If you have an idea which specific task is causing the trouble, using `--rerun` is faster.

Because the task is cacheable, this issue can also manifest across entirely
separate environments. One machine might push an entry into the remote build cache
when `CI` is not present, and another machine might download that entry and reuse
it, even when in its case `CI` is present.

The solution in this case is to add the code as shown in this snippet:

```kotlin
abstract class BetterTask : DefaultTask() {
  // Add this
  @get:Input abstract val ci: Property<Boolean>

  @TaskAction fun action() {
    // Add this
    val isCi = ci.get()
    ...
  }
}

tasks.register<BetterTask>("betterTask") {
  // Add this
  ci.set(providers.environmentVariable("CI").isPresent)
  ...
}
```

This is a simple example but the concept is broadly applicable. There are many
ways in which tasks can be "stale" due to under-specified inputs. Another common
example is untracked accesses of system properties (`System.getProperty()` or
`System.getProperties()`). These accesses can even be somewhat "hidden" if your
Gradle task is shelling out or launching a Java binary. In such cases,
your task should specify the inputs even though they're not obviously used in
the task action itself. Here's an example:

```kotlin
abstract class MyJavaExecTask @Inject constructor(
  private val execOps: ExecOperations,
) : DefaultTask() {
  @get:Input abstract val user: Property<String>
  @get:Input abstract val port: Property<Int>

  @TaskAction fun action() {
    // shell out to system process (bash, etc.)
    // imagine this uses the `USER` environment variable
    execOps.exec { /* ... */ }

    // launch Java program
    // imagine this uses the `PORT` system property
    execOps.javaexec { /* ... */ }
  }
}

tasks.register<MyJavaExecTask>("javaExecTask") {
  user.set(providers.environmentVariable("USER"))
  port.set(providers.systemProperty("PORT").map { it.toInt() })
}
```

In each case, there's a property sourced from the external environment (an
environment variable or Java system property), that isn't directly used in the
task body, but is used in the programs the task launches. These properties must
be tracked as task inputs or else Gradle will consider the tasks up to date even
when the properties change.

## File an issue

If you encounter issues with the Android Gradle plugin, try the following
actions:

- Check whether your issue is listed in the [Android Studio troubleshooting guide](https://developer.android.com/studio/troubleshoot.md.txt) or the [known issues](https://developer.android.com/studio/known-issues.md.txt). Those pages list known issues and workarounds.
- If your issue persists, [file a bug](https://issuetracker.google.com/issues/new?component=192708&template=2468046).