# README

## Project name

**Working title:** Content Block

## Overview

This project is an Android app built in **Kotlin**. The goal is to create an original app inspired by the workflow of an existing free/paid app, without copying proprietary branding, assets, or backend services.

The app will initially target a simple, maintainable MVP that can be developed iteratively with AI-assisted coding. The initial focus is on local-only configuration and a narrow first use case: blocking one configured installed app by detecting when it is on screen and drawing a full-screen blocking overlay when the configured criteria are met.

## Goals

* Build a working Android app in Kotlin
* Recreate the core utility/value of the reference app in an original implementation
* Keep the architecture simple and easy to extend
* Ship an MVP before adding advanced features

## Non-goals

* Cloning proprietary branding or visual assets
* Reverse engineering private APIs without permission
* Supporting every edge case from the reference app in v1
* Premature optimization or over-engineering

## Tech stack

* **Language:** Kotlin
* **Platform:** Android
* **IDE:** Android Studio
* **UI:** Jetpack Compose
* **Build:** Gradle
* **Architecture:** Simple MVVM with light clean boundaries
* **Storage:** Local-only configuration storage (likely DataStore to start)
* **Networking:** None for MVP
* **Testing:** JUnit, Compose UI tests

## Project status

Planning / specification

## MVP principles

1. Start with the smallest useful version
2. Prefer local-first/simple implementations where possible
3. Add only the screens and features needed for the first usable release
4. Keep dependencies minimal

## Initial milestones

1. Define app concept and user value
2. Write product/technical spec
3. Create Android project scaffold
4. Build first vertical slice
5. Test MVP flow end-to-end
6. Iterate on UX and polish

## Running the project

*TBD once project scaffold exists*

## Build notes

*TBD*

## Testing

*TBD*

## Roadmap

* [ ] Finalize product scope
* [ ] Finalize technical architecture
* [ ] Create MVP backlog
* [ ] Implement first screen
* [ ] Implement core flow
* [ ] Add persistence/networking as needed
* [ ] Add tests

---

# PRODUCT + TECH SPEC

## 1. Project summary

**Working title:** Content Block

**One-line description:**
An Android app for blocking distracting installed apps by detecting when they are on screen and covering them with a blocking overlay based on user-defined rules.

**Reference inspiration:**
An app-blocking and distraction-reduction tool that detects selected apps on screen and prevents their use by covering them with a blocking screen under configured conditions.

## 2. Problem statement

Users currently rely on an existing app that blocks distracting content and usage through configurable rules, such as blocking selected apps or websites during scheduled periods. The goal of this project is to build an original Android alternative that covers the key need with a simpler, personally controlled, local-first implementation.

## 3. Target user

**Primary user:**

* The builder/user themselves initially

**Possible future users:**

* People with the same need/workflow

## 4. Core user need

The app should let a user quickly and reliably complete the main task of the reference app with minimal friction.

## 5. MVP scope

### Must-have

* A working Android app shell
* The ability to configure one installed target app to block
* The ability to enable or disable blocking manually with a simple toggle
* Detection of when the target app is on screen
* A full-screen blocking message shown as an overlay when the block criteria are met
* Local persistence of blocking configuration
* A basic screen showing current block status/configuration
* Reasonable error handling
* Clear, simple UI

### Nice-to-have

* Advanced customization
* Cloud sync
* Export/import
* Notifications
* Widgets
* Authentication

### Out of scope for v1

* Complex multi-user features
* Payment/subscription support
* Admin tooling
* Large-scale backend systems
* Broad website filtering support beyond the simplest viable approach
* Feature parity with the reference app

## 6. User stories

* As a user, I want to configure one distracting installed app to be blocked
* As a user, I want blocking to activate when I manually turn it on
* As a user, I want the app to detect when the blocked app is on screen and immediately cover it
* As a user, I want the block screen to have no bypass control
* As a user, I want the configuration to persist after restarting the app
* As a user, I want to see whether blocking is currently active
* As a user, I want useful feedback when something fails

## 7. Functional requirements

### FR1: App startup

* The app launches to a clear home/start screen
* The primary action is obvious

### FR2: Core workflow

* User can select or configure one installed target app to block
* User can enable or disable blocking manually
* App detects when the configured target app is in the foreground or on screen
* App displays a full-screen blocking message overlay when the block is enabled and criteria are met
* The block screen contains no bypass action
* User must return to the Content Block app itself to change configuration
* App shows current status, including whether blocking is active

### FR3: Persistence

* App stores only the minimum data required for the MVP
* Stored data survives app restarts
* Stored data includes the selected blocked app and whether manual blocking is enabled

### FR4: Validation and errors

* Invalid input is handled gracefully
* Missing permissions or required special access are explained clearly
* Failures show readable messages
* App should not crash during expected error cases

### FR5: Settings/basic preferences

* Minimal settings only if they materially improve the MVP
* User can review and edit the single configured blocked app
* User can enable or disable the block manually from within Content Block

## 8. Non-functional requirements

* **Maintainability:** straightforward project structure; easy to modify with AI assistance
* **Performance:** app should feel responsive on a typical mid-range Android phone
* **Reliability:** common flows should work fully offline for the MVP, subject to Android background and permission constraints
* **Privacy:** collect/store only what is needed
* **Usability:** simple, uncluttered screens

## 9. UX direction

* Clean, minimal interface
* Compose-first UI
* Few screens
* Focus on status, configuration, permissions/setup, and block-state feedback
* The blocking screen should be visually clear and hard to dismiss accidentally
* Low-friction primary flow
* Prefer obvious controls over clever patterns

## 10. Proposed app structure

### Recommended packages

* `ui/` – screens, composables, view models
* `domain/` – core models and business logic
* `data/` – repositories and persistence
* `blocking/` – foreground app detection, overlay orchestration, permission helpers
* `util/` – helpers, extensions, shared utilities

### Recommended layers

* **UI layer** for rendering and user interactions
* **Domain layer** for core rules and transformations
* **Data layer** for storage/network concerns

## 11. Suggested technical decisions

### UI

* Jetpack Compose
* Material 3
* Navigation Compose for status, app selection, and permissions/setup screens

### State

* ViewModel + `StateFlow`
* A small app/service state model for selected package, blocking enabled state, and permission readiness

### Persistence

* Start with the simplest option that fits:

    * DataStore for selected app and manual blocking toggle state
    * Room only if richer rule/history/audit data is clearly needed later

### Networking

* Not required for MVP

### Dependency injection

* Avoid heavy DI initially unless complexity justifies it
* Manual wiring is acceptable for MVP
* Hilt can be added later if needed

### Testing

* Unit tests for business logic and match criteria
* A few focused UI/integration tests for the primary flow
* Manual device testing for overlay behavior and foreground detection

## 12. Risks and assumptions

### Assumptions

* The first version can be built without a backend
* Local-only configuration is sufficient for MVP
* Android provides a workable combination of app/usage visibility and overlay capability for the desired behavior
* The user understands the target workflow well enough to define the MVP
* The app can be built incrementally in small slices

### Risks

* Scope creep from trying to match the paid app feature-for-feature
* Overcomplicated architecture too early
* Hidden technical complexity in foreground app detection and reliable overlay display
* OS limitations around accessibility, usage access, overlay behavior, battery/background restrictions, or OEM-specific behavior
* Some devices may treat overlays or background monitoring differently
* Unclear UX around first-run permission/setup flows

## 13. Definition of MVP done

The MVP is done when:

* The app installs and runs on Android
* One configured installed app can be blocked end-to-end
* When that app is on screen while blocking is enabled, a full-screen blocked message is shown
* The blocked screen has no bypass action
* Basic local configuration is persisted
* Main permission/setup and error cases are handled
* The project has enough structure for further iteration

## 14. Open questions

* What exact Android mechanism will be used to detect the foreground app and show the overlay?
* What permissions or special access will the app require?
* What screens are required for the first usable version?
* Should the block screen include any custom message or branding?
* How should the app behave immediately after the user leaves the blocked app?
* How resilient does the MVP need to be against users quickly switching apps or dismissing overlays?

## 15. Backlog seed

### Epic 1: Planning

* Define app concept
* Define MVP scope
* Write README/spec

### Epic 2: Foundation

* Create project scaffold
* Set up navigation/theme
* Add basic architecture

### Epic 3: Core workflow

* Implement home/status screen
* Implement blocked-app selection flow
* Implement manual block toggle
* Implement foreground detection for the selected app
* Implement overlay-based full-screen blocking screen
* Implement blocked-state feedback screen with no bypass

### Epic 4: Persistence

* Save and load essential state

### Epic 5: Quality

* Add unit tests
* Add UI polish
* Improve edge-case handling

## 16. Codex workflow notes

When generating code, prefer prompts that:

* request one small feature at a time
* specify exact files to create/change
* define acceptance criteria
* avoid broad “build the whole app” requests

Example prompt shape:

> Add a new Compose screen for X. Use a ViewModel with StateFlow. Keep business logic out of the composable. Update navigation and include a preview where practical.
