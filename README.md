<p align="center">
  <img src="icon.png" width="128" alt="Umbra icon">
</p>

<h1 align="center">Umbra</h1>

<p align="center">A jailbreak tweak that lets you hide conversations in Apple's Messages app.</p>

<p align="center">
  <a href="https://github.com/liamschwie/Umbra/releases"><img src="https://img.shields.io/github/v/release/liamschwie/Umbra?include_prereleases&label=release&color=7c3aed" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/iOS-15.0%2B-7c3aed" alt="iOS 15.0+">
  <img src="https://img.shields.io/badge/jailbreak-rootful%20%7C%20rootless%20%7C%20roothide-7c3aed" alt="Rootful, rootless and RootHide">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-7c3aed" alt="GPLv3"></a>
</p>

## How It Works

Umbra removes hidden conversations from your normal Messages list and search results. It does not delete any messages.

## Usage

To hide a conversation, swipe right on it and tap **Hide**. For a pinned conversation, press and hold it and choose **Hide**.

To view your hidden conversations, open Messages search and type:

```text
open umbra
```

To return to your normal conversations, search for:

```text
close umbra
```

While viewing hidden conversations, use the same swipe or press-and-hold menu and choose **Unhide**.

## Compatible Versions

Umbra has been tested on iOS 16.2 and 16.3 with Dopamine and ElleKit. Other iOS versions are not currently guaranteed.

## Installation

### From a .deb (Releases)

1. Download the package for your jailbreak from [Releases](https://github.com/liamschwie/Umbra/releases):

   | Jailbreak | Package ends in |
   | --- | --- |
   | Rootless (Dopamine, palera1n) | `_iphoneos-arm64.deb` |
   | RootHide (Dopamine RootHide, Relaxin) | `_iphoneos-arm64e.deb` |
   | Rootful (unc0ver, checkra1n, palera1n rootful) | `_iphoneos-arm.deb` |

2. Install it with Sileo, Zebra, or Filza.
3. Respring.

### Building from source

Requires [Theos](https://theos.dev/docs/installation). RootHide packages also need [RootHide Theos](https://github.com/roothide/theos).

```bash
git clone https://github.com/liamschwie/Umbra.git
cd Umbra
make package FINALPACKAGE=1    # rootless package in packages/
./scripts/build-release.sh     # rootful, rootless and RootHide packages in packages/
```

## Requirements

- Jailbroken iOS 15.0 or later (rootful, rootless, or RootHide)
- A tweak injection platform such as ElleKit, Substitute, or Substrate

## License

This project is made available under the [GNU GPLv3](LICENSE).

<sub>Made by [liamschwie](https://github.com/liamschwie) · [More tweaks](https://github.com/search?q=user%3Aliamschwie+topic%3Ajailbreak-tweak&type=repositories)</sub>
