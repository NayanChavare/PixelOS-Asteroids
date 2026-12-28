Note : 
*** Due to the limitation of storage on my drive I will only be keeping 5 latest build. ***

28/12/26
- Fixed ringtone / multi-sink audio routing when Bluetooth headphones are connected
- Fixed Dolby Codec2 service crashes on boot
- Fixed tap-to-show ambient display waking the full screen
- Fixed display ESD state lockout on ignored status failures
- Fixed ParanoidGlyph crash and SELinux denials on Bluetooth toggle

19/12/26
- Initial Android 17 QPR2 build (December 2026 security patch)
- Added PixelOS OTA Updater support
- Upstreamed kernel to 6.1.195 with Nothing OS & CLO fixes (charging, audio, Wi-Fi stability)
- Updated vendor/firmware to Asteroids_C5.0-261209-1815
- Updated Nothing Camera to 17.0.01.11.01 (C5.0)
- Improved status bar padding and centered display cutout bounding rect
- Fixed EuiccGoogle boot crashes on non-eSIM variants
- Fixed Dolby UI and Wi-Fi Display compatibility for Android 17 QPR2
- Optimized system and performance

10/12/26
- December Security Patch
- Upstream Kernel to 6.1.193
- Improved overall smoothness and stabilty
- Update firmware/vendor to Asteroids_C5.0-261106-1007

10/11/26
- Switched to 6.1 kernel
- November Security Patch
- Shipped with NT cam and Assist Key
- Improved fingerprint sensor responsiveness and wake-up
- Removed double tap to wake in favor of native single tap to wake
- General kernel stability and power optimizations
- Added pocket mode
- Added auto glyph animation generate (bngc like)
- Improved dolby (dolby settings is strictly in settings page now no separate app icon)
- Update firwmare/vendor to Asteroids-C5.0-261023-2146

12/09/26
- September Security Patch
- Switch to Qualcomm Perf2 PowerHALs
- Disabled CLO specific features not applicable to PixelOS
- Allowed SurfaceFlinger to use the big cluster
- Opt for left volume panel

02/09/26
- Improved overall smoothness
- Fixed Dolby crashes

22/08/26
- August Security Patch
- Initial A17 release
- Updated firmware to Asteroids_B4.1-260810-1153

08/04/26
- April Security Patch
- Fixed ghost charging bug (Again, if still face it please provide logs)
- Improved overall stability
- Glyph: Read animations from /sdcard (directories created on launch)
- Glyph: Notify about conflicts with pulse visualizer + disable glyph visualizer when pulse is enabled
- Glyph: Give flip to glyph its own section and preview, allow using any notification animation
- Glyph: Cancel pending notification animations when notification is dismissed
- Glyph: Add extra visualizer modes, tweak band trigger mode (default) slightly
- Glyph: Import icons for most top-level prefs
- Glyph: Add tile for flip to glyph
- Glyph: Allow customizing allowed apps for media progress
- Glyph: only play flip animation when idle
- Glyph: consider progress for idle status

03/04/26
- Fixed a bug where the screen would sometimes unexpectedly go black when stepping into direct sunlight.
- Smoothed out brightness transitions. The screen will now adapt much more naturally to sudden lighting changes without any harsh, sudden jumps in brightness.
- Building on the thermal profiles added in the last update, the display now features smarter heat management. If the phone gets a bit too warm outdoors, it will safely step down the peak brightness instead of crashing the panel.

27/03/26
- Possibly fixing the Ghost Charging Bug (Charging Visual Bug)

18/03/26
- Fixed Screen crashing or going black in direct sunlight or if the device gets warm (added proper thermal dimming)
- Improved HBM for better outdoor visibility
- Improved HDR brightness 

14/03/26
- Hotfix Update
- Fixed occasional lags

13/03/26
- Fix SF dropping to 90hz on transitions
- Potentially fix bluetooth call audio issue
- Update firmware/vendor from NOS B4.0-260225-1824
- Enable haptic effect when moving text selection handle
- Switch to slider preference for glyph brightness

01/03/26
- Signed Build
- Fixed lags in Launcher possibly on other apps as well

24/02/26
- Initial QPR2 Update
- Fix a potential race with refresh rate and LHBM

21/02/26
- Hotfix update (Final Build)
- Switch to PixelOS Dolby
- Fixed Green tint @60Hz

17/02/26
- Final QPR1 release
- Dolby included
- Fix bootloop issues
- Fix UDFPS animation vertical offset
- Glyph: Fix torch turning off when device goes to sleep
- Glyph: Fix torch tile sometimes reporting being enabled when it isn't

12/02/26
- Vibrator shouldn't skip some effects anymore (e.g: keyboard presses)
- Slightly raise strength for "light" haptic effects
- Import icon for glyph torch QS tile
- Fix glyph battery saver toggle being checked by default
