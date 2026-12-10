## IDnow - DocIDV SDK Changelog - Android

## [1.20.1] - 2026-12-08
### Fixed
Internal bug fixes and stability improvements.

## [1.20.0] - 2026-12-07
### Added
The SDK can now read identity document chips with IDnow's in-house NFC component.
The retry screen can now be configured to be hidden.
Identifications started on rooted or emulated devices can now be detected and blocked.

### Fixed
Internal bug fixes and stability improvements.

## [1.19.0] - 2026-11-03
### Fixed
Smoother loading transition when starting a video identification.
Fixed a black overlay appearing on the 'Activate NFC' screen on Android in dark mode.

## [1.15.0] - 2026-10-14
### Added
Add a new optional informational screen to help the user in some flows.

## [1.14.1] - 2026-09-30
### Added
This is a technical maintenance release with no user-facing changes.

### Fixed
Internal bug fixes and stability improvements.

## [1.14.0] - 2026-09-24
### Added
Email OTP: Users can now receive their one-time password via email in addition to SMS, choose their preferred delivery method upfront, and switch between SMS and email channels during the OTP step without restarting the session.
Multiple document flow: The identification flow now supports multiple document types with a refreshed design.
EU Citizen Card: Added recognition of the EU Citizen Card as a supported identity document type, with correct label display throughout the identification flow.
Unsupported document screen: When a user presents a document type not supported or not allowed by the customer configuration, they now see a dedicated screen with clear guidance instead of a generic error.
Greek language support: Greek (el) is now available for NFC and liveness steps.

### Fixed
Fixed an issue where users were unable to complete the liveness step in certain scenarios (Facetec component updated).
Fixed an issue where the NFC Read ID step was not shown when required.


## [1.13.0] - 2026-09-03
### Added
Update default colors and fonts to match new brand.
Use custom tabs to display legal links instead of opening external browser.
Display an error when documents for QES are missing.
Add 16 Kb support to our tracking library.

### Fixed
Fix an issue where liveness could not start on the second ident.

## [1.12.0] - 2026-08-03
### Added
- Improved the handover experience between desktop and mobile.
### Fixed
- Fixed a crash when the app was force stopped by the system.

## [1.11.0] - 2026-07-15
### Added
- Handle download of pdf in QES web flow.

## [1.10.0] - 2026-07-08
### Added
- Passport signature page extraction.
### Fixed
- Fix crash on bank transfer start when FR language was used.

## [1.8.0] - 2026-06-09
### Added
- QES functionality for automated and hybrid flows.
- For now QES feature supports IDnow QTSP only.
### Fixed
- Fixed few crashes and other minor issues preventing user to easily quit the flow.
- Functional and accessibility bug fixes.

## [1.7.0] - 2026-04-23
### Added
- Update eID Sdk version to 1.2.1
### Fixed
- Fixed an error with the 5 Pin flow

## [1.6.0] - 2026-03-25
### Added
- Modular Architecture 
    - The SDK has been restructured into independent modules
    - io.idnow.docidv:core — New base module, required by all other modules.
    - io.idnow.docidv:ai — Contains the existing SDK functionality (document capture, biometric liveness, identity verification).
    - io.idnow.docidv:eid-governikus(new, optional) — German eID chip reading via Governikus (requires minSdk 28).
- BOM Support
    - Added Bill of Materials (io.idnow.docidv:bom) for simplified dependency version management.
### Notes    
- The public API is unchanged — no code changes required on the integration side. 
- Replace the single io.idnow.docidv.android.sdk:docidv dependency with core + ai (minimum setup).
- It is also possible to keep io.idnow.docidv.android.sdk:docidv for now but it will be removed in a future release.


## [1.3.0] - 2026-02-12
### Fixes
- Country names are now translated into the set language correctly during the country selection on OTP screen
- Bugfixes and technical improvements.
## [1.2.0] - 2026-01-22
### Added
- Accessibility Enhancements:
    - Further progress toward full WCAG 2.1 compliance.
    - More components updated for improved accessibility.
    - Liveness now accessible across multiple backend vendor options.
- Design & Customization
    - Configurable design themes tailored to customer requirements.
    - Support for light and dark mode.
    - Custom Lottie animations now supported.
    - 
### Fixes:
- Functional and accessibility bug fixes • Stability enhancements • Overall UX refinements

## [1.1.0] - 2025-11-18
### Added
- Screen redesign to comply with Android accessibility guidelines.
- Support for light and dark mode.
- Adjustable text size and spacing (honors system preferences).
- Improved compatibility with TalkBack and screen readers (labels, focus order, actions).
- Enhanced color contrast for better readability.
- Clear announcements for component states (error, selected, disabled, progress).
- Visible and consistent focus indicators.
- Proper content descriptions for images and icons.

### Fixes:
- Optimized memory usage and app responsiveness.
- Several bugfixes to improve user experience.

## [1.0.2] - 2025-08-13
### Added
- Biometric fixes and 16kb support

## [1.0.0] - 2025-06-24
### Added
- This is an initial version of DocIDV SDK with AutoIdent flow support