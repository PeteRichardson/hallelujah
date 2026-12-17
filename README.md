# Hallelujah

> _A choir sings "Hallelujah!" when your long build is done._

`hallelujah` is a macOS command-line tool that plays a 2-second excerpt of the
"Hallelujah" chorus from Handel's _Messiah_ and then quits. Put it at the end of
a long build or test run, and you hear when the job is done — you do not have to
watch the terminal. The sound is linked into the binary, so the tool is one
self-contained file with no data files to install. It has no options: it does
one thing only. For a notification with text, use `osascript -e 'display
notification ...'` or a tool like `terminal-notifier` instead.

This is a Swift rewrite of a Macintosh tool from 1991. The original MPW C source
is in [`original-1991/`](original-1991/).

<!-- 🖊 TODO: Set project status — delete the others:
> **Status:** Stable — breaking changes only on major versions.
> **Status:** Maintenance mode — no new features; bug fixes only.
-->

---

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Known Limitations](#known-limitations)
- [How It Works](#how-it-works)
- [History](#history)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

---

## Features

- **Audible "done" signal** — plays a 2.1-second choir excerpt, then exits with status `0`.
- **Single self-contained binary** — the AIFF audio is embedded in the
  `__TEXT,__hallelujah` Mach-O section at link time. Copy the binary anywhere and it works.
- **Blocks until the sound ends** — the next command in a chain starts after the choir stops.
- **Clear failure** — prints a `hallelujah: ...` message to stderr and exits with status `1`
  if the sound is missing or playback cannot start.
- macOS only.

---

## Prerequisites

- **macOS 15** or later (set in `Package.swift`)
- **Swift 6.0 toolchain** or later — Xcode 16+ or the Xcode Command Line Tools

---

## Installation

### From source

There is no package registry release. Build from source:

<!-- 🖊 TODO: The repository has no remote yet. Replace the clone line with the real URL. -->

```sh
git clone https://github.com/PeteRichardson/hallelujah.git
cd hallelujah
swift build -c release
# Binary: .build/release/hallelujah
```

Copy the binary to a directory in your `PATH`:

```sh
cp .build/release/hallelujah /usr/local/bin/
```

### Verify

```sh
hallelujah && echo ok
```

You hear the choir, then `ok`.

---

## Quick Start

```sh
make; hallelujah
```

The choir sings when `make` stops, whether the build passed or failed.

---

## Usage

```
hallelujah
```

The tool has no arguments and no options. It ignores any arguments you give it.

| Exit status | Meaning |
|-------------|---------|
| `0` | The sound played to the end. |
| `1` | No sound is embedded in the binary, or playback failed. A message goes to stderr. |

### Examples

Play the sound only when the build passes:

```sh
swift build && hallelujah
```

Play the sound after every build, pass or fail:

```sh
xcodebuild -scheme MyApp build; hallelujah
```

Play the sound and keep the exit status of the build:

```sh
make test; status=$?; hallelujah; exit $status
```

---

## Known Limitations

- **macOS only** — the tool uses AVFoundation and Mach-O section APIs. It does not build on Linux or Windows.
- **One sound** — to change the sound, replace `Hallelujah.aiff` and rebuild. There is no option to select a different file at run time.
- **No pass/fail difference** — the same sound plays for every result. Use `&&` or `||` in the shell to choose when it plays.
- **Volume** — the sound plays on the default output device at the system volume. If the Mac is muted, you hear nothing.
- **`unsafeFlags` in `Package.swift`** — the linker flags that embed the sound prevent use of this package as a dependency of another Swift package. That is not a use case for this tool.

<!-- 🖊 TODO: Review and expand. -->

---

## How It Works

1. `Package.swift` passes `-sectcreate __TEXT __hallelujah Hallelujah.aiff` to the
   linker. This copies the audio file into the binary.
2. At run time, `Sources/hallelujah/main.swift` calls `getsectiondata` to get the
   bytes of that section.
3. `AVAudioPlayer` plays the bytes. The main run loop turns until playback stops,
   and then the process exits.

This is the modern equivalent of the `'snd '` resource that the 1991 version
read from its resource fork.

---

## History

The 1991 version was a classic Mac OS application, built with MPW. It loaded
`'snd '` resource 11490 and played it with `SndPlay`. Its README said:

> Hallelujah plays a cute 'snd ' resource and quits.
>
> I invoke this app at the end of long compiles.

The current sound is a re-creation from a Creative Commons recording
(see [Credits](#credits)).

---

## Contributing

```sh
swift build
.build/debug/hallelujah
```

There is no test suite. Open an issue before you start a large change.

---

## Credits

The sound is "Hallelujah" from George Frideric Handel's _Messiah_, HWV 56,
performed by the MIT Concert Choir, directed by William C. Cutter. It is
licensed under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).
Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Handel_-_messiah_-_44_hallelujah.ogg).
See [`CREDITS.txt`](CREDITS.txt) for the changes made to the recording.

---

## License

The code is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

The audio file `Hallelujah.aiff` is not covered by the MIT License. It is licensed
under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) — see
[Credits](#credits). Because the build embeds this audio in the binary, a
distributed `hallelujah` binary must also give the CC BY-SA 2.0 attribution.
