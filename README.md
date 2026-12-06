# WAT

An Android app with ten Warli art tasks for fine motor skills and geometrical concepts.

**Author:** Vinod Subramanian, [ORCID 0009-0003-3026-340X](https://orcid.org/0009-0003-3026-340X)

**Affiliation:** Faculty of Disability Management and Special Education (FDMSE), Ramakrishna Mission Vivekananda Educational and Research Institute (RKMVERI), Coimbatore Campus

**DOI (all versions):** [10.5281/zenodo.24810631](https://doi.org/10.5281/zenodo.24810631)

## Project

WAT is part of the Indian Knowledge Systems (IKS) project *Effect of Warli-Art on Enhancing Fine Motor Skills and Learning of Geometrical Concepts among Students with Intellectual Disabilities*.

## What the app does

A home page with a circle of Warli dancers in motion, followed by ten tasks with smiling or sad face feedback:

1. Match the square
2. Trace the circle
3. Make a Warli person from shapes
4. Trace a Warli hut
5. Find the triangles
6. Finish the Warli pattern
7. Sort shapes into baskets
8. Order trees from smallest to biggest
9. Join the dots to make shapes
10. Count the corners

The last page shows "More tasks coming soon..." with an animated Warli drummer. Background music plays while the app is on screen. Requires Android 6 or newer. Version 1.5.

## Teacher mode

For use in classroom studies. Press and hold the words "Powered by: HakunaMatata" on the home page for about two seconds to open the teacher panel.

1. Enter an anonymous child code (for example S01, never a name) and tap **Start session**. A small green dot shows that the session is being recorded.
2. The child uses the app as usual. For each task the app records the time spent and each smiling or sad face shown.
3. Tap **End session** when done. Use **Share raw log** or **Share summary** to send the table (tab-separated text, which pastes into Excel or Google Sheets) by email or WhatsApp.

Nothing is recorded unless a session is started. Data stays on the phone and the app uses no internet or permissions. Deleting the app or its data removes the log, so share it after each session.

The summary counts feedback events (each face shown), not completed tasks. For multi-step tasks and for tracing, each step or pen lift can show a face.

## Download

Get `WAT.apk` from the [latest release](https://github.com/HakunaaaMatataa/wat-app/releases/latest). Android only.

## Development

Developed with AI assistance (Claude).

## Build

Needs a JDK, `aapt`, `dalvik-exchange`, `zipalign`, `apksigner` and the Android 23 platform jar.

    KEYSTORE=/path/to/key.keystore ./build.sh

Keep the signing key and its password out of this repository.

## Third-party material

Logos, Warli artwork and music remain the property of their respective owners.
