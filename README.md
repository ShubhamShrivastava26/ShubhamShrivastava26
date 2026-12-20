# Kumar Shubham

**Mobile engineer · iOS, Android and Flutter**

I've spent five years building and shipping production mobile apps across native iOS, native Android and Flutter. I've worked on teams, built apps as the sole developer and led a project. I take an app from its first screens to the store, and I care most about the parts users only notice when they fail: reliable audio capture, on-device AI, predictable state and accessible, well-crafted interfaces.

**Open to work.** I'm looking for a senior mobile engineering role in iOS, Android or Flutter.

### What I do

- **Native iOS:** Swift and SwiftUI with Swift 6 strict concurrency, audio with AVFoundation and AVAudioEngine, speech recognition, Core ML and Apple's Foundation Models
- **Native Android:** Kotlin and Jetpack Compose with Material 3, coroutines and Flow, and a ViewModel-based architecture
- **Flutter:** a single codebase for iOS, Android and the web, with Riverpod for state
- **AI in mobile apps:** on-device inference, and retrieval-augmented (RAG) chat backed by Pinecone
- **Product design:** I design the interfaces I build, from early layouts to the final UI

### Featured work

**[ResilientRecorder](https://github.com/ShubhamShrivastava26/ResilientRecorder)** · Swift package for iOS and macOS<br>
Crash-safe audio recording. Audio is written in short AAC chunks with an atomically replaced session manifest, so a crash, a memory kill or a dead battery costs seconds instead of the whole recording. It recovers unfinished sessions with SHA-256 integrity checks, handles calls, Siri and route changes, records in the background, and ships an optional upload queue with exponential backoff. Built with Swift 6 actors and no dependencies, tested on macOS and the iOS Simulator in CI, and released as 0.1.0.

**[Mesh Studio](https://github.com/ShubhamShrivastava26/mesh-studio)** · iOS, SwiftUI<br>
A design tool for iOS 18's `MeshGradient`. You shape a gradient by dragging control points, animate it, preview it behind real screens and export clean SwiftUI code. Under the hood: constraint-aware grid editing that keeps edges intact, bilinear resampling when the grid is resized, and a code generator that reproduces the live animation exactly.

**[Palette Lab](https://github.com/ShubhamShrivastava26/palette-lab)** · Flutter for iOS, Android and the web<br>
Extracts a colour palette from any photo with k-means clustering in CIELAB space, running in a background isolate, then checks every colour pair against WCAG contrast and exports Flutter themes, SwiftUI and CSS. The colour maths and clustering are written from scratch, with 40 tests and CI on every pull request.

**[Motion Lab](https://github.com/ShubhamShrivastava26/motion-lab)** · Android, Jetpack Compose<br>
A tool for tuning spring and tween animations and exporting Compose code. Its graphs come from a closed-form damped oscillator, so they match what Compose actually plays, and its previews animate without recomposing. It uses Navigation 3 with an adaptive layout for phones and tablets, and keeps all the physics in a pure Kotlin module covered by unit tests.

### Toolbox

| Area | Tools |
| --- | --- |
| Languages | Swift, Kotlin, Dart |
| iOS | SwiftUI, Observation, Swift Concurrency, AVFoundation, Speech, Core ML, Foundation Models, Swift Package Manager, Swift Testing |
| Android | Jetpack Compose, Material 3, Coroutines, Flow, ViewModel, DataStore, Navigation, Gradle |
| Flutter | Riverpod, Material 3, isolates, widget testing |
| Practice | Git, GitHub Actions, unit and UI testing, accessibility (VoiceOver, Dynamic Type) |

### Get in touch

I'm open to senior mobile roles and happy to talk about what your team is building. Some of my design work is on [Behance](https://www.behance.net/shubhxm).
