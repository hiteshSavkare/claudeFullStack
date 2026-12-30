---
paths:
  - "apps/mobile/**"
  - "src/**"
  - "app/**"
  - "mobile/**"
---

# React Native Mobile Rules

## Technology Stack

- Framework: React Native CLI with TypeScript
- Native platforms: Android and iOS
- Navigation: React Navigation
- Server state: TanStack Query
- App state: Zustand or React Context for genuinely global state
- Forms: React Hook Form plus Zod
- HTTP: Axios or a typed fetch wrapper
- Styling: centralized StyleSheet-based design system or NativeWind
- Sensitive storage: `react-native-keychain`
- Environment variables: `react-native-config` or a repository-approved equivalent
- Testing: Jest, React Native Testing Library, and Maestro or Detox for critical flows
- Bundle manager: Metro
- iOS dependencies: CocoaPods
- Android build system: Gradle

## App Structure

- Put React Navigation configuration in `src/navigation/`.
- Keep native Android projects in `android/`.
- Keep native iOS projects in `ios/`.
- Put reusable UI primitives in `src/components/ui/`.
- Put feature code in `src/features/<feature>/`.
- Keep API calls in `src/api/` or a feature's `api/` folder.
- Use providers for theme, auth, query client, and notifications.
- Put environment and platform configuration in `src/config/`.
- Keep assets in `assets/` and reference them through typed aliases.
- Do not place network state, business rules, or navigation logic inside reusable UI components.
- Keep native code changes small and document all required permissions and entitlements.

Recommended CLI project structure:

```text
apps/mobile/
├── android/
├── ios/
├── src/
│   ├── api/
│   ├── components/
│   ├── config/
│   ├── features/
│   ├── hooks/
│   ├── navigation/
│   ├── providers/
│   ├── services/
│   ├── store/
│   ├── theme/
│   └── utils/
├── assets/
├── test/
├── App.tsx
├── index.js
├── metro.config.js
├── babel.config.js
└── package.json
```

Recommended feature structure:

```text
src/features/profile/
├── api/
├── components/
├── hooks/
├── profile.schema.ts
├── profile.store.ts
├── profile.types.ts
└── profile.utils.ts
```

## State Management

- Use server state libraries for cached API data.
- Use local state for UI details owned by one screen or component.
- Use global state only for data needed across multiple screens.
- Do not duplicate server data into Zustand or Context.
- Derive values instead of maintaining redundant state.
- Persist only small, required values.
- Store authentication secrets with `react-native-keychain`.
- Do not store passwords or tokens in AsyncStorage or plain files.
- Use platform-specific Keychain/Keystore configuration and a safe device-lock policy.
- Clear sensitive state on logout.

## Navigation

- Use typed route parameters.
- Redirect unauthenticated users after auth state restoration.
- Deep-link configuration must match route structure.
- Make back navigation predictable on Android.
- Reset the navigation stack when leaving auth-only screens.
- Preserve screen state or restore scroll position where expected.
- Protect routes at both the UI and API levels.
- Configure deep links and universal/app links in Android and iOS native projects.
- Pass deep-link paths through typed React Navigation route configuration.
- Test Android intent filters and iOS associated domains or URL schemes.

## Networking

- Centralize the API client.
- Add base URL, timeout, auth, and response interceptors.
- Implement refresh-token logic once in the API layer.
- Cancel stale requests when possible.
- Normalize API errors into an app-level error type.
- Never log authorization headers or response secrets.
- Build TanStack Query keys from stable, serializable variables.
- Set cache time and stale time according to domain requirements.
- Implement optimistic updates only with rollback behavior.
- Retry only retryable requests; never retry authentication or validation failures blindly.

## Design System

- Centralize colors, spacing, typography, radii, shadows, and opacity.
- Use theme tokens instead of magic values.
- Support light and dark themes when required.
- Support dynamic text size and avoid fixed-height text containers.
- Use responsive dimensions, flexbox, and breakpoints.
- Use safe-area views, hooks, or equivalent padding.
- Respect keyboard behavior, status bars, notches, Android navigation, and iOS gestures.
- Test 320 dp width and large tablet layouts when tablets are supported.

## Styling Rules

- Use one primary styling approach across the app.
- Extract repeated styles into reusable components or theme utilities.
- Use `StyleSheet.create` or NativeWind consistently; do not mix randomly.
- Avoid inline styles except for dynamic values.
- Avoid percentage height unless layout behavior is intentional.
- Use platform-specific files or `Platform.select` for unavoidable differences.
- Do not use CSS-only packages or DOM assumptions.
- Avoid shadows on Android; use elevation only for Android.
- Respect reduced-motion and system accessibility preferences.
- Provide pressed, disabled, focus, loading, and error states.
- Use haptics sparingly and never as the sole status signal.

## Accessibility

- Add meaningful `accessibilityLabel` values.
- Use correct `accessibilityRole` values.
- Hide decorative images and icons from assistive technology.
- Preserve logical reading and focus order.
- Use `accessibilityHint` only when an action needs extra explanation.
- Announce dynamic success or error states.
- Ensure touch targets are at least 44x44 dp.
- Verify text and disabled-state contrast.
- Do not communicate errors by color alone.
- Test with VoiceOver and TalkBack.

## Components

- Use function components.
- Keep components small and feature-oriented.
- Put props in explicit interfaces or types.
- Set safe defaults for optional props.
- Memoize only with measured performance concerns.
- Use `useCallback` and `useMemo` only when referential stability is required.
- Never call hooks conditionally.
- Clean up listeners, subscriptions, animations, and timers.
- Use `FlatList` or `FlashList` for large lists.
- Give lists stable keys; avoid index keys unless data is immutable.
- Implement empty, loading, error, and offline states.
- Use `Pressable` for custom press behavior.
- Prevent duplicate submissions with pending-state guards.
- Avoid nested anonymous components inside long render loops.
- Use stable dimensions for images and icons.
- Provide image dimensions, content-fit policy, placeholders, and caching.

## Forms

- Use React Hook Form and Zod for complex forms.
- Define validation at the schema boundary.
- Validate on blur and submit unless a product requirement says otherwise.
- Preserve entered values after API errors.
- Provide field-level and form-level error summaries.
- Disable duplicate submission while mutations are pending.
- Support keyboard navigation and keyboard dismissal.
- Use correct keyboard types and `textContentType` values.
- Move focus to the first invalid field when appropriate.

## Error Handling

- Normalize transport, authentication, validation, and server errors.
- Show retry options for recoverable failures.
- Use offline-specific copy and state when connectivity is unavailable.
- Keep last-known data visible when appropriate.
- Use fatal error screens only for unrecoverable app-level failures.
- Every async action must cover loading, success, failure, cancellation, and timeout behavior.

## Security

- Treat every bundled value as public.
- Do not store secrets in app bundles.
- Configure HTTPS-only communication in production.
- Add certificate pinning only when requirements justify operational cost.
- Validate deep links and external URL inputs.
- Sanitize data shown in WebViews and disable unnecessary WebView capabilities.
- Restrict API access with authentication and authorization.
- Prevent brute-force and account enumeration through backend controls.

## Performance

- Memoize expensive list items only after profiling.
- Minimize image, font, and bundle sizes.
- Use lazy loading for secondary screens and heavy features.
- Avoid long synchronous JSON parsing on the UI thread.
- Test startup, navigation, and list scrolling on low-end devices.
- Use profiling tools to diagnose overdraw and re-renders.
- Download large assets lazily and cache deterministically.
- Avoid large objects in global state.
- Remove debug logging in release builds.

## Offline and Sync Behavior

- Define offline behavior before implementing persistence.
- Preserve critical mutations through a durable queue for required offline writes.
- Use client IDs for deduplicated writes.
- Resolve sync conflicts explicitly.
- Retry with exponential backoff and a maximum attempt count.
- Display sync status clearly.
- Never claim an offline mutation reached the server until confirmation arrives.

## Push Notifications

- Request notification permission after a clear in-app reason.
- Do not request permission on first launch without context.
- Deep-link notification actions to validated routes.
- Never include sensitive data in notification text or payloads.
- Handle foreground, background, and cold-start paths.
- Support Android notification channels and iOS notification categories.
- Configure Firebase/APNs credentials and native permissions through the build system.
- Store notification identifiers securely and revoke stale tokens.

## Internationalization

- Externalize user-visible text.
- Pass interpolation values instead of concatenating sentences.
- Support RTL layouts.
- Format currency, dates, numbers, and units by locale.
- Store locale-neutral data in UTC and base units.
- Avoid fixed text widths and hard-coded capitalized abbreviations.

## Testing

- Test utilities and pure state transformations.
- Test components with React Native Testing Library.
- Test navigation and authentication transitions.
- Test loading, success, empty, error, offline, and stale states.
- Test forms and validation.
- Test critical flows end-to-end with Maestro or Detox.
- Use real platform APIs in integration tests only when appropriate.

## Scripts

Document and expose React Native CLI commands:

```json
{
  "start": "npx react-native start",
  "android": "npx react-native run-android",
  "ios": "npx react-native run-ios",
  "pods": "cd ios && pod install",
  "android:bundle": "npx react-native build-android",
  "ios:archive": "Open ios workspace in Xcode and archive",
  "lint": "Run linters",
  "format": "Format source",
  "typecheck": "Run TypeScript checking",
  "test": "Run tests",
  "test:watch": "Run tests in watch mode"
}
```

Use the React Native CLI to run the Metro server and launch Android/iOS apps.
Do not use Expo or EAS commands unless a package is being explicitly migrated to Expo.
Run `pod install` after iOS native dependency changes.
Clean Gradle/CocoaPods caches only after confirming the root cause.

## Native Configuration

- Keep Gradle and Kotlin/Java versions aligned with the installed React Native version.
- Keep Pod and Swift/Objective-C versions aligned with the installed React Native version.
- Use Android permissions only when required and request runtime permissions at the point of use.
- Configure iOS `Info.plist` usage descriptions for camera, location, contacts, Bluetooth, and other sensitive APIs.
- Declare Android intent filters and iOS URL schemes or associated domains for deep links.
- Add native modules using autolinking or the repository's established linking process.
- Rebuild native apps after native dependencies or configuration changes.
- Version Android `versionCode` and iOS build numbers for every store build.
- Keep signing credentials outside source control.
