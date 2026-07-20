# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Automatically stamp the `[Unreleased]` section with the release version and date on each published GitHub Release, via the `Update Changelog on Release` GitHub Action.
- Dependabot now also watches the Docker base image and the Ruby gems (`Gemfile`), in addition to GitHub Actions.

### Changed

- Upgrade base image to Ubuntu 26.04 LTS (from Ubuntu 22.04). Ruby is now 3.3.8 (via `ruby-full`), Python is 3.14.4, and OpenJDK 8/11/17/21 remain available.
- Update Node.js to 24 (latest LTS), from 22.
- Update Android command-line tools (`15859902`), NDK (`r29` / `29.0.14206865`), Flutter (`3.44.6`), bundletool (`1.18.3`), and jEnv (`0.6.0`) to their latest releases.
- Modernize the `SampleProject` test app (Gradle 8.9, Android Gradle Plugin 8.6.1, Kotlin 2.0.20, compileSdk 35) so it builds on the image's default JDK.
- CI/CD now publishes images to `tomcoonen/android-build-box` on Docker Hub.
- Rewrite the compatibility matrices to start fresh at 2.0.0; the `1.x` history now lives with the upstream [`mingc/android-build-box`](https://hub.docker.com/r/mingc/android-build-box/) image.

### Removed

- Remove CircleCI and Travis CI configuration; GitHub Actions is now the sole CI/CD pipeline.

### Fixed

- Correct stale version references throughout the README (Python, Flutter, NDK, Node.js, and the `java -version` / jEnv examples).

## 1.27.0

- PR #173: Upgrade Flutter to 3.16.9 @master-bob
- PR #164: Upgrade to Ubuntu 22.04 LTS @master-bob

## 1.26.0

- Close #140: Update README about jenv usage
PR #132: Adds build tools 33.0.1 and 33.0.2 @master-bob
- PR #129: CI: Fix dockerhub-description password
- PR #124: Multi stage build
- PR #123: CI: Streamline docker build @master-bob
- Update Bundletool to 1.14.0
- Remove python2.7
- Upgrade to Flutter 3.7.7
- Upgrade node to 18.x

## 1.25.0

* Add Java 17. @master-bob
* Android SDK 33 and Newer Implementation @master-bob, @blacix, @hanibalsk
* Add support for SDK version 32 @ramdroid
* Upgrade flutter from 2.10.3 to 3.0.4 @rishavmehra
* Upgrade Node.js to Version 16 @wwmun
* Added pip @iBobik
* Add git-lfs @LeonDevLifeLog

## 1.24.0

* PR #76: Tidy up to reduce image size @ozmium
* Remove Android Platform 25

## 1.23.1

* Remove JDK 16, Android build not support JDK 16 yet.

## 1.23.0

 **NOTE**: missed this tag in DockerHub due to a github action error, should use `1.23.1` instead.

* Upgrade Flutter 2.2.0 to 2.5.1
* PR #71: Ubuntu 20.04, JDK 16, gradle 7.2 @sedwards
* Fix #57: Correct repositories.cfg path
* Add jenv to choose java version

## 1.22.0

* Upgrade Nodejs from 12.x to 14.x
* Push image to docker hub from github action directly.

## 1.21.1

* Update dockerhub build hook.

## 1.21.0

* Upgrade Flutter to 2.2.0
* CI switched from travis-ci to Github Action.
* PR #63: Add cache gradle to README @dewijones92
* PR #62: Make the Android SDK directory writeable @DanDevine
* Fix #60: Remove BUNDLE_GEMFILE env.
* PR #59: Fix #58: Updated README: Run emulator with ADB_INSTALL_TIMEOUT @felHR85

## 1.20.0

* Upgrade Flutter to 1.22.0
* Upgrade NDK to r21d

## 1.19.0

* PR #50: Remove all the "extras" items of local libraries in the Android SDK  @ozmium
* Fix #48: Add timezone setting

## 1.18.0

* Add platform sdk 30 and build build 30.0.0
* PR #47: Remove old Build Tools (versions 24-17), and old Android Platform versions (versions 24-16), and old Google APIs (versions 24-16) @ozmium

## 1.17.0

* Add build-tools;29.0.3

## 1.16.0

* Upgrade Flutter to 1.17.1.

## 1.15.0

* PR #41: Update Dockerfile to install Yarn, fastlane using bundler. @mayankkapoor

## 1.14.0

* Upgrade NDK to r21.
* Upgrade nodejs to 12.x.

## 1.13.0

* Upgrade flutter to v1.12.13+hotfix.8.

## 1.12.0

* Add bundler for fastlane.
* Add Android Platform 29

## 1.11.2

* Fix #34: Add android sdk level 29 license.

## 1.11.1

* Add file, less and tiny-vim

## 1.11.0

* Upgrade NDK from r19 to r20.

## 1.10.0

* Upgrade Flutter from 1.2.1 to 1.5.4.

## 1.9.0

* Upgrade Ubuntu from 17.10 to 18.04.

## 1.8.0

* Upgrade Flutter from 1.0.0 to 1.2.1.

## 1.7.0

* Upgrade ndk from 18b to 19.

## 1.6.0

* Upgrade nodejs from 8.x to 10.x

## 1.5.1

* Do not send flutter analytics

## 1.5.0

* Add Flutter 1.0

## 1.4.0

* Add kotlin 1.3 support.

## 1.3.0

* PR #21: Update sdk to 28.

## 1.2.0

* PR #17: Update sdk to 27.
* PR #20: Fix issue #18 Remove pre-installed x86_64 emulator. Explain how to create and launch an ARM emulator.

## 1.1.2

* Fix License for package not accepted issue

## 1.1.1

* Fix environment variable concatenation

## 1.1.0

* Update to latest sdk 25.2.3 and ndk 13b; add build tools 21.1.2 22.0.1 23.0.1 23.0.2 23.0.3 24 24.0.1 24.0.2 24.0.3 25 25.0.1 25.0.2 25.2.3
* nodejs 7.x and react-native support
* fastlane support

## 1.0.0

* Initial release
* Android SDK 16,17,18,19.20,21,22,23,24
* Android build tool 24.0.2
* Android NDK r13
* extra-android-m2repository
* extra-google-google\_play\_services
* extra-google-m2repository

[Unreleased]: https://github.com/tomcoonen/docker-android-build-box/compare/1.27.0...HEAD
