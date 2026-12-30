# Shinkai Project Changelogs

# December 30, 2026
- Initial version "heptakaideka-deuteros" based on Android 17 QPR2 (android-17.0.0_r2)
- Redesign About phone as Firmware Information with Shinkai Project branding and proper device name display
- Rebrand remaining PixelOS strings across Settings, Updater, and Crowdin to Shinkai Project
- Add Blur Settings with configurable Blur Intensity slider (0%-200%), presets, and live wallpaper blur preview
- Add Expanded blur toggle in Display > Blur to switch between QPR2 expanded blur and QPR0 blur style live
- Add Single tone Quick Settings toggle in Display > Quick settings
- Add Disable split QS in landscape toggle in Display > Quick settings
- Add Disable gesture pill toggle in System > Gestures
- Fix Quick Settings compact media player (2-row artwork-tinted) and Always show brightness slider on QPR2
- Fix duplicate brightness slider overlap during QQS to QS expansion transition
- Port Additional Settings (Default USB configuration, Allow app downgrade, Disable signature verification, Block PairIP license check, Disable Flash SMS)
- Move Default USB configuration out of Developer options into Additional Settings
- Revert custom AppLock overrides to native PixelOS App Lock and drop standalone AppLocker package and duplicate Lock App UI in Sandbox
- Drop redundant Floating rotate button and clean up duplicate preference helpers and unused strings
- Fix Circle to Search default availability persistence on clean flash
- Fix double-press power button custom app launch action
- Port full Spoofing Hub (Play Integrity Fix, TrickyStore, Duck RKP, PixelProps, GameProps, Google Photos unlimited, Netflix spoof) for QPR2
- Port custom_rom_hide, keystore2 certificate post-processor with software fallback, init spoofing, GMS Pixel OTA block, and release-keys/API-level spoofing
- Port AxSandbox isolation (GID, storage, app data, IME isolation, install-source spoofing) for QPR2
- Replace neural voice changer with MiSound DSP preset parameters in AudioFlinger and GameSpace, and fix audioserver UBSan crash in VoiceChangerProcessor
- Keep MediaCodec Surface generations in sync across all builds
- Adapt LMOFreeform DisplayAdapter to Android 17 APIs and use main looper for LMOFreeformUIService Handler
- Update PixelNowPlaying to Shazam-only recognition, add AOD/screen-off auto-identify toggle, lockscreen position dialog, suppress duplicate GMS Now Playing tiles, and fix cleared history reappearing
- AppDataBackup: Drop duplicate progress bar and disable pure AMOLED mode
- ShinkaiWalls: Fix API endpoint, modularize Rust core, and polish M3 Expressive UI
- ParanoidSense: Rename package namespace and update prebuilt blobs
- Recovery: Update Shinkai recovery and fastbootd logos, improve UI padding/margins/card styling, and fix logo mode menu background and header gap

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
