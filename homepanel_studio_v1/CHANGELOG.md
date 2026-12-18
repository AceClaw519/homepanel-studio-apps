# Changelog

## 1.0.10

- **Video backgrounds:** Choose from six new looping videos in Background Manager. Your current backgrounds stay unchanged, and deleted starter videos won’t return after an update.
- **Design with AI:** Download the dashboard design guide from the Dashboard Library or the editor’s Dashboard actions (•••) menu to use with your own AI assistant.
- **Camera imports:** When you import a dashboard, HomePanel Studio looks for matching motion sensors for cameras that don’t have one assigned. Existing assignments are preserved.
- **Light controls:** Copy from and Apply to now hide unavailable lights and recheck them before transferring settings.

## 1.0.9

- Add a shared Widget font with individual text overrides across multi-text widgets.
- Apply to all text reconnects hidden and visible text without resetting other styling.
- Keep Typography with the existing widget accordion sections and collapsed by default.
- Include fan slider endpoints and speed-choice labels in shared typography.
- Preserve existing saved-dashboard fonts and intentionally different preset fonts.

## 1.0.8

- Automatically route Polar keys to the verified public Polar service while preserving existing Lemon Squeezy licenses.

- Add local license removal without needing the original key; its activation slot remains used.
- Allow another eligible key after local removal, retaining the old slot and reusing previous keys without duplicate slots.
- Add Buy Now and Activate Pro actions to the Free dashboard library, Add dialog and License settings.
- Clarify Pro licensing copy and preserve dashboards, saved widget settings and installation identity.
- Improve activation checkpoint resilience without weakening recovery safeguards.

## 1.0.7

- Add Smart Guides, enabled by default, for edge and center alignment while moving widgets and containers.
- Add an independent Full Guides toggle so full-length edge lines can be shown alongside Smart Guides.
- Add Polar license-key compatibility while retaining existing signed licenses and Lemon Squeezy receipt verification.
- Allow activation with a different eligible live key after confirmed deactivation, without resetting the installation.
- Keep active and uncertain licensing operations protected against key switching; preserve dashboards and saved Pro widget settings.

## 1.0.6

- Add a versioned AI knowledge download under Settings → Help, with public-safe guidance and exact configuration vocabulary.
- Unify widget destinations in an Add to… picker across the sidebar, right-click menu and Add dialog; reveal overlay destinations after completed placement.
- Restore clear Container/Panel tips naming both the left-panel and right-click entry points.
- Preserve light brightness when changing color or white tone.
- Prevent native browser selection/drag from taking over canvas editing; polish assignment and footer controls.
- Hide inactive camera hover controls in noninteractive editor previews.
- Preserve existing dashboards, installation data and major-v1 licensing.

## 1.0.5

- Close directly opened fullscreen cameras in one dismissal without revealing a skipped popup.
- Keep the full live camera frame visible on ultrawide and phone displays.
- Quiet dashboard camera motion alerts and visual effects while watching a live camera; fresh events resume after closing.
- Remove the dashboard context menu that interfered with widget hold gestures.
- Clarify installation and login-recovery documentation; preserve existing dashboards and v1 licensing.

## 1.0.4

- Refine Settings layout and active-license management.
- Add threshold icon colors to Gauge/Progress Bar and percentage-based Weather sizing.
- Align State widget identity controls and group camera behavior settings in Content.
- Add independent camera name, timestamp and status positions; separate captions from the gradient.
- Clarify static camera glow and fix its tooltip/switch styling.
- Fix a dropped first click after returning from a light settings flow to the dashboard library.
- Preserve existing dashboards, installation data and major-v1 licensing.

## 1.0.3

- Add dashboard screensaver modes, conditional widget visibility and clearer editor navigation/recovery.
- Expand analog and digital clock, thermostat and weather system presets; refine weather details and Meteocons.
- Improve Picture source selection, camera motion-device matching and low-frame-rate camera viewing.
- Polish quick-setting icon styles, layered editor dismissal and Panel placement guidance.
- Preserve existing dashboards, installation data and major-v1 licensing.

## 1.0.2

- Add Picture widgets with a separate image library, HA image entities, framing controls and fullscreen viewing.
- Add the official cyan HomePanel Studio icon and logo to Home Assistant's app listing.
- Improve camera presets, motion defaults, overlay activity handling and editor selection/resizing.
- Refine manual editor tabs, grid appearance/history and shared surface controls.
- Preserve existing saved dashboards, v1 licensing and installation data.

## 1.0.1

- Updated widget system presets and saved-control compatibility corrections.
- Improved accessibility, Camera modal and tap behavior, Media controls, State dismissal and Weather forecast date agreement.
- Retains major-v1 data, installation identity, key-only licensing and Supervisor-managed Home Assistant connection.
- Same-major update test release. No automatic saved-widget appearance migration.
- ARM64 (aarch64) image added October 29 from the same 1.0.1 application source for Raspberry Pi hardware testing. The existing amd64 image is unchanged. 32-bit ARM is not supported.

## 1.0.0-beta.8 — experimental beta

- Supervisor-managed installation with persistent data and prebuilt amd64 image.
- Automatic server-side Home Assistant connection and direct LAN Web UI.
- Cold backup policy, storage-major guard and one-time configuration-based login recovery.
- Existing key-only Pro activation; installation ID remains in Diagnostics.

Real HAOS install/update/backup restore and viewing-device acceptance remain pending.
