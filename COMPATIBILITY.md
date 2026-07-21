
# Compatibility Matrices

A set of matrices showing the versions of software installed in each release, for
compatibility purposes. Separate matrices are provided for
[Java](#installed-java-versions-matrix), the
[Android SDK](#android-platform-sdk-versions-matrix), the
[Android Build Tools](#android-build-tools-matrix), and
[all the other software](#various-installed-software-versions-matrix).

> **Versions before `2.0.0`:** releases in the `1.x` series were published by the
> upstream project as [`mingc/android-build-box`](https://hub.docker.com/r/mingc/android-build-box/).
> See that repository for the compatibility history of the `1.x` images. This
> fork's history starts at `2.0.0`.

## Installed Java Versions Matrix

Java 8 (1.8), Java 11, Java 17, and Java 21 are installed. The default is selected
with [jEnv](https://www.jenv.be).

| version | Date released | Java default | 8 | 11 | 17 | 21 |
|:-------:|:-------------:|:------------:|:-:|:--:|:--:|:--:|
| 2.0.0   | TBD           | 21           | ✅ | ✅ | ✅ | ✅ |

## Android Platform SDK Versions Matrix

The Android Platform SDKs installed in each release.

| version | Date released | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 |
|:-------:|:-------------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 2.0.0   | TBD           | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## Android Build Tools Matrix

The Android Build Tools installed in each release.

| version | Date released | Build Tools installed |
|:-------:|:-------------:|:----------------------|
| 2.0.0   | TBD           | 28.0.2, 28.0.3, 29.0.2, 29.0.3, 30.0.0, 30.0.2, 30.0.3, 31.0.0, 32.0.0, 33.0.0, 33.0.1, 33.0.2, 33.0.3, 34.0.0, 35.0.0 |

## Various Installed Software Versions Matrix

| version | Date released | Ubuntu | Android SDK CLI Tools | Android NDK | Flutter | NodeJS | bundletool | Ruby |
|:-------:|:-------------:|:------:|:---------------------:|:-----------:|:-------:|:------:|:----------:|:----:|
| 2.0.0   | TBD           | 26.04  | 15859902              | r29         | 3.44.6  | 24.x   | 1.18.3     | 3.3.8 |

Note: for the `latest` image, the Android SDK CLI Tools, NDK, Flutter, Node.js and
bundletool track their newest available versions at build time, so a freshly built
`latest` image may be ahead of the pinned versions shown above for `2.0.0`.
