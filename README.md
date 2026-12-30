# Shinkai Project Changelogs

# December 30, 2026 — Initial "heptakaideka-deuteros" (Android 17 QPR2)

### Base & System
- Initial release of **"heptakaideka-deuteros"** based on Android 17 QPR2 (`android-17.0.0_r2`)
- Redesign **About phone** as **Firmware Information** with Shinkai Project branding and accurate device name readout
- Rebrand remaining PixelOS strings across Settings, Updater, and Crowdin to **Shinkai Project**
- Port **Additional Settings** (*System > Additional Settings*): Default USB configuration (moved out of Developer options), Allow app downgrade, Disable signature verification (CorePatch), Block PairIP license check, and Disable Flash SMS
- Revert custom AppLock overrides to **native PixelOS Android 17 QPR2 App Lock** (*Security & privacy > App lock*) and drop standalone `AppLocker` package and duplicate Lock App UI inside `Sandbox`
- Drop redundant Floating rotate button (natively included in QPR2) and clean up duplicate preference helpers & unused strings
- Fix **Circle to Search** default availability persistence on first boot
- Fix **Double-press power button → Custom app** launch behavior

### SystemUI, Quick Settings & Display
- Add **Blur Settings** (*Display > Blur*) with configurable **Blur intensity** slider (`0%–200%`), quick presets, and live wallpaper blur preview
- Add **Expanded blur** toggle (*Display > Blur*, enabled by default) to live-toggle QPR2 expanded blur (volume panel, power menu, bottom sheets) vs QPR0 minimal blur
- Add **Single tone Quick Settings** toggle (*Display > Quick settings*)
- Add **Disable split QS** in landscape toggle (*Display > Quick settings*)
- Add **Disable gesture pill** toggle (*System > Gestures*) to hide the navigation bar pill while keeping gestures and Circle to Search working
- Fix **Quick Settings compact media player** (2-row artwork-tinted style) and **"Always show" brightness slider** on QPR2 Scene Container
- Fix **duplicate brightness slider overlap** during QQS → QS expansion transition with smooth shared-element handoff

### Spoofing Hub, Privacy & Sandbox
- Port complete **Spoofing Hub** (Play Integrity Fix, TrickyStore, Duck RKP, PixelProps, GameProps, Google Photos unlimited, Netflix spoof) updated for Material 3 Expressive & QPR2
- Port `bionic` & `frameworks/native` `custom_rom_hide`, `system/security` keystore2 certificate post-processor & software fallback, `system/core` init spoofing & GMS Pixel OTA block, `art` reflective Build override, `build/make` & `build/soong` release-keys/API-level spoofing, and `external/rust/crates/openssl` keystore2 linkage
- Port **AxSandbox** isolation (GID, storage, app data, IME isolation, install-source spoofing) adapted for QPR2

### Audio, Apps & Recovery
- `frameworks/av` & `GameSpace`: Replace neural voice changer with **MiSound DSP preset parameters**, optimize DSP, and fix `audioserver` UBSan unsigned integer underflow crash in `VoiceChangerProcessor`
- `frameworks/av`: Keep `MediaCodec` Surface generations in sync across all builds
- `LMOFreeform`: Adapt `LMOFreeformDisplayAdapter` to Android 17 DisplayAdapter/DisplayControl APIs and use main looper for `LMOFreeformUIService` Handler
- `PixelNowPlaying`: Switch to Shazam-only recognition, add screen-off/AOD auto-identify toggle, lockscreen position dialog, suppress duplicate GMS Now Playing tiles, and fix cleared history reappearing
- `AppDataBackup`: Drop duplicate progress bar and disable pure AMOLED mode
- `ShinkaiWalls`: Fix API endpoint, modularize Rust core, and polish M3 Expressive UI
- `ParanoidSense`: Update package namespace and prebuilt blobs
- `bootable/recovery`: Update Shinkai recovery & fastbootd logo images, improve UI padding/margins/card styling, and fix logo mode menu background & header gap

# December 24, 2026
- Update Spoofing Hub
- Fix Sidebar Switch resettings and make search menu work
- switch floating rotate button to show rotation suggestion
- Add disable signature (aka CorePatch) 
- Add Option to battery stats
- Add Quick Settings Menu
- Import Compact Media Player and Switch Compact Position selector
- import Volume Slider On QS And Show Ringer Button on QS 
- Import Auto Brightness to Sliders 
- Implement Show Data Usage
- Always Spoof Google App for CTS Live Translate
- Fix Downgrade App Option Not Work
- Fix Stop Screen Record On GameSpace Not Work
- Fix Tile Editor Drag Auto-Scroll not Work
- Add Tile to Disable Heads-up Notification in-Game
- Add Haptic Feedback to Compose Slider GameSpace

# December 21, 2026
- Add flashlight and custom app double-press power actions
- Add Disable Qs Tile in secure lock screen
- Add Pocket Mode
- Introduce Now Playing 
- Re-evaluate monitoring on wake/unlock DT2S
- Introduce New voice changer in GameSpace

# December 14, 2026
- Revamp UI ShinkaiWalls And Now Move to Jetpack Compose
- Update AppDataBackup To Jetpack Compose
- Now Add Supoort DT2S for Pixel Launcher
- add SandBox And App Lock 
- Revamp UI GameSpace and Mobe from Xml to Jetpack Compose
- Add FPS Meter,DisplayVisualEnhanced,And Edit layout tiles GameSpace
- Resize window sidebar and add more preset aspect ratio window Sidebar
- Settings: Remove legacy spoofing options, PIF, and Keybox settings
- Settings: Remove Hide developer status feature
- Settings: Change kernel version preference to clickable and expandable
- Settings: Add missing Mobile Network Security icon
- Settings: Add Cloudflare, AdGuard, OpenDNS, CleanBrowsing, and Quad9 Private DNS options
- Settings: Implement Spoofing Hub with Play Integrity Fix, TrickyStore, and Duck RKP
- Settings: Add Default USB config, App downgrade, and PairIP block to Additional settings
- UsbDefaultFragment: Allow configuring default USB mode without developer options
- Spoofing: Sync ExpressiveDialogs, PixelProps mainline gate, and Spoofing screen state
- resolve compose focus rings, scrollbars, resources and metrics compilation errors


# October 05, 2026
- fixing biometric bottomsheet insets
- add back Hide ADB and developer setting enable status
- re-add the spoof option feature
- add option toggling suggestions button
- Allow toggle to kill Flash SMS messages
- SystemUI: Screen recorder: keep recordings decodable on-device
- services/display: Allow sunlight HBM to react to ambient lux on manual brightness
- re-add disable data indicator and 4G icon
- Revamp Shinkai walls
- Settings: change Logo on Android Version
- Bluetooth: accept proprietary L2CAP option 0x7F on config
- GameSpace: Introduce Auto Hide Toolbar And Adjust Auto Hide Toolbar Transition Animation
- LMOFreeform: Revamp UI and Migrate to M3E

# September 03, 2026
- intial Version "heptakaideka" Android 17
- introduce New GameSpace And Now Integrate with SideBar
- Update ShinkaiWalls With new style icon App
- introduce new local Backup And Restore App native
- Update ProgressBar PackageInstaller to SquigglyProgressBar 
- update New UI per-app Volume

# August 03, 2026
- introducing Shinkai Walls
- GameSpace: Revamp UI
- Drop all about play integrity fix (we have fenrir hell yeah)
- fixup: Bring back bar battery show percent
- add shinkai project logo on about phone 
- Add Hide ADB & Developer Option Status
- add Partial Screenshot
- also added the shinkai project logo in recovery mode 

# July 13, 2026
- base: support per-app volume
- services: Fixing per-app volume ux
- Adding multi-media focus support
- VolumeHaptics: Tune the primitives
- SystemUI: Introduce Adaptive Playback
- allowing spl downgrade by default
- recovery: Skip verifying packages altogether
- recovery: Make recovery usable on user builds
- recovery: add support for changing slots
- recovery: Add support for AIDL bootcontrol HAL in slot switch option
- recovery: fix PNG color type for logo (RGBA -> Grayscale)


# July 10, 2026

- Revert: Disable blurs during critical thermal state
- Revert: adjust the threshold for disabling blur on thermal status
- Add Charging info on lockscreen
- SystemUI: Fixup FOD
- base: Add private DNS tile
- SystemUI: Add refresh rate tile
- SystemUI: Implement burn-in protection for status bar
- [AAPM] Check radio interface for 2G availability
- wm: don't disable rot hint on low_ram
- fw/b: Suggestion Popup: Tint properly
- SystemUI: Constrain keyguard indication area burn-in offset
- SystemUI: Introduce ringer qs tile
- SystemUI: add volume tile
- base: Rework lock gesture feature
- SystemUI: update ringer tile background color
- base: Adjust card corner radius to 32dp
- SystemUI: Add blur QS tile
- SystemUI: Add haptic feedback for qs footer actions
- SettingsLib: fixing platform apps storage info
- GameSpace: Add auto enable DND if you launch Game
- GameSpace: Drop Notification Tile


## initial version - hekkaideka

- Enable landscape lockscreen flag
- add Support For Game Space 
- add support for LMOFreeform service
- Enable Clone App 
- add Option to disable Data Disabled Indicator icon
- Allow using 4G icon instead of LTE
- add perf activity anim override
- Introduce Force LTE_CA override
- Introduce GamesPropsUtils
