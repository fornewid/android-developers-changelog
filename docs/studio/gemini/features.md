---
title: https://developer.android.com/studio/gemini/features
url: https://developer.android.com/studio/gemini/features
source: md.txt
---

> Documentation index: https://developer.android.com/studio/llms.txt

AI in Android Studio includes features for every step of the development
process. The following table lists some of the key features available to help
power your workflow. AI in Android Studio is a rapidly developing space, so also
check Android Studio's [stable release notes](https://developer.android.com/studio/releases.md.txt) and [preview release
notes](https://developer.android.com/studio/preview/features) for the latest updates.

| Category | Feature | Description | Docs |
|---|---|---|---|
| Agent Mode | Create a new project | Go from an idea to an app prototype quickly with the help of AI. | [Create a new project with AI](https://developer.android.com/studio/gemini/create-a-new-project-with-ai.md.txt) |
| Agent Mode | Parallel conversations | Run multiple Agent Mode conversations in parallel to multitask effectively inside the IDE. | [Agent Mode](https://developer.android.com/studio/gemini/agent-mode.md.txt#parallel-conversations) |
| Agent Mode | Add an API key | Add an API key to expand the context window and get even higher quality responses. <br /> Only applicable to users on the default model of the no-cost tier. | [Add your own Gemini API key](https://developer.android.com/studio/gemini/add-api-key.md.txt) |
| Agent Mode | Add an MCP server | Interact with external tools and extend knowledge and capabilities using the Model Context Protocol (MCP). | [Add an MCP server](https://developer.android.com/studio/gemini/add-mcp-server.md.txt) |
| Agent Mode | Add a remote MCP server | Connect to an MCP server without having to install and maintain it yourself. | [Add an MCP server](https://developer.android.com/studio/gemini/add-mcp-server.md.txt) |
| Agent Mode | `AGENTS.md` file support | Define preferences for the agent's responses to your queries in one or more Markdown files that are part of your codebase. Instructions defined in `AGENTS.md` files are IDE-independent. | [Customize the agent using `AGENTS.md` files](https://developer.android.com/studio/gemini/agent-files.md.txt) |
| Agent Mode | Manage permissions | You can manage specific permissions for the agent, giving you granular control over your workspace. | [Manage permissions in Agent Mode](https://developer.android.com/studio/gemini/permissions.md.txt) |
| Agent Mode | Access the Android Knowledge Base | Access fresh, authoritative documentation to help you develop high-quality apps. | [Android Knowledge Base](https://developer.android.com/studio/gemini/access-helpful-resources.md.txt#android-knowledge-base) |
| Agent Mode | Agent Web Search | Conduct real-time web searches to access fresh information. | [Agent Web Search](https://developer.android.com/studio/gemini/access-helpful-resources.md.txt#agent-web-search) |
| Agent Mode | Extend the agent with skills | Skills let you enhance the agent's capabilities with specialized expertise and custom workflows. | [Extend the agent with skills](https://developer.android.com/studio/gemini/skills.md.txt) |
| Agent Mode | Interact with the connected device | The AI agent in Android Studio has access to tools to deploy an app to the connected device, inspect what is currently shown on the screen, take screenshots, check Logcat for errors, and interact with the running app. | [Test and verify changes on a device](https://developer.android.com/studio/gemini/agent-mode.md.txt#use-cases) |
| Agent Mode | Local third-party models | Choose an LLM locally installed on your computer to power the AI functionality in Android Studio. | [Use a local LLM](https://developer.android.com/studio/gemini/use-a-local-model.md.txt) |
| Agent Mode | Remote third-party models | Choose an LLM from a remote model provider to power the AI functionality in Android Studio. | [Use a remote LLM](https://developer.android.com/studio/gemini/use-a-remote-model.md.txt) |
| Code | Next Edit Prediction | Proactively suggests edits elsewhere in your codebase based on your recent changes. | [Next Edit Prediction](https://developer.android.com/studio/gemini/next-edit-prediction.md.txt) |
| Code | Update dependencies | Update dependencies and iteratively resolve build errors along the way. | [Update dependencies with the agent](https://developer.android.com/studio/releases.md.txt#update-dependencies) |
| Code | Generate unit tests | The agent can generate comprehensive, compilable unit tests for your Kotlin and Java code, including `setUp` methods, mock initialization, and individual test cases. | [Generate unit tests](https://developer.android.com/studio/gemini/generate-unit-tests.md.txt) |
| Code | Journeys for Android Studio | Write end-to-end functional tests, called journeys, by describing the steps and assertions using natural language. The agent converts your steps into actions that it performs on your app. | [Journeys for Android Studio](https://developer.android.com/studio/gemini/journeys.md.txt) |
| Compose | Compose preview generation | The agent can automatically generate Compose previews, including mock data for preview parameters, for a specific composable or all composables in a file. | [Generate Compose previews](https://developer.android.com/studio/gemini/generate-compose-previews.md.txt) |
| Compose | Transform UI | Use natural language to update your app UI directly from the Compose preview panel. | [Transform UI](https://developer.android.com/studio/gemini/transform-ui.md.txt) |
| Compose | New UI from a design mock | Generate Compose code directly from a design mock. | [Generate UI with image attachment](https://developer.android.com/studio/gemini/generate-ui-with-images.md.txt) |
| Compose | Match UI to a target image | Make your UI match a reference design, when you already have an initial UI created. | [Generate UI with image attachment](https://developer.android.com/studio/gemini/generate-ui-with-images.md.txt) |
| Compose | Fix UI quality issues | Find and fix issues to improve your UI quality and accessibility. | [Find and fix UI quality issues](https://developer.android.com/studio/gemini/generate-ui-with-images.md.txt#fix-ui-quality) |
| Android-powered integrations | Analyze crashes with App Quality Insights | Use the agent to analyze your App Quality Insights crash reports, generate insights, provide a crash summary, and (when possible) recommend next steps, including sample code and links to relevant documentation. | [Analyze crashes with App Quality Insights](https://developer.android.com/studio/gemini/analyze-crashes-with-aqi.md.txt) |
| Android-powered integrations | Analyze runtime errors with Logcat | The agent helps you understand and resolve errors from the Logcat window, streamlining your debugging process. When your app throws an error or exception, click "Fix with AI" to get immediate explanations and actionable suggestions without leaving the IDE. | [Analyze runtime errors with Logcat](https://developer.android.com/studio/gemini/analyze-runtime-errors-with-logcat.md.txt) |
| Android-powered integrations | Get help with build and sync errors | The agent understands Gradle build and sync errors. When errors occur, click the "Fix with AI" link in the build output to help you diagnose and fix the problems. |   |
| Privacy and security | Configure context sharing | Configure which files specifically are shared with the agent using `.aiexclude` files. | [Configure context sharing](https://developer.android.com/studio/gemini/aiexclude.md.txt) |
| Privacy and security | Logging | Collect Gemini activity in Cloud Logging, including prompts and responses and metadata such as lines of code accepted by the user. <br /> Business tier subscribers only. | [Access Gemini Enterprise usage audit logs with Cloud Logging](https://docs.cloud.google.com/gemini/enterprise/docs/set-up-usage-audit-logs) |
| Privacy and security | VPC service controls | Establish a secure and controlled environment for coding to protect sensitive data and intellectual property. <br /> Business tier subscribers only. | [Secure your app with VPC Service Controls](https://docs.cloud.google.com/gemini/enterprise/docs/use-vpc-service-controls) |
| Privacy and security | Productivity metrics | Track your team's usage of Gemini and the impact it's had on your work, including metrics such as the rate of acceptance of code recommendations. <br /> Business tier subscribers only. | [View and export analytics data](https://docs.cloud.google.com/gemini/enterprise/docs/view-analytics) |