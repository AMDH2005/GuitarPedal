# PedalAmp

A custom guitar amp and effects processor, inspired by units like the Neural DSP Quad Cortex. The long-term goal is a standalone pedal running on a Raspberry Pi 5 with a touchscreen. For now the project is software only, built in C++ with [JUCE](https://juce.com/) and developed on macOS.

## Current status

Working:
- JUCE standalone app built with CMake
- Live guitar input through an audio interface to the speakers or headphones
- Distortion effect (soft clipping with `tanh`)
- Two parameters, **Drive** and **Level**, exposed through JUCE's generic editor

Planned:
- Tone control (low-pass filter)
- Modular signal chain using `juce::dsp::ProcessorChain`
- Cabinet simulation with impulse responses
- Touchscreen UI and Raspberry Pi 5 port

## Requirements

- CMake 3.22 or newer
- A C++17 compiler (Xcode command line tools on macOS)
- An audio interface (developed with a Behringer UMC404HD)

## Build and run

```
git clone --recurse-submodules <repo-url>
cd GuitarPedal
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
open $(find build -name "PedalAmp.app" | head -n 1)
```

If JUCE is missing after cloning, run `git submodule update --init`.

In the app, open **Options** and select your audio interface as input and output. Use headphones, or keep the volume low, to avoid feedback.

## macOS microphone permission

macOS needs `NSMicrophoneUsageDescription` in the app's `Info.plist` before it will pass audio input to the app. If the permission popup never appears and the input is silent, check that the key is present:

```
plutil -p build/PedalAmp_artefacts/**/PedalAmp.app/Contents/Info.plist | grep -i microphone
```

If it is missing, add it and re-sign the app:

```
APP=<path to PedalAmp.app>
/usr/libexec/PlistBuddy -c "Add :NSMicrophoneUsageDescription string 'PedalAmp needs your audio interface input to process your guitar.'" "$APP/Contents/Info.plist"
codesign --force --deep --sign - "$APP"
tccutil reset Microphone com.AMDH.PedalAmp
open "$APP"
```

Rebuilding from scratch can remove a manually added key, so repeat these steps after a clean build.

## Project layout

```
CMakeLists.txt        Build configuration
Source/
  PluginProcessor.h   Audio processor (parameters and DSP)
  PluginProcessor.cpp
external/JUCE/        JUCE framework (git submodule)
```
