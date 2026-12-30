---
title: https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era
url: https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Securing Android's network connections for the quantum era

3 min read ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) 29 Dec 2026 3 Authors [Bram Bonné,](https://developer.android.com/blog/authors/bram-bonne.md.txt) [Sebastian Poreba,](https://developer.android.com/blog/authors/sebastian-poreba.md.txt) [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) We are upgrading Android's network stack to be quantum-resistant to help protect users against [future quantum computing threats](https://blog.google/security/post-quantum-security-on-android/). Here is what is planned:

- Roll out hybrid post-quantum key exchange (X25519MLKEM768) as the preferred TLS 1.3 key exchange mechanism on supported Android 12 and higher devices through January 2027 and update the classical fallback order to prefer P-384 ahead of X25519 and P-256
- Phase out trust in public Certificate Authority (CA) root and intermediate certificates using ECDSA P-256 (leaf certificates remain accepted) shortly after [Chrome's transition](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- Add support for private ML-DSA trust anchors in early 2027, and a post-quantum trust store based on Merkle Tree Certificates (MTCs) later in the year

## What this means for Android users

When an app transmits sensitive data (such as credentials, messages, or financial details), encrypted connections help ensure confidentiality (keeping traffic private) and authenticity (verifying the server identity).

Recent [discussions](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) have raised concerns over weaknesses in algorithms meant to protect both authenticity and confidentiality, but proactive actions by Android and app developers will help protect users. Recorded traffic could be decrypted years later ("store now, decrypt later"), and classical server signatures could eventually be forged. Enabling hybrid key exchange (X25519MLKEM768) helps protect confidentiality, while adding ML-DSA support prepares Android for quantum-resistant authentication. Android will also fall back to stronger classical policies, preferring P-384 and distrusting P-256 public CA roots and intermediates, as a safety net for servers that don't yet support post-quantum cryptography.

On supported Android 12 and higher devices, these safeguards roll out automatically without requiring setting changes from users, helping protect apps using the default network stack as server support expands.

## What app developers should do

WebView, HttpEngine, Cronet, and Chrome rolled out [ML-KEM support in 2024-2025](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html) as the preferred key exchange mechanism. The change to the elliptic-curve prioritization to prefer P-384 ahead of X25519 and P-256 is in the early stage of rollout.

For Conscrypt-based surfaces like HttpsURLConnection or common third-party embedded HTTP clients like OkHttp in their default TLS configuration, ML-KEM support and P-384 prioritization are targeted to roll out in January 2027 through Google Play system updates.

App developers should verify that their servers, CDNs, load balancers, and TLS-terminating endpoints are RFC 9846 (TLS 1.3) compliant and correctly handle multi-packet TLS ClientHello messages (split across multiple TCP segments, as well as larger QUIC Initial packets). They should also verify the servers and firewalls (with focus on bot protection and DoS protection solutions) correctly support changing key exchange groups and signature algorithms. The default key exchange mechanism order in Conscrypt is planned to change from X25519, P-256, P-384 toX25519MLKEM768, P-384, X25519, P-256 in January 2027.

Android plans to distrust public P-256 root and intermediate certificates shortly after [Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)'s transition in March 2027. To prepare, ensure that your server certificate chains don't rely on ECDSA P-256 public CA certificates (root or intermediate). Migrate to P-384 ECDSA or RSA chains. If you choose P-384 and need compatibility with older devices that don't support it (such as those running Android 7.0), also serve an RSA chain. Avoid static certificate or root pinning that blocks CA rotation or future MTCs. ECDSA P-256 leaf certificates remain accepted, but we strongly encourage migrating them to P-384 as well. Private trust anchor support for ML-DSA is also targeted for early 2027.

Recommended steps for Android app developers:

- Enroll a test device in the [Google system services public beta](https://developers.google.com/android/guides/beta-program) and test TLS changes in January ahead of broad rollout.
- Work with your backend and CDN owners to deploy X25519MLKEM768 key exchange, since both server and client support are needed to protect the users' connections
- Prefer [HttpEngine](https://developer.android.com/reference/android/net/http/HttpEngine.md.txt) or clients using Android's default TLS configuration (such as OkHttp) and avoid custom SSLSocketFactory / X509TrustManager overrides, or other customizations to algorithms used for key exchange or authentication, so your app automatically inherits Android's quantum-resistant cryptography and WebPKI updates.
- Check your dependencies and support for older Android versions. Remove transitive OkHttp \<3.12 dependencies and other dependencies still limited to TLS 1.2. Keep the embedded OkHttp, Cronet, and Conscrypt libraries updated or migrate to platform-managed alternatives. Where applicable, call Google Play services [ProviderInstaller](https://developer.android.com/privacy-and-security/security-gms-provider.md.txt) on Android 7 through 11 and devices missing the relevant Google Play system updates.
- Audit certificate pinning and non-HTTP TLS. Remove or update hardcoded pins ([\<pin-set\>](https://developer.android.com/privacy-and-security/security-config.md.txt#CertificatePinning), OkHttp [CertificatePinner](https://lysine.dev/okhttp/features/https/#certificate-pinning-kt-java), Cronet [public key pins](https://developer.android.com/develop/connectivity/cronet/reference/org/chromium/net/CronetEngine.Builder.md.txt#addPublicKeyPins(java.lang.String,java.util.Set%3Cbyte[]%3E,boolean,java.util.Date)), and HttpEngine [public key pins](https://developer.android.com/reference/android/net/http/HttpEngine.Builder.md.txt#addPublicKeyPins(java.lang.String,%20java.util.Set%3Cbyte[]%3E,%20boolean,%20java.time.Instant))), especially those using P-256 in their chain, before March 2027. If your app bundles a custom TLS library (such as BoringSSL or OpenSSL) or uses raw TLS sockets, update and test those independently since they won't receive platform updates automatically.

## What's next

These updates are an important step in preparing Android's network stack for the quantum era. Looking ahead, we are working to bring MTCs to Android to enable efficient, quantum-resistant server authentication. We'll share more details and developer testing guidance in upcoming updates.
- [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
Written by:

-

  ## [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/bram-bonne) ![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp) ![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)
-

  ## [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/sebastian-poreba) ![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp) ![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)
-

  ## [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/shuaibo-huang) ![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp) ![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering.md.txt)

  [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)


  Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART).
  December 17, 2026 19 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
- ![](https://developer.android.com/static/blog/assets/04_Blog_Strapi_Banner_V6_cb105d2df4_1qAgX9.webp) [![View Sam Bright's profile](https://developer.android.com/static/blog/assets/Sam_Bright_Headshot_2023_ca4877d69c_Gv1hT.webp)](https://developer.android.com/blog/authors/sam-bright.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Notes from Google Play 2026: Broader reach, smarter tools, lasting growth](https://developer.android.com/blog/posts/notes-from-google-play-2026.md.txt)

  [Sam Bright](https://developer.android.com/blog/authors/sam-bright.md.txt)


  Thank you for making 2026 our best year yet. Together, we continued to deliver delightful experiences to over 3 billion users and make Google Play so much more than a store.
  December 16, 2026 7 min read
  - [#Google Play](https://developer.android.com/blog/topics/google-play.md.txt)
- ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  Today, we're sharing the latest updates to Android CLI.
  December 15, 2026 5 min read
- ![](https://developer.android.com/static/blog/assets/ABL_170_Refreshed_Android_X_Biometric_Libraries_Blog_DESIGN_Header_and_metadataai_17a76cfc68_Z9IsWh.webp) [![View Irene Ang's profile](https://developer.android.com/static/blog/assets/unnamed_35_b07a3afb30_ZO3dCX.webp)](https://developer.android.com/blog/authors/irene-ang.md.txt)[![View Austin Delgado's profile](https://developer.android.com/static/blog/assets/image_10_c89504c38f_Z1CgfRp.webp)](https://developer.android.com/blog/authors/austin-delgado.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Introducing the Refreshed AndroidX Biometric Libraries: Built for Jetpack Compose and Modern Android](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android.md.txt)

  [Irene Ang](https://developer.android.com/blog/authors/irene-ang.md.txt), [Austin Delgado](https://developer.android.com/blog/authors/austin-delgado.md.txt)


  Today, we are thrilled to announce the release of the refreshed AndroidX Biometric (version 1.4.0) and the brand-new AndroidX Biometric Compose (version 1.4.0) libraries, redesigned from the ground up for modern Android app development.
  December 15, 2026 2 min read
  - [#Android X](https://developer.android.com/blog/topics/android-x.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)