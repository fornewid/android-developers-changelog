---
title: https://developer.android.com/health-and-fitness/health-connect
url: https://developer.android.com/health-and-fitness/health-connect
source: md.txt
---

> Documentation index: https://developer.android.com/health-and-fitness/health-connect/llms.txt

![](http://developer.android.com/static/images/health-connect/health-connect.svg)

### Health Connect: simplify connectivity between apps

Health and fitness apps record valuable data, including medical records. With permission from your users, you can unlock the full potential of this data by combining it to generate powerful insights. [Get started with Health Connect](http://developer.android.com/health-and-fitness/guides/health-connect/develop/get-started)

## Health \& Fitness data types

Health Connect stores and structures health and fitness data. It also accounts for how different data types are measured. These data types include heart rate measurements taken immediately, step count taken over time, and sleep data taken in sessions. [See data types](http://developer.android.com/health-and-fitness/guides/health-connect/plan/data-types)

### [Measure skin temperature](http://developer.android.com/health-and-fitness/guides/health-connect/develop/skin-temperature)

Health Connect provides a skin temperature data type to measure peripheral body temperature. This measurement is a particularly useful signal for detecting sleep quality, reproductive health, and the potential onset of illness. [Measure skin temperature](http://developer.android.com/health-and-fitness/guides/health-connect/develop/skin-temperature)

### [Add exercise routes](http://developer.android.com/health-and-fitness/guides/health-connect/develop/exercise-routes)

Exercise routes allow users to track a GPS route for associated exercise activities and share maps of their workouts with other apps. [Add exercise routes](http://developer.android.com/health-and-fitness/guides/health-connect/develop/exercise-routes)

### [Track mindfulness](http://developer.android.com/health-and-fitness/guides/health-connect/develop/mindfulness)

Health Connect provides a mindfulness data type to measure various aspects of mental health, such as stress and anxiety. Mindfulness is a data type that is part of overall wellness in Health Connect. [Track mindfulness](http://developer.android.com/health-and-fitness/guides/health-connect/develop/mindfulness) ![](http://developer.android.com/static/images/health-and-fitness/medical-records.png)

### Medical records

The Medical Records feature extends Health Connect to include basic medical data in the Fast Healthcare Interoperability Resources (FHIR®) format. It provides APIs for applications to read and write medical data, along with a user interface for browsing the data and managing permissions. [Learn more](http://developer.android.com/health-and-fitness/guides/medical-records)

## Functionalities

Functionalities

### [CRUD operations on record and data synchronization](http://developer.android.com/health-and-fitness/guides/health-connect/plan/architecture)

The platform provides standard insert, update, and delete functions for recorded data. Health Connect also includes functionality that allows client apps to synchronize data out of Health Connect. [See an overview](http://developer.android.com/health-and-fitness/guides/health-connect/plan/architecture) Functionalities

### [Android compatibility](http://developer.android.com/health-and-fitness/guides/health-connect/plan/availability)

Health Connect is compatible with Android SDK version 28 (Pie) and higher. The SDK allows client apps to determine whether the Health Connect API is on the user's Android-powered device. If it isn't, Health Connect triggers an availability check to determine whether the user's device is compatible. [Check compatibility](http://developer.android.com/health-and-fitness/guides/health-connect/plan/availability) Functionalities

### [Reading with Health Connect](http://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data#read-data)

Enable applications to continuously access a user's health data, even when the app is running in the background. This ensures uninterrupted access for analysis, synchronization, and utilization, offering a seamless health tracking experience. [Read data](http://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data#read-data)

## Videos

[Video](https://www.youtube.com/watch?v=LrTEGcjb1xo)

### [Mo's Story: Starting Families](https://www.youtube.com/watch?v=LrTEGcjb1xo)

Learn how Health Connect can help users manage their reproductive health data. [Watch](https://www.youtube.com/watch?v=LrTEGcjb1xo) [Video](https://www.youtube.com/watch?v=d14GVcnbTeo)

### [Introducing new APIs for health and fitness in Health Connect by Android](https://www.youtube.com/watch?v=d14GVcnbTeo)

Learn about the new Health Connect APIs. [Watch](https://www.youtube.com/watch?v=d14GVcnbTeo) [Video](https://www.youtube.com/watch?v=C2I4OymO3S4)

### [Managing permissions in Health Connect](https://www.youtube.com/watch?v=C2I4OymO3S4)

Learn how to manager permissions in Health Connect. [Watch](https://www.youtube.com/watch?v=C2I4OymO3S4) [Video](https://www.youtube.com/watch?v=NAx7Gv_Hk7E)

### [Reading and writing in Health Connect](https://www.youtube.com/watch?v=NAx7Gv_Hk7E)

Learn how to read and write data in Health Connect. [Watch](https://www.youtube.com/watch?v=NAx7Gv_Hk7E) [Video](https://www.youtube.com/watch?v=yGAlBTTX9R4)

### [Tips for a great Health Connect integration](https://www.youtube.com/watch?v=yGAlBTTX9R4)

Need help integrating Health Connect with your app? Watch this video to learn some tips. [Watch](https://www.youtube.com/watch?v=yGAlBTTX9R4)

## News

[![](http://developer.android.com/static/images/health-and-fitness/community/newsletters/2025/05/health-and-fitness-may-2025-newsletter.png)](http://developer.android.com/health-and-fitness/community/newsletters/2025/05.md.txt)

### [Health \& Fitness Google Developer Newsletter May 2025](http://developer.android.com/health-and-fitness/community/newsletters/2025/05.md.txt)

We shipped our first Health \& Fitness Google Developer Newsletter! Learn about new features, updates, and community events in the newsletter. [Read more](http://developer.android.com/health-and-fitness/community/newsletters/2025/05.md.txt) [![](http://developer.android.com/static/images/health-and-fitness/community/android-health-updates.png)](https://android-developers.googleblog.com/2025/03/health-connect-jetpack-sdk-now-in-beta.html)

### [Unlock deeper health insights: Health Connect Jetpack SDK is now in beta and new feature updates](https://android-developers.googleblog.com/2025/03/health-connect-jetpack-sdk-now-in-beta.html)

We're excited to announce significant Health Connect updates like the Jetpack SDK Beta, new datatypes and new permissions that will enable richer, more insightful app functionalities. [Learn more](https://android-developers.googleblog.com/2025/03/health-connect-jetpack-sdk-now-in-beta.html)

## Health Connect Jetpack Library 1.1.0 is now stable

We are excited to announce that the Health Connect Jetpack library has reached its 1.1.0 stable release. This milestone provides developers with the confidence and reliability needed to build production-ready health and fitness experiences at scale. [View release notes](http://developer.android.com/jetpack/androidx/releases/health-connect.md.txt)

### [Connect with us](https://services.google.com/fb/forms/HealthDevNewsSignup)

Sign up for the Health \& Fitness developer newsletter and get the latest news and updates straight to your inbox. [Sign up](https://services.google.com/fb/forms/HealthDevNewsSignup)