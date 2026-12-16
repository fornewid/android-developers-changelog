---
title: https://developer.android.com/privacy-and-security/security-key-attestation
url: https://developer.android.com/privacy-and-security/security-key-attestation
source: md.txt
---

Key attestation gives you more confidence that the keys you use in your app
are stored in a device's hardware-backed keystore. The following sections
describe how to verify the properties of hardware-backed keys and how to
interpret the attestation certificates' extension data.

## Before you begin: ensure your device supports hardware-level key attestation


Before you verify the properties of a device's hardware-backed keys in a
production-level environment, make sure that the device supports
hardware-level key attestation. To do so, check that the attestation certificate
chain contains a root certificate that is signed with the Google attestation root
key and that the `attestationSecurityLevel` element within the
[key description](https://source.android.com/docs/security/features/keystore/attestation#keydescription-fields)
data structure is set to the `TrustedEnvironment` security level or
to the `StrongBox` security level.


In addition, it's important to verify the signatures in the certificate chain
and to confirm that none of the keys in the chain have been revoked by checking
the [certificate revocation status list](https://developer.android.com/privacy-and-security/security-key-attestation.md.txt#certificate_status).
Unless all are valid and the root is the Google root key, don't
fully trust the attestation.

## Retrieve and verify a hardware-backed key pair


During key attestation, you specify the alias of a key pair and retrieve its
certificate chain, which you can use to verify the properties of that key pair.


If the device supports hardware-level key attestation, the root certificate
within this chain is signed using an attestation root key that is securely
provisioned to the device's hardware-backed keystore.

> [!NOTE]
> **Note:** On devices that ship with hardware-level key attestation, Android 7.0 (API level 24) or higher, and Google Play services, the root certificate is signed with the Google attestation root key. Verify that this root certificate is among those listed in the section on [root certificates](https://developer.android.com/privacy-and-security/security-key-attestation.md.txt#root_certificate).


To implement key attestation, complete the following steps:

1. Use a `KeyStore` object's `getCertificateChain()` method to get a reference to the chain of X.509 certificates associated with the hardware-backed keystore.
2.
   Send the certificates to a separate server that you trust for validation.


   **Caution:** Don't complete the following validation process
   on the same device. If the Android system on that device
   is compromised, that could cause the validation process to
   trust something that is untrustworthy.
3.
   Obtain a reference to the X.509 certificate chain parsing and validation
   library that is most appropriate for your toolset. Verify that the root
   public certificate is trustworthy and that each certificate signs
   the next certificate in the chain.

4.
   Check each certificate's [revocation status](https://developer.android.com/privacy-and-security/security-key-attestation.md.txt#certificate_status)
   to ensure that none of the certificates have been revoked.

5.
   Optionally, inspect the provisioning information certificate extension that
   is only present in newer certificate chains.


   Obtain a reference to the CBOR parser library that is most appropriate for
   your toolset. Find the nearest certificate to the root that contains the
   [provisioning information certificate extension](https://source.android.com/docs/security/features/keystore/attestation#provisioninginfo_extension). Use the parser to extract the provisioning
   information certificate extension data from that certificate.


   See the section about the
   [provisioning information extension](https://source.android.com/docs/security/features/keystore/attestation#provisioninginfo_extension) for more details.
6.
   Obtain a reference to the ASN.1 parser library that is most appropriate
   for your toolset. Find the nearest certificate to the root that contains
   the [key attestation certificate extension](https://source.android.com/docs/security/features/keystore/attestation#attestation-extension). If the provisioning information
   certificate extension was present, the key attestation certificate
   extension must be in the immediately subsequent certificate. Use the
   parser to extract the key attestation certificate extension data from
   that certificate.


   **Caution:** Don't assume that the key attestation
   certificate extension is in the leaf certificate of the chain. Only the
   first occurrence of the extension in the chain can be trusted. Any further
   instances of the extension have not been issued by the secure hardware and
   might have been issued by an attacker extending the chain while attempting
   to create fake attestations for untrusted keys.


   The [Key
   Attestation sample](https://github.com/googlesamples/android-key-attestation) uses the ASN.1 parser from [Bouncy Castle](https://www.bouncycastle.org/) to extract an
   attestation certificate's extension data. You can use this sample as a
   reference for creating your own parser.


   See the section about the [key attestation extension data schema](https://source.android.com/docs/security/features/keystore/attestation#schema) for more details.
7.
   Check the extension data that you've retrieved in the previous steps for
   consistency and compare with the set of values that you expect the
   hardware-backed key to contain.

## Root certificates


The trustworthiness of the attestation depends on the root certificate of the chain. Android
devices that have passed the testing required to have the Google suite of apps, including
Google Play, and which launched with Android 7.0 (API level 24) or higher should use attestation
keys signed by the Google Hardware Attestation Root certificate. Note that attestation was not
required until Android 8.0 (API level 26).

The set of valid root certificates may be downloaded as a
[JSON-formatted array](https://android.googleapis.com/attestation/root).

> [!NOTE]
> **Note:** If you are unable to parse the root certificates file containing ML-DSA keys, use the [legacy root
> certificates](https://android.googleapis.com/attestation/legacyroot) compatibility snapshot as a temporary fallback while you update your parser to migrate back to `/attestation/root`. This snapshot excludes ML-DSA keys and won't validate certificate chains rooted in the ML-DSA-87 CA.

Root Certificates


The following three root certificates should be used as trust anchors when verifying a key
attestation certificate chain.

```
---BEGIN CERTIFICATE---
MIIFHDCCAwSgAwIBAgIJAPHBcqaZ6vUdMA0GCSqGSIb3DQEBCwUAMBsxGTAXBgNV
BAUTEGY5MjAwOWU4NTNiNmIwNDUwHhcNMjIwMzIwMTgwNzQ4WhcNNDIwMzE1MTgw
NzQ4WjAbMRkwFwYDVQQFExBmOTIwMDllODUzYjZiMDQ1MIICIjANBgkqhkiG9w0B
AQEFAAOCAg8AMIICCgKCAgEAr7bHgiuxpwHsK7Qui8xUFmOr75gvMsd/dTEDDJdS
Sxtf6An7xyqpRR90PL2abxM1dEqlXnf2tqw1Ne4Xwl5jlRfdnJLmN0pTy/4lj4/7
tv0Sk3iiKkypnEUtR6WfMgH0QZfKHM1+di+y9TFRtv6y//0rb+T+W8a9nsNL/ggj
nar86461qO0rOs2cXjp3kOG1FEJ5MVmFmBGtnrKpa73XpXyTqRxB/M0n1n/W9nGq
C4FSYa04T6N5RIZGBN2z2MT5IKGbFlbC8UrW0DxW7AYImQQcHtGl/m00QLVWutHQ
oVJYnFPlXTcHYvASLu+RhhsbDmxMgJJ0mcDpvsC4PjvB+TxywElgS70vE0XmLD+O
JtvsBslHZvPBKCOdT0MS+tgSOIfga+z1Z1g7+DVagf7quvmag8jfPioyKvxnK/Eg
sTUVi2ghzq8wm27ud/mIM7AY2qEORR8Go3TVB4HzWQgpZrt3i5MIlCaY504LzSRi
igHCzAPlHws+W0rB5N+er5/2pJKnfBSDiCiFAVtCLOZ7gLiMm0jhO2B6tUXHI/+M
RPjy02i59lINMRRev56GKtcd9qO/0kUJWdZTdA2XoS82ixPvZtXQpUpuL12ab+9E
aDK8Z4RHJYYfCT3Q5vNAXaiWQ+8PTWm2QgBR/bkwSWc+NpUFgNPN9PvQi8WEg5Um
AGMCAwEAAaNjMGEwHQYDVR0OBBYEFDZh4QB8iAUJUYtEbEf/GkzJ6k8SMB8GA1Ud
IwQYMBaAFDZh4QB8iAUJUYtEbEf/GkzJ6k8SMA8GA1UdEwEB/wQFMAMBAf8wDgYD
VR0PAQH/BAQDAgIEMA0GCSqGSIb3DQEBCwUAA4ICAQB8cMqTllHc8U+qCrOlg3H7
174lmaCsbo/bJ0C17JEgMLb4kvrqsXZs01U3mB/qABg/1t5Pd5AORHARs1hhqGIC
W/nKMav574f9rZN4PC2ZlufGXb7sIdJpGiO9ctRhiLuYuly10JccUZGEHpHSYM2G
tkgYbZba6lsCPYAAP83cyDV+1aOkTf1RCp/lM0PKvmxYN10RYsK631jrleGdcdkx
oSK//mSQbgcWnmAEZrzHoF1/0gso1HZgIn0YLzVhLSA/iXCX4QT2h3J5z3znluKG
1nv8NQdxei2DIIhASWfu804CA96cQKTTlaae2fweqXjdN1/v2nqOhngNyz1361mF
mr4XmaKH/ItTwOe72NI9ZcwS1lVaCvsIkTDCEXdm9rCNPAY10iTunIHFXRh+7KPz
lHGewCq/8TOohBRn0/NNfh7uRslOSZ/xKbN9tMBtw37Z8d2vvnXq/YWdsm1+JLVw
n6yYD/yacNJBlwpddla8eaVMjsF6nBnIgQOf9zKSe06nSTqvgwUHosgOECZJZ1Eu
zbH4yswbt02tKtKEFhx+v+OTge/06V+jGsqTWLsfrOCNLuA8H++z+pUENmpqnnHo
vaI47gC+TNpkgYGkkBT6B/m/U01BuOBBTzhIlMEZq9qkDWuM2cA5kW5V3FJUcfHn
w1IdYIg2Wxg7yHcQZemFQg==
---END CERTIFICATE---
```

```
---BEGIN CERTIFICATE---
MIICIjCCAaigAwIBAgIRAISp0Cl7DrWK5/8OgN52BgUwCgYIKoZIzj0EAwMwUjEc
MBoGA1UEAwwTS2V5IEF0dGVzdGF0aW9uIENBMTEQMA4GA1UECwwHQW5kcm9pZDET
MBEGA1UECgwKR29vZ2xlIExMQzELMAkGA1UEBhMCVVMwHhcNMjUwNzE3MjIzMjE4
WhcNMzUwNzE1MjIzMjE4WjBSMRwwGgYDVQQDDBNLZXkgQXR0ZXN0YXRpb24gQ0Ex
MRAwDgYDVQQLDAdBbmRyb2lkMRMwEQYDVQQKDApHb29nbGUgTExDMQswCQYDVQQG
EwJVUzB2MBAGByqGSM49AgEGBSuBBAAiA2IABCPaI3FO3z5bBQo8cuiEas4HjqCt
G/mLFfRT0MsIssPBEEU5Cfbt6sH5yOAxqEi5QagpU1yX4HwnGb7OtBYpDTB57uH5
Eczm34A5FNijV3s0/f0UPl7zbJcTx6xwqMIRq6NCMEAwDwYDVR0TAQH/BAUwAwEB
/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFFIyuyz7RkOb3NaBqQ5lZuA0QepA
MAoGCCqGSM49BAMDA2gAMGUCMETfjPO/HwqReR2CS7p0ZWoD/LHs6hDi422opifH
EUaYLxwGlT9SLdjkVpz0UUOR5wIxAIoGyxGKRHVTpqpGRFiJtQEOOTp/+s1GcxeY
uR2zh/80lQyu9vAFCj6E4AXc+osmRg==
---END CERTIFICATE---
  
```

> [!IMPORTANT]
> **Important:** The following ML-DSA-87 root certificate will sign attestation certificate chains on devices supporting hardware post-quantum cryptography (PQC). This root is only used when signing certificate chains for PQC keys; attestation certificate chains for classical cryptographic algorithms continue to chain up to the ECDSA or RSA root.

```
---BEGIN CERTIFICATE---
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
---END CERTIFICATE---
  
```
Previously Issued Root Certificates

```
---BEGIN CERTIFICATE---
MIIFYDCCA0igAwIBAgIJAOj6GWMU0voYMA0GCSqGSIb3DQEBCwUAMBsxGTAXBgNV
BAUTEGY5MjAwOWU4NTNiNmIwNDUwHhcNMTYwNTI2MTYyODUyWhcNMjYwNTI0MTYy
ODUyWjAbMRkwFwYDVQQFExBmOTIwMDllODUzYjZiMDQ1MIICIjANBgkqhkiG9w0B
AQEFAAOCAg8AMIICCgKCAgEAr7bHgiuxpwHsK7Qui8xUFmOr75gvMsd/dTEDDJdS
Sxtf6An7xyqpRR90PL2abxM1dEqlXnf2tqw1Ne4Xwl5jlRfdnJLmN0pTy/4lj4/7
tv0Sk3iiKkypnEUtR6WfMgH0QZfKHM1+di+y9TFRtv6y//0rb+T+W8a9nsNL/ggj
nar86461qO0rOs2cXjp3kOG1FEJ5MVmFmBGtnrKpa73XpXyTqRxB/M0n1n/W9nGq
C4FSYa04T6N5RIZGBN2z2MT5IKGbFlbC8UrW0DxW7AYImQQcHtGl/m00QLVWutHQ
oVJYnFPlXTcHYvASLu+RhhsbDmxMgJJ0mcDpvsC4PjvB+TxywElgS70vE0XmLD+O
JtvsBslHZvPBKCOdT0MS+tgSOIfga+z1Z1g7+DVagf7quvmag8jfPioyKvxnK/Eg
sTUVi2ghzq8wm27ud/mIM7AY2qEORR8Go3TVB4HzWQgpZrt3i5MIlCaY504LzSRi
igHCzAPlHws+W0rB5N+er5/2pJKnfBSDiCiFAVtCLOZ7gLiMm0jhO2B6tUXHI/+M
RPjy02i59lINMRRev56GKtcd9qO/0kUJWdZTdA2XoS82ixPvZtXQpUpuL12ab+9E
aDK8Z4RHJYYfCT3Q5vNAXaiWQ+8PTWm2QgBR/bkwSWc+NpUFgNPN9PvQi8WEg5Um
AGMCAwEAAaOBpjCBozAdBgNVHQ4EFgQUNmHhAHyIBQlRi0RsR/8aTMnqTxIwHwYD
VR0jBBgwFoAUNmHhAHyIBQlRi0RsR/8aTMnqTxIwDwYDVR0TAQH/BAUwAwEB/zAO
BgNVHQ8BAf8EBAMCAYYwQAYDVR0fBDkwNzA1oDOgMYYvaHR0cHM6Ly9hbmRyb2lk
Lmdvb2dsZWFwaXMuY29tL2F0dGVzdGF0aW9uL2NybC8wDQYJKoZIhvcNAQELBQAD
ggIBACDIw41L3KlXG0aMiS//cqrG+EShHUGo8HNsw30W1kJtjn6UBwRM6jnmiwfB
Pb8VA91chb2vssAtX2zbTvqBJ9+LBPGCdw/E53Rbf86qhxKaiAHOjpvAy5Y3m00m
qC0w/Zwvju1twb4vhLaJ5NkUJYsUS7rmJKHHBnETLi8GFqiEsqTWpG/6ibYCv7rY
DBJDcR9W62BW9jfIoBQcxUCUJouMPH25lLNcDc1ssqvC2v7iUgI9LeoM1sNovqPm
QUiG9rHli1vXxzCyaMTjwftkJLkf6724DFhuKug2jITV0QkXvaJWF4nUaHOTNA4u
JU9WDvZLI1j83A+/xnAJUucIv/zGJ1AMH2boHqF8CY16LpsYgBt6tKxxWH00XcyD
CdW2KlBCeqbQPcsFmWyWugxdcekhYsAWyoSf818NUsZdBWBaR/OukXrNLfkQ79Iy
ZohZbvabO/X+MVT3rriAoKc8oE2Uws6DF+60PV7/WIPjNvXySdqspImSN78mflxD
qwLqRBYkA3I75qppLGG9rp7UCdRjxMl8ZDBld+7yvHVgt1cVzJx9xnyGCC23Uaic
MDSXYrB4I4WHXPGjxhZuCuPBLTdOLU8YRvMYdEvYebWHMpvwGCF6bAx3JBpIeOQ1
wDB5y0USicV3YgYGmi+NZfhA4URSh77Yd6uuJOJENRaNVTzk
---END CERTIFICATE---
  
```

```
---BEGIN CERTIFICATE---
MIIFHDCCAwSgAwIBAgIJANUP8luj8tazMA0GCSqGSIb3DQEBCwUAMBsxGTAXBgNV
BAUTEGY5MjAwOWU4NTNiNmIwNDUwHhcNMTkxMTIyMjAzNzU4WhcNMzQxMTE4MjAz
NzU4WjAbMRkwFwYDVQQFExBmOTIwMDllODUzYjZiMDQ1MIICIjANBgkqhkiG9w0B
AQEFAAOCAg8AMIICCgKCAgEAr7bHgiuxpwHsK7Qui8xUFmOr75gvMsd/dTEDDJdS
Sxtf6An7xyqpRR90PL2abxM1dEqlXnf2tqw1Ne4Xwl5jlRfdnJLmN0pTy/4lj4/7
tv0Sk3iiKkypnEUtR6WfMgH0QZfKHM1+di+y9TFRtv6y//0rb+T+W8a9nsNL/ggj
nar86461qO0rOs2cXjp3kOG1FEJ5MVmFmBGtnrKpa73XpXyTqRxB/M0n1n/W9nGq
C4FSYa04T6N5RIZGBN2z2MT5IKGbFlbC8UrW0DxW7AYImQQcHtGl/m00QLVWutHQ
oVJYnFPlXTcHYvASLu+RhhsbDmxMgJJ0mcDpvsC4PjvB+TxywElgS70vE0XmLD+O
JtvsBslHZvPBKCOdT0MS+tgSOIfga+z1Z1g7+DVagf7quvmag8jfPioyKvxnK/Eg
sTUVi2ghzq8wm27ud/mIM7AY2qEORR8Go3TVB4HzWQgpZrt3i5MIlCaY504LzSRi
igHCzAPlHws+W0rB5N+er5/2pJKnfBSDiCiFAVtCLOZ7gLiMm0jhO2B6tUXHI/+M
RPjy02i59lINMRRev56GKtcd9qO/0kUJWdZTdA2XoS82ixPvZtXQpUpuL12ab+9E
aDK8Z4RHJYYfCT3Q5vNAXaiWQ+8PTWm2QgBR/bkwSWc+NpUFgNPN9PvQi8WEg5Um
AGMCAwEAAaNjMGEwHQYDVR0OBBYEFDZh4QB8iAUJUYtEbEf/GkzJ6k8SMB8GA1Ud
IwQYMBaAFDZh4QB8iAUJUYtEbEf/GkzJ6k8SMA8GA1UdEwEB/wQFMAMBAf8wDgYD
VR0PAQH/BAQDAgIEMA0GCSqGSIb3DQEBCwUAA4ICAQBOMaBc8oumXb2voc7XCWnu
XKhBBK3e2KMGz39t7lA3XXRe2ZLLAkLM5y3J7tURkf5a1SutfdOyXAmeE6SRo83U
h6WszodmMkxK5GM4JGrnt4pBisu5igXEydaW7qq2CdC6DOGjG+mEkN8/TA6p3cno
L/sPyz6evdjLlSeJ8rFBH6xWyIZCbrcpYEJzXaUOEaxxXxgYz5/cTiVKN2M1G2ok
QBUIYSY6bjEL4aUN5cfo7ogP3UvliEo3Eo0YgwuzR2v0KR6C1cZqZJSTnghIC/vA
D32KdNQ+c3N+vl2OTsUVMC1GiWkngNx1OO1+kXW+YTnnTUOtOIswUP/Vqd5SYgAI
mMAfY8U9/iIgkQj6T2W6FsScy94IN9fFhE1UtzmLoBIuUFsVXJMTz+Jucth+IqoW
Fua9v1R93/k98p41pjtFX+H8DslVgfP097vju4KDlqN64xV1grw3ZLl4CiOe/A91
oeLm2UHOq6wn3esB4r2EIQKb6jTVGu5sYCcdWpXr0AUVqcABPdgL+H7qJguBw09o
jm6xNIrw2OocrDKsudk/okr/AwqEyPKw9WnMlQgLIKw1rODG2NvU9oR3GVGdMkUB
ZutL8VuFkERQGt6vQ2OCw0sV47VMkuYbacK/xyZFiRcrPJPb41zgbQj9XAEyLKCH
ex0SdDrx+tWUDqG8At2JHA==
---END CERTIFICATE---
  
```

```
---BEGIN CERTIFICATE---
MIIFHDCCAwSgAwIBAgIJAMNrfES5rhgxMA0GCSqGSIb3DQEBCwUAMBsxGTAXBgNV
BAUTEGY5MjAwOWU4NTNiNmIwNDUwHhcNMjExMTE3MjMxMDQyWhcNMzYxMTEzMjMx
MDQyWjAbMRkwFwYDVQQFExBmOTIwMDllODUzYjZiMDQ1MIICIjANBgkqhkiG9w0B
AQEFAAOCAg8AMIICCgKCAgEAr7bHgiuxpwHsK7Qui8xUFmOr75gvMsd/dTEDDJdS
Sxtf6An7xyqpRR90PL2abxM1dEqlXnf2tqw1Ne4Xwl5jlRfdnJLmN0pTy/4lj4/7
tv0Sk3iiKkypnEUtR6WfMgH0QZfKHM1+di+y9TFRtv6y//0rb+T+W8a9nsNL/ggj
nar86461qO0rOs2cXjp3kOG1FEJ5MVmFmBGtnrKpa73XpXyTqRxB/M0n1n/W9nGq
C4FSYa04T6N5RIZGBN2z2MT5IKGbFlbC8UrW0DxW7AYImQQcHtGl/m00QLVWutHQ
oVJYnFPlXTcHYvASLu+RhhsbDmxMgJJ0mcDpvsC4PjvB+TxywElgS70vE0XmLD+O
JtvsBslHZvPBKCOdT0MS+tgSOIfga+z1Z1g7+DVagf7quvmag8jfPioyKvxnK/Eg
sTUVi2ghzq8wm27ud/mIM7AY2qEORR8Go3TVB4HzWQgpZrt3i5MIlCaY504LzSRi
igHCzAPlHws+W0rB5N+er5/2pJKnfBSDiCiFAVtCLOZ7gLiMm0jhO2B6tUXHI/+M
RPjy02i59lINMRRev56GKtcd9qO/0kUJWdZTdA2XoS82ixPvZtXQpUpuL12ab+9E
aDK8Z4RHJYYfCT3Q5vNAXaiWQ+8PTWm2QgBR/bkwSWc+NpUFgNPN9PvQi8WEg5Um
AGMCAwEAAaNjMGEwHQYDVR0OBBYEFDZh4QB8iAUJUYtEbEf/GkzJ6k8SMB8GA1Ud
IwQYMBaAFDZh4QB8iAUJUYtEbEf/GkzJ6k8SMA8GA1UdEwEB/wQFMAMBAf8wDgYD
VR0PAQH/BAQDAgIEMA0GCSqGSIb3DQEBCwUAA4ICAQBTNNZe5cuf8oiq+jV0itTG
zWVhSTjOBEk2FQvh11J3o3lna0o7rd8RFHnN00q4hi6TapFhh4qaw/iG6Xg+xOan
63niLWIC5GOPFgPeYXM9+nBb3zZzC8ABypYuCusWCmt6Tn3+Pjbz3MTVhRGXuT/T
QH4KGFY4PhvzAyXwdjTOCXID+aHud4RLcSySr0Fq/L+R8TWalvM1wJJPhyRjqRCJ
erGtfBagiALzvhnmY7U1qFcS0NCnKjoO7oFedKdWlZz0YAfu3aGCJd4KHT0MsGiL
Zez9WP81xYSrKMNEsDK+zK5fVzw6jA7cxmpXcARTnmAuGUeI7VVDhDzKeVOctf3a
0qQLwC+d0+xrETZ4r2fRGNw2YEs2W8Qj6oDcfPvq9JySe7pJ6wcHnl5EZ0lwc4xH
7Y4Dx9RA1JlfooLMw3tOdJZH0enxPXaydfAD3YifeZpFaUzicHeLzVJLt9dvGB0b
HQLE4+EqKFgOZv2EoP686DQqbVS1u+9k0p2xbMA105TBIk7npraa8VM0fnrRKi7w
lZKwdH+aNAyhbXRW9xsnODJ+g8eF452zvbiKKngEKirK5LGieoXBX7tZ9D1GNBH2
Ob3bKOwwIWdEFle/YF/h6zWgdeoaNGDqVBrLr2+0DtWoiB1aDEjLWl9FmyIUyUm7
mD/vFDkzF+wm7cyWpQpCVQ==
---END CERTIFICATE---
  
```


If the root certificate in the attestation chain you receive contains this public key and
none of the certificates in the chain have been [revoked](https://developer.android.com/privacy-and-security/security-key-attestation.md.txt#certificate_status), you
know that:

1. Your key is in hardware that Google believes to be secure; and
2. It has the properties described in the attestation certificate.


If the attestation chain has any other root public key, then Google does not make any claims
about the security of the hardware. This doesn't mean that your key is compromised, only that the
attestation doesn't prove that the key is in secure hardware. Adjust your
security assumptions accordingly.


If the root certificate doesn't contain the public key on this page, there are two likely reasons:

- Most likely, the device launched with an Android version less than 7.0 and it doesn't support hardware attestation. In this case, Android has a software implementation of attestation that produces the same sort of attestation certificate, but signed with a key [hardcoded in Android source code](https://android.googlesource.com/platform/system/keymaster/+/android-9.0.0_r30/contexts/soft_attestation_cert.cpp#176). Because this signing key isn't a secret, the attestation might have been created by an attacker pretending to provide secure hardware.
- The other likely reason is that the device isn't a Google Play device. In that case, the device maker is free to create their own root certificate and to define the meaning of their attestation data. Refer to the device maker's documentation. Note that Google isn't aware of any device makers who have done this.

### Phase out factory keys: Remote Key Provisioning (RKP)


For devices that launch with Android 16, the system supports only RKP. This policy phases out
factory keys. It improves how you provision and manage attestation keys, expanding on the Android
15 policy where RKP support was optional.

RKP prevents key leakage because the system does not program keys directly onto the device.
You cannot delete these keys from the device. If you must revoke a key, you can target the
revocation to a single device.

### Attestation verification libraries


Use the [attestation verification Kotlin
library](https://github.com/android/keyattestation) to verify Key Attestation certificate chains.

If you are using a different verifier, we recommend moving to the Kotlin library instead.
It's well-tested, and covers edge cases that are often missed by custom verifiers.

## Certificate revocation status list


Attestation keys can be revoked for a number of reasons, including mishandling or suspected
extraction by an attacker. Therefore, it's critical that the status of each certificate in
an attestation chain be checked against the official certificate revocation status list (CRL).

This list is maintained by Google and published at:
<https://android.googleapis.com/attestation/status>. The `Cache-Control` header in
the HTTP response determines how often to check for updates so a network request is not required
for every certificate being verified.

This URL returns a JSON file containing the revocation status for any certificates that don't
have a normal valid status. The format of the JSON file adheres to the following
[JSON Schema draft 07](https://tools.ietf.org/html/draft-handrews-json-schema-01) definition:

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "entries": {
      "description": "Each entry represents the status of an attestation key. The dictionary key is the certificate's X.509 serialNumber integer formatted as a lowercase hexadecimal string with leading zeros stripped.",
      "type": "object",
      "propertyNames": {
        "pattern": "^[a-f1-9][a-f0-9]*$"
      },
      "additionalProperties": {
        "type": "object",
        "properties": {
          "status": {
            "description": "[REQUIRED] Current status of the key.",
            "type": "string",
            "enum": ["REVOKED", "SUSPENDED"]
          },
          "expires": {
            "description": "[OPTIONAL] UTC date when certificate expires in ISO8601 format (YYYY-MM-DD). Can be used to clear expired certificates from the status list.",
            "type": "string",
            "format": "date"
          },
          "reason": {
            "description": "[OPTIONAL] Reason for the current status.",
            "type": "string",
            "enum": ["UNSPECIFIED", "KEY_COMPROMISE", "CA_COMPROMISE", "SUPERSEDED", "SOFTWARE_FLAW"]
          },
          "comment": {
            "description": "[OPTIONAL] Free form comment about the key status.",
            "type": "string",
            "maxLength": 140
          }
        },
        "required": ["status"],
        "additionalProperties": false
      }
    }
  },
  "required": ["entries"],
  "additionalProperties": false
}
```

> [!NOTE]
> **Note:** To match CRL entries, convert the certificate's top-level X.509 `serialNumber` integer---not the subject `SERIALNUMBER` attribute---to lowercase base-16 hexadecimal with leading zeros stripped. For example, call `X509Certificate.getSerialNumber()` followed by `BigInteger.toString(16)`. Some factory-provisioned attestation certificates have hexadecimal serial numbers that contain only digits `0` through `9`. Convert the `serialNumber` integer for these certificates in base 16, not base 10.


Example CRL:

```
{
  "entries": {
    "2c8cdddfd5e03bfc": {
      "status": "REVOKED",
      "expires": "2020-11-13",
      "reason": "KEY_COMPROMISE",
      "comment": "Key stored on unsecure system"
    },
    "c8966fcb2fbb0d7a": {
      "status": "SUSPENDED",
      "reason": "SOFTWARE_FLAW",
      "comment": "Bug in keystore causes this key malfunction b/555555"
    }
  }
}
```

### Expired factory keys: Still trustworthy


Devices launched before 2021 have attestation keys with expired certificates. These keys
are still trustworthy unless they appear in the
[certificate revocation list](https://android.googleapis.com/attestation/status). We
recommend that you continue trusting certificates that chain to the root with the subject
`SERIALNUMBER=f92009e853b6b045`, regardless of certificate validity period.

It's critical, however, to ensure that Remote Key Provisioning (RKP) certificates continue to
have their validity period checked. The shorter expiration period for RKP certificates is an
important consideration of the threat model, and is intended to allow for quicker responses to
compromises.

The [Kotlin library for key attestation
verification](https://github.com/android/keyattestation) handles expiration correctly in all cases.

## Certificate revocation policy


Attestation forms the backbone of counterabuse and trust in the Android ecosystem. It provides a
cryptographically verifiable statement to off-device parties about the booted state of the device.


The certificates for Android attestation keys will be revoked when the keys are compromised, due
to the critical nature of attestation validity. This section outlines a policy for when
certificates are revoked. This policy is likely to evolve and enumerate additional cases over
time.

## What qualifies for revocation?

> [!NOTE]
> **Note:** Attestation key leaks only affect the older provisioning mechanism supported in Android and don't apply to attestation keys certified by the newer Remote Key Provisioning (RKP) mechanism.


Attestation keys that have been leaked are always eligible to have their certificates revoked.
Leaks are discoverable in a number of ways, including:

- Analysis of attestation data in the wild.
- Discovery of attestation keys on social media or other public sites.
- Reports directly from security researchers.


Upon discovery, attestation certificates will be revoked by having their serial numbers added to
the [certificate revocation list](https://android.googleapis.com/attestation/status). Typically
this will happen within several days of discovery, but may take longer in rare cases. For example,
the revocation of certificates for leaked attestation keys is usually delayed if the devices
affected by the revocation can be securely re-provisioned. Scale of the impact of the revocation
is also an important factor in revocation timelines.

## Key attestation extension data schema

> [!NOTE]
> **Note:** Documentation about this attestation extension's data schema has been moved to <https://source.android.com/docs/security/features/keystore/attestation#schema>.

## Provisioning information extension data schema

> [!NOTE]
> **Note:** Documentation about this attestation extension's data schema has been moved to <https://source.android.com/docs/security/features/keystore/attestation#provisioninginfo_extension_schema>.