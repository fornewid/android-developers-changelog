---
title: https://developer.android.com/blog/posts/streamline-user-journeys-with-verified-email-via-credential-manager
url: https://developer.android.com/blog/posts/streamline-user-journeys-with-verified-email-via-credential-manager
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Streamline User Journeys with Verified Email via Credential Manager

3 min read ![](https://developer.android.com/static/blog/assets/Streamline_user_animation_V02_Strapi_abd12985d7_Z2uVN2E.webp) 22 Apr 2026 [![View Niharika Arora's profile](https://developer.android.com/static/blog/assets/niharika_2910f6d612_Z1FQFmj.webp)](https://developer.android.com/blog/authors/niharika-arora.md.txt)[![View Jean-Pierre Pralle's profile](https://developer.android.com/static/blog/assets/Jean_Pierre_Pralle_2bf889a65a_2iNrsg.webp)](https://developer.android.com/blog/authors/jean-pierre-pralle.md.txt) [Niharika Arora](https://developer.android.com/blog/authors/niharika-arora.md.txt) \& [Jean-Pierre Pralle](https://developer.android.com/blog/authors/jean-pierre-pralle.md.txt) In the modern digital landscape, the first encounter a user has with an app is often the most critical. Yet, for decades, this initial interaction has been hindered by the friction of traditional verification methods. Today, we're excited to announce a [new verified email credential issued by Google](https://developer.android.com/identity/digital-credentials/email-verification.md.txt), which developers can now retrieve directly from Android's Credential Manager Digital Credential API.

### **The Problem: Authentication Friction in the Modern Era**

The "current era" of authentication is defined by a trade-off between security and convenience. To ensure that a user owns the email address they provide, you typically rely on One-Time Passwords (OTPs) or "magic links" sent by email or SMS.

While effective, these traditional steps introduce significant hurdles:

- **Context switching**: Users must leave the app, open their inbox or messaging app, find the code, and return, a process where many potential users simply drop off.
- **Delivery issues**: While Emails are free, they can be delayed or diverted to spam folders..
- **Onboarding friction**: Every extra second spent in the "verification loop" is a second where a user might lose interest, directly impacting conversion rates.

### **The Solution: Seamless, Verified Email**

Google now issues a cryptographically verified email credential directly to Android devices. This verified email credential is delivered through the [Credential Manager API](https://developer.android.com/identity/credential-manager.md.txt), which is Android's implementation of the [W3C's Digital Credential API](https://www.w3.org/TR/digital-credentials/) standard.

For users, this completely removes the need to manually verify their email through external channels. For developers, the API securely delivers these verified user claims for any scenario whether you are building an account creation flow, a recovery process, or a high-risk step-up authentication.

While this specific verified email address is sourced securely from the user's Google Account on their device, the underlying Digital Credentials API is issuer-agnostic. This fosters an open ecosystem, allowing any holder of a digital credential with an email claim to offer that verification to your app.

### **User Experience**

The beauty of this API lies in its simplicity for the end user. Instead of hunting for OTP codes, the experience is integrated directly into the Android OS:

1. **Initiation:** The process begins when a user focuses on an email input field or taps a "Sign up" or "Recover account" button. You can also initiate the process on page load.
2. **Transparency**: A native Android bottom sheet appears, clearly detailing exactly what data is being requested (for example, user's verified email address).
3. **One-tap consent**: The user simply taps "Agree and continue" to share the data.
4. **Immediate progress** : Once consent is given, the app receives the data instantly. For sign-up or account recovery flows, you can then seamlessly transition the user into passkey creation, ensuring:
   1. Users do not have to enter any user information manually, as compared to the traditional username/password registration.
   2. Their next login is even faster and more secure.

### **Use case 1. Sign up**

Accelerate onboarding by fetching a verified email the moment the user taps "Sign up". We strongly recommend you pair the verified email retrieval with passkey creation, also part of the Credential Manager API:
![](https://developer.android.com/static/blog/assets/Use_Case1_01f7f551f9_2tddfP.webp)

*Note: You can also fetch other unverified fields such as a user's given name, family name, name, profile picture and the hosted domain connected with the verified email.*

### **Use case 2. Account recovery**

Eliminate the frustration of users hunting for recovery codes in their spam folders by allowing them to recover their account using the verified email securely stored on their device:
![](https://developer.android.com/static/blog/assets/Use_Case2_65aec97666_1ejNY4.webp)

### **Use case 3. Re-authentication for sensitive actions**

Protect sensitive user actions, such as changing settings or updating profile details, by requiring a quick re-authentication step. Instead of an OTP, you can provide a low-friction verification using the device's verified email:
![](https://developer.android.com/static/blog/assets/Use_Case3_ea0ca9b117_Wt18Y.webp)

### **Important Considerations**

As you design your authentication architecture around the Digital Credentials API, keep the following details in mind:

- **Account support**: For the specific email credential issued by Google, only regular consumer Google Accounts are supported (Workspace and supervised accounts are currently not supported). Keep in mind that the Credential Manager API itself is issuer-agnostic, meaning other identity providers can issue credentials with their own account support policies.
- **Other user data:** Beyond email, you can request the user's given name, family name, full name, and profile picture. However, note that only the email is verified by Google.
- **Auto verify your @gmail accounts:** The API provides verified emails for all consumer Google Accounts. We recommend auto-verifying @gmail.com users and routing custom domains to your existing verification flow - for example, an OTP flow. This ensures you maintain long-term access for external domains not directly managed by Google.
- **Complementary to Sign in with Google** : While both the new verified email credential \& Sign in with Google API provides a verified email, the choice depends on the intended user experience:
  - **Use Sign in with Google** when your users want to create a federated login session.
  - **Use Verified Email** when your users want to sign in traditionally with a username/password or passkey but want to auto-verify the email address without the manual chore of an OTP.

### **Conclusion and Next steps**

By integrating [the new verified email via Credential Manager API](https://developer.android.com/identity/digital-credentials/email-verification.md.txt), you can drastically reduce onboarding friction and provide users with a more streamlined, secure authentication journey. This represents a shift toward a future where "verification" is no longer a manual chore for the user, but a seamless, integrated part of the native mobile experience.

Ready to see how this fits into your own app? To get started, update your project to the latest Credential Manager API and explore our [Integration Guide](https://developer.android.com/identity/digital-credentials/email-verification.md.txt). We encourage you to explore how this streamlined verification can simplify your critical user journeys from optimizing account creation, to enhancing re-authentication flows.
Written by:

-

  ## [Niharika Arora](https://developer.android.com/blog/authors/niharika-arora.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/niharika-arora) ![View Niharika Arora's profile](https://developer.android.com/static/blog/assets/niharika_2910f6d612_Z1FQFmj.webp) ![View Niharika Arora's profile](https://developer.android.com/static/blog/assets/niharika_2910f6d612_Z1FQFmj.webp)
-

  ## [Jean-Pierre Pralle](https://developer.android.com/blog/authors/jean-pierre-pralle.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/jean-pierre-pralle) ![View Jean-Pierre Pralle's profile](https://developer.android.com/static/blog/assets/Jean_Pierre_Pralle_2bf889a65a_2iNrsg.webp) ![View Jean-Pierre Pralle's profile](https://developer.android.com/static/blog/assets/Jean_Pierre_Pralle_2bf889a65a_2iNrsg.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/passkeys_Credential_27ba66338c_Z1W7Rjo.webp) [![View Niharika Arora's profile](https://developer.android.com/static/blog/assets/niharika_2910f6d612_Z1FQFmj.webp)](https://developer.android.com/blog/authors/niharika-arora.md.txt)[![View Vinisha Athwani's profile](https://developer.android.com/static/blog/assets/Vinisha_Athwani_e54ba64bd3_ZMd6UB.webp)](https://developer.android.com/blog/authors/vinisha-athwani.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Best practices for migrating users to passkeys with Credential Manager](https://developer.android.com/blog/posts/best-practices-for-migrating-users-to-passkeys-with-credential-manager.md.txt)

  [Niharika Arora](https://developer.android.com/blog/authors/niharika-arora.md.txt), [Vinisha Athwani](https://developer.android.com/blog/authors/vinisha-athwani.md.txt)


  For Android developers, the Credential Manager API helps you guide your users towards using passkeys while ensuring continued support for traditional sign-in mechanisms, such as passwords.
  September 4, 2025 6 min read
- ![](https://developer.android.com/static/blog/assets/blog_hero_2000x1000_f8bfada59e_ZCw5m0.webp) [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Catching Jetpack Compose performance gotchas with your AI coding agent](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent.md.txt)

  [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)


  On a modern 120 Hz Android phone, your app gets roughly 8.3 milliseconds to produce each frame. Meet that metric every time and everything feels smooth. Miss it, and your users feel the stutter right away.
  December 15, 2026 10 min read
- ![](https://developer.android.com/static/blog/assets/ABL_167_Strapi_264096a359_1cAtKp.webp) [![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp)](https://developer.android.com/blog/authors/dohyun-kim.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Vulkan: The Essential Standard for High-Performance Android Gaming](https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming.md.txt)

  [Dohyun Kim](https://developer.android.com/blog/authors/dohyun-kim.md.txt)


  Vulkan is not just a replacement for older APIs; it is a fundamental shift in how software communicates with graphics hardware. By shifting direct control from the driver to the application, Vulkan empowers developers to unlock key advantages.
  December 2, 2026 5 min read
- ![](https://developer.android.com/static/blog/assets/1109_ABL_160_Ship_smarter_keep_rules_How_library_providers_can_unblock_app_level_DEX_code_optimization_1_44aba4f3cd_1kr2I.webp) [![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Ship smarter keep rules: How library providers can unblock app-level DEX code optimization](https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization.md.txt)

  [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)


  As Android app and library developers, we all strive for the same goal: performant apps that provide a smooth user experience. A major part of that involves R8, Android's app optimizer. R8 improves app performance by removing unused code, and optimizing and obfuscating the rest.

  November 17, 2026 6 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)