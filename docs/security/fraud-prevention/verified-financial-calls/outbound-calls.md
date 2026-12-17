---
title: https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls
url: https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls
source: md.txt
---

> Documentation index: https://developer.android.com/security/fraud-prevention/verified-financial-calls/llms.txt

You can integrate the Google Play services Fraud Protect library into your
banking app to verify in real time whether incoming calls from your registered
outbound numbers are legitimate. When Google Play services detects an incoming
call from one of your outbound numbers, it binds to your app's verification
service and ends the call if your app confirms it isn't legitimate.

Before integrating, complete onboarding through the
[Verified financial calls interest form](https://forms.gle/TmzgWxQu9KCVJtEq7) so Google can register
your app package name and outbound phone numbers.

## Version compatibility

This implementation requires devices that run Android 11 (API level 30) and
higher with Google Play services.

### Dependencies

Add the Fraud Protect library from [Google's Maven repository](https://maven.google.com/web/index.html?q=fraud#com.google.android.gms:play-services-fraudprotect) to
your app module's build file:

### Kotlin

```kotlin
dependencies {
  implementation("com.google.android.gms:play-services-fraudprotect:16.0.1")
}
```

### Groovy

```groovy
dependencies {
  implementation 'com.google.android.gms:play-services-fraudprotect:16.0.1'
}
```

## Declare the verification service in your manifest

The following `AndroidManifest.xml` snippet registers your
[`AbstractBankCallVerificationService`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/AbstractBankCallVerificationService)
subclass so Google Play services can bind to it when an incoming call matches
your outbound numbers:

```xml
<service
  android:name=".BankCallVerificationService"
  android:exported="true"
  android:permission="com.google.android.gms.fraudprotect.permission.CALL_VALIDATION_SERVICE">
  <intent-filter>
    <action
      android:name="com.google.android.gms.fraudprotect.ACTION_VERIFY_CALL" />
  </intent-filter>
</service>
```

### Key points about the code

- Sets `android:exported="true"` so Google Play services can bind to your service across process boundaries.
- Protects the service with `com.google.android.gms.fraudprotect.permission.CALL_VALIDATION_SERVICE` so unauthorized apps can't bind to it.
- Declares an `<intent-filter>` matching `AbstractBankCallVerificationService.SERVICE_ACTION` (`com.google.android.gms.fraudprotect.ACTION_VERIFY_CALL`).

## Implement the call verification service

The following code extends `AbstractBankCallVerificationService`, offloads
backend call verification to a background thread, and submits a
[`CallVerificationVerdict`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/CallVerificationVerdict) back to Google
Play services:

### Kotlin

```kotlin
import com.google.android.gms.fraudprotect.AbstractBankCallVerificationService
import com.google.android.gms.fraudprotect.CallVerificationVerdict
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.launch

class BankCallVerificationService :
  AbstractBankCallVerificationService() {

  private val serviceScope =
    CoroutineScope(SupervisorJob() + Dispatchers.IO)

  override fun onVerifyCall(
    requestId: String,
    incomingNumber: String,
    userPhoneNumbersSuffixes: List<String>,
    submitter: VerdictSubmitter,
  ) {
    serviceScope.launch {
      val verdict = try {
        when (verifyWithBackend(incomingNumber, userPhoneNumbersSuffixes)) {
          CallStatus.LEGITIMATE -> CallVerificationVerdict.legit()
          CallStatus.NOT_LEGITIMATE -> CallVerificationVerdict.notLegit()
          CallStatus.UNKNOWN -> CallVerificationVerdict.inconclusive()
        }
      } catch (e: CancellationException) {
        throw e
      } catch (e: Exception) {
        CallVerificationVerdict.inconclusive()
      }
      submitter.submit(verdict)
    }
  }

  override fun onDestroy() {
    serviceScope.cancel()
    super.onDestroy()
  }

  private suspend fun verifyWithBackend(
    incomingNumber: String,
    userPhoneNumbersSuffixes: List<String>,
  ): CallStatus {
    // Query your backend to check whether an active outbound call
    // matches incomingNumber for the signed-in customer.
    return CallStatus.UNKNOWN
  }

  private enum class CallStatus {
    LEGITIMATE,
    NOT_LEGITIMATE,
    UNKNOWN,
  }
}
```

### Java

```java
import androidx.annotation.NonNull;
import com.google.android.gms.fraudprotect.AbstractBankCallVerificationService;
import com.google.android.gms.fraudprotect.CallVerificationVerdict;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.RejectedExecutionException;

public class BankCallVerificationService
    extends AbstractBankCallVerificationService {

  private final ExecutorService executor =
      Executors.newFixedThreadPool(4);

  @Override
  protected void onVerifyCall(
      @NonNull String requestId,
      @NonNull String incomingNumber,
      @NonNull List<String> userPhoneNumbersSuffixes,
      @NonNull VerdictSubmitter submitter) {
    try {
      executor.execute(() -> {
        CallVerificationVerdict verdict;
        try {
          CallStatus status =
              verifyWithBackend(incomingNumber, userPhoneNumbersSuffixes);
          if (status == CallStatus.LEGITIMATE) {
            verdict = CallVerificationVerdict.legit();
          } else if (status == CallStatus.NOT_LEGITIMATE) {
            verdict = CallVerificationVerdict.notLegit();
          } else {
            verdict = CallVerificationVerdict.inconclusive();
          }
        } catch (InterruptedException e) {
          Thread.currentThread().interrupt();
          return;
        } catch (Exception e) {
          if (Thread.currentThread().isInterrupted()) {
            return;
          }
          verdict = CallVerificationVerdict.inconclusive();
        }
        if (!Thread.currentThread().isInterrupted()) {
          submitter.submit(verdict);
        }
      });
    } catch (RejectedExecutionException ignored) {
      // Service is shutting down.
    }
  }

  @Override
  public void onDestroy() {
    executor.shutdownNow();
    super.onDestroy();
  }

  private CallStatus verifyWithBackend(
      String incomingNumber,
      List<String> userPhoneNumbersSuffixes) throws InterruptedException {
    // Query your backend to check whether an active outbound call
    // matches incomingNumber for the signed-in customer.
    return CallStatus.UNKNOWN;
  }

  private enum CallStatus {
    LEGITIMATE,
    NOT_LEGITIMATE,
    UNKNOWN
  }
}
```

### Key points about the code

- **Offload work from the `Binder` thread** : Google Play services calls `onVerifyCall` on a `Binder` thread. Running network requests on a background thread prevents Application Not Responding (ANR) errors. [`VerdictSubmitter`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/AbstractBankCallVerificationService.VerdictSubmitter) is thread-safe and can be called from a background thread.
- **Minimize verification latency**: Keep your backend lookup responsive so your app returns a verdict before Google Play services times out.
- **Handle `incomingNumber` and `userPhoneNumbersSuffixes`** : `incomingNumber` is provided in E.164 format. `userPhoneNumbersSuffixes` contains phone number suffixes associated with the SIMs on the device and might be empty if the device can't determine the user's phone number.
- **Fail open with `CallVerificationVerdict.inconclusive`** : Return `inconclusive` when the user isn't signed in, the backend request fails, or legitimacy can't be confirmed. Return `notLegit` only when your backend confirms the call is spoofed.

## Handle verification events

Optionally override the `onEvent` method to log or react to
[`CallVerificationEvent`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/CallVerificationEvent) updates from Google
Play services, such as confirmation that a spoofed call was ended or
notification that a request timed out:

### Kotlin

```kotlin
import android.util.Log
import com.google.android.gms.fraudprotect.CallVerificationEvent

companion object {
  private const val TAG = "BankCallVerification"
}

override fun onEvent(
  requestId: String,
  event: CallVerificationEvent,
) {
  when (event.eventType) {
    CallVerificationEvent.EVENT_TYPE_NON_LEGIT_CALL_ENDED -> {
      Log.i(TAG, "Spoofed call ended for request $requestId")
    }
    CallVerificationEvent.EVENT_TYPE_VERDICT_TIMEOUT -> {
      Log.w(TAG, "Verification timed out for request $requestId")
    }
    else -> {
      val name = CallVerificationEvent.eventTypeToString(event.eventType)
      Log.d(TAG, "Verification event $name for request $requestId")
    }
  }
}
```

### Java

```java
import android.util.Log;
import androidx.annotation.NonNull;
import com.google.android.gms.fraudprotect.CallVerificationEvent;

private static final String TAG = "BankCallVerification";

@Override
protected void onEvent(
    @NonNull String requestId,
    @NonNull CallVerificationEvent event) {
  int eventType = event.getEventType();
  if (eventType == CallVerificationEvent.EVENT_TYPE_NON_LEGIT_CALL_ENDED) {
    Log.i(TAG, "Spoofed call ended for request " + requestId);
  } else if (eventType == CallVerificationEvent.EVENT_TYPE_VERDICT_TIMEOUT) {
    Log.w(TAG, "Verification timed out for request " + requestId);
  } else {
    String name = CallVerificationEvent.eventTypeToString(eventType);
    Log.d(TAG, "Verification event " + name + " for request " + requestId);
  }
}
```

### Key points about the code

- The default implementation of `onEvent` is a no-op; override it if you want telemetry for ended spoofed calls (`EVENT_TYPE_NON_LEGIT_CALL_ENDED`) or timeouts (`EVENT_TYPE_VERDICT_TIMEOUT`).
- Use `requestId` to correlate incoming `onEvent` callbacks with the original `onVerifyCall` request in your logs and monitoring dashboards.

For full API details, see the
[`com.google.android.gms.fraudprotect`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/package-summary)
reference documentation.

## Additional resources

- [About verified financial calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls.md.txt)
- [Plan your call spoofing protection](https://developer.android.com/security/fraud-prevention/verified-financial-calls/plan.md.txt)
- [Submit and manage inbound-only phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt)
- [Troubleshoot call verification issues](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt)