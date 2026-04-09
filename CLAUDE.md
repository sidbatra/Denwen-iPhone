# CLAUDE.md - Denwen iPhone App

## Project Overview

Denwen is a location-based social iOS app (Objective-C, iOS SDK ~5.x era) that lets users discover and follow places, post items (text/photo/video) at places, and interact with other users. The app version is **3.1** with bundle ID `com.denwen.denwenexperiment`.

The backend is a Ruby on Rails API server. Media uploads go to Amazon S3. The app supports push notifications (APNS), Facebook Connect, and Twitter integration.

## Repository Structure

```
Denwen-iPhone/
├── Denwen/                      # Main Xcode project
│   ├── Denwen.xcodeproj/        # Xcode project file
│   ├── Classes/                  # All application source code (.h/.m/.xib)
│   ├── External/                 # Third-party libraries (vendored)
│   ├── resources/                # Images, icons, plists
│   ├── Denwen-Info.plist         # App configuration
│   └── MainWindow.xib            # Root XIB
├── POC/                          # Proof-of-concept Xcode projects
├── binaries/                     # Archived IPA builds (2.0, 2.1, 3.0, 3.1)
├── apns_dev/                     # APNS development certificates
├── apns_exp_dev/                 # APNS experimental dev certificates
├── apns_prod/                    # APNS production certificates
├── script/                       # Helper scripts (commit)
├── *.p12                         # Signing keys (dev, distribution, APN)
└── README                        # Brief project description
```

## Architecture

### Naming Convention

All application classes use the `DW` prefix (e.g., `DWPlace`, `DWUser`, `DWItem`). Constants use `k` prefix for newer-style (`kKeyName`, `kNUserLogsIn`) and `SCREAMING_CASE` for legacy-style (`SCREEN_WIDTH`, `JPEG_COMPRESSION`).

### Core Models (`DWPoolObject` subclasses)

Models inherit from `DWPoolObject`, which integrates with `DWMemoryPool` for object reuse. Each model has a `databaseID` primary key and supports `populate:` / `update:` from JSON dictionaries.

- **`DWUser`** - User profiles (name, email, photo URLs, social tokens)
- **`DWPlace`** - Locations (name, coordinates, address, hashed ID, followers)
- **`DWItem`** - Posts at places (text data, attachment, user, place, timestamps)
- **`DWAttachment`** - Media attached to items (images, videos with multiple size URLs)
- **`DWFollowing`** - User-to-place follow relationships
- **`DWTouch`** - User interactions/likes on items

### Singletons (use `SynthesizeSingleton.h` macro)

- **`DWSession`** - Current user session, login state, location, persists to `NSUserDefaults`
- **`DWMemoryPool`** - Object pool indexed by class type and database ID, prevents duplicate model instances
- **`DWPlacesCache`** - Caches nearby and followed places arrays
- **`DWRequestsManager`** - Central API for all network operations
- **`DWCreationQueue`** - Manages async post/upload creation with retry support
- **`DWNotificationsHelper`** - Handles push notification routing (live vs. background)

### Networking Layer

- **`DWRequest`** (extends `ASIFormDataRequest`) - Base request class with success/error notification names
- **`DWDenwenRequest`** - API requests to the Denwen Rails backend
- **`DWS3Request`** - File uploads to Amazon S3
- **`DWImageRequest`** - Image downloads with caching
- **`DWRequestsManager`** - Facade that constructs and dispatches all requests

Requests communicate results via `NSNotificationCenter`. Notification names are defined as constants in `DWConstants.h` (prefixed with `kN`).

### View Controllers

The app uses a **custom tab bar** (`DWTabBarController` + `DWTabBar`) with three tabs:
1. **Places** (index 0) - `DWPlacesContainerViewController` with segmented sub-views:
   - `DWPopularPlacesViewController` - Trending places
   - `DWNearbyPlacesViewController` - Location-based places
   - `DWSearchPlacesViewController` - Place search
   - `DWFollowedPlacesViewController` - User's followed places
2. **Create** (index 1) - `DWCreateViewController` (modal, camera/text post)
3. **Feed** (index 2) - `DWItemsContainerViewController` with:
   - `DWFollowedItemsViewController` - Feed of items from followed places
   - `DWNotificationsViewController` - Touches/interactions

Other key view controllers:
- `DWPlaceViewController` / `DWPlaceDetailsViewController` - Place profile and details
- `DWUserViewController` - User profile
- `DWLoginViewController` / `DWSignupViewController` - Auth flows
- `DWSplashScreenViewController` / `DWIntroPaneViewController` - Onboarding
- `DWShareItemViewController` - Social sharing
- `DWProfilePicViewController` - Profile photo management
- `DWCameraOverlayViewController` - Custom camera UI
- `DWWebViewController` - In-app browser

### Custom UI Components

- **`DWTabBar`** / **`DWTabBarController`** - Custom tab bar (not `UITabBarController`)
- **`DWNavigationBar`** - Custom navigation bar styling
- **`DWTitleView`** / **`DWPlaceTitleView`** / **`DWUserTitleView`** - Nav bar title views
- **`DWSegmentedControl`** - Custom segmented control for sub-tab navigation
- **`DWImageView`** - Async image loading view
- **`DWItemFeedCell`** / **`DWPlaceFeedCell`** / **`DWTouchCell`** - Custom table cells
- **`DWPostProgressView`** - Upload progress indicator
- **`DWDoneButtonView`** - Reusable done button

### Manager Classes

- **`DWItemsManager`** - Parses item JSON arrays into model objects
- **`DWPlacesManager`** - Parses place JSON arrays into model objects
- **`DWTouchesManager`** - Parses touch JSON arrays
- **`DWSharingManager`** - Sharing via Facebook, Twitter, email, SMS
- **`DWProfilePicManager`** - Profile photo upload management
- **`DWGUIManager`** - UI helper utilities
- **`DWFacebookConnect`** / **`DWTwitterConnect`** - Social auth wrappers

### Categories

- **`NSString+Helpers`** - HTML encoding, AES128 encryption, SHA256 hashing
- **`NSData+Crypto`** - Cryptographic data helpers
- **`UIImage+ImageProcessing`** - Image resizing/processing

## Third-Party Libraries (Vendored in `Denwen/External/`)

| Directory | Library | Purpose |
|-----------|---------|---------|
| `ASI/` | ASIHTTPRequest | HTTP networking, S3 uploads |
| `Facebook/` | Facebook iOS SDK | Facebook Connect / sharing |
| `Twitter/` | Custom Twitter OAuth | Twitter authentication |
| `JSON/` | SBJson | JSON parsing |
| `EGO/` | EGORefreshTableHeaderView | Pull-to-refresh |
| `MUD/` | MBProgressHUD | Loading spinners |
| `Reachability/` | Apple Reachability | Network status checking |
| `REGEXKIT/` | RegexKitLite | Regex support |
| `INTERACTIVELABEL/` | InteractiveLabel | Tappable label links |
| `KTTEXTVIEW/` | KTTextView | Custom text view |
| `DD/` | DDAnnotation | Map pin drag-and-drop |
| `SynthesizeSingleton.h` | Singleton macro | Thread-safe singleton pattern |

## Key Configuration

### Build Modes

Controlled by `#ifdef PRODUCTION` in `DWConstants.m`:
- **Production**: Points to `denwen.com`, production S3 bucket (`denwen`), production Facebook app
- **Development** (default): Points to `sbat.denwen.com`, dev S3 bucket (`tenwen`), experimental Facebook app

### URL Schemes

The app registers custom URL schemes: `denwen://`, `sbat.denwen://`, and Facebook callback URLs.

### Constants

All constants are centralized in `DWConstants.h/.m`:
- Server configuration and S3 credentials
- JSON key names for API parsing
- `NSNotification` names (prefix `kN`)
- UI dimensions and styling constants
- User-facing message strings
- Social API keys (Twitter OAuth, Facebook App ID)

## Communication Patterns

The app relies heavily on **`NSNotificationCenter`** for decoupled communication:
1. Network requests fire named notifications on completion/error
2. View controllers observe relevant notifications to update UI
3. Session changes, location updates, and tab changes broadcast via notifications
4. Notification names are all defined in `DWConstants.h`

## Memory Management

This is a **manual reference counting (MRC)** codebase (pre-ARC). All classes use explicit `retain`/`release`/`autorelease` and `dealloc` methods. The `DWMemoryPool` singleton provides an object-pooling layer for models to avoid duplicate instances.

## Development Conventions

- **File organization**: All source files (.h, .m, .xib) are in `Denwen/Classes/` (flat structure, no subdirectories)
- **Pragma marks**: Methods are organized using `#pragma mark -` section dividers and `//---` comment separators
- **Private methods**: Declared in `ClassName(Private)` categories in the header file
- **Delegate protocols**: Defined at the bottom of the header file for the delegating class
- **Properties**: Use underscore-prefixed ivars (`_propertyName`) with `@synthesize property = _property`
- **XIBs**: Colocated with source files in `Classes/`, some views are built programmatically
- **Image assets**: Retina (@2x) and standard versions in `resources/`

## Git Workflow

- Primary development branch: `master`
- The `script/commit` helper stages `Classes/`, `External/`, and `resources/` then commits
- Binary IPA releases are stored in `binaries/` by version number

## Important Notes for AI Assistants

- This is an MRC (non-ARC) Objective-C project. Always use `retain`/`release`/`autorelease` properly. Never use ARC syntax.
- All new classes should use the `DW` prefix.
- New constants should go in `DWConstants.h/.m` following existing naming patterns.
- The app uses `NSNotificationCenter` for cross-component communication, not delegation chains or blocks.
- Models must inherit from `DWPoolObject` and integrate with `DWMemoryPool` if they represent API entities.
- Network calls go through `DWRequestsManager` - do not create ad-hoc network requests.
- The UI is portrait-only (`UIInterfaceOrientationPortrait`).
- The project targets pre-iOS 6 APIs (manual rotation handling, pre-Auto Layout).
- Be careful with certificates and keys (`.p12` files, `apns_*/` directories) - do not modify or commit changes to these.
- The `DWConstants.m` file contains API keys and S3 credentials that differ between PRODUCTION and development builds.
