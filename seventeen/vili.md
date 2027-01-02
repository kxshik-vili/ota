First release of PixelOS for the Xiaomi 11T Pro. Everything new since the first test build (31 December 2026).

### New
- Linux 6.12 kernel (6.12.123) instead of 5.4, with BakaSU root built in
- Vili Hub: CPU, GPU, thermal and charging controls in one app, in the app drawer and in Settings
- Redesigned Dolby app with presets for speakers, earbuds, headphones and home theatre
- Updates in Settings: download, install and read the changes on the phone
- New System updates page with the 11T Pro's camera as the progress ring
- New refresh rate page in the display settings
- Saver, Balanced and Fast CPU presets
- Flashlight brightness slider
- The Dolby icon follows your wallpaper colours

### Sound
- Clearer phone speakers with Dolby on, they sounded muffled before
- The Dolby app's pages open and close like the rest of Android, also with the back gesture
- Videos and reels no longer pause at the end of each loop over Bluetooth after a call

### Display
- 120 Hz right after a restart, instead of 60 Hz for the first minutes
- DC dimming works on the new kernel
- The refresh rate drops after one second without touch, to save power
- The screen's colour calibration is applied again, so colours may look slightly different

### Battery and performance
- Less battery use in standby with Bluetooth on
- No more lag at a low battery level
- Touch, scrolling and app launch boosts work on the new kernel, for the CPU, GPU and memory
- Correct battery percentage and charger details
- No more gaps in the battery usage graph
- Compressed memory (zram) set to 6 GB

### Fixed
- A startup hang that could leave the phone in a bootloop
- System updates that downloaded but failed to finish installing
- Stripes at the edge of the camera preview
- Crashes of the thermal profiles page and the Dolby app
- Temperature sensors that were missing on the new kernel

### Changed
- About phone shows only the build ID as the build number
- The Android version page shows the maintainer

### Good to know
- Coming from a build with the 5.4 kernel, back up your data first. The kernel change is a big one.
