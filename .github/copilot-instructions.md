# AI Copilot Instructions for versel-ai-sdk

This is an **Expo/React Native universal app** (iOS, Android, Web) with file-based routing. Below is essential context for AI agents.

## Architecture

### Tech Stack

- **Framework**: Expo ~54.0 with React Native 0.81 + React 19
- **Routing**: Expo Router (file-based, like Next.js) with typed routes enabled
- **UI**: React Navigation (bottom tabs + native stack)
- **Styling**: Manual theming (no Tailwind/NativeWind yet)
- **Platform Support**: iOS, Android, Web (static output)

### Project Structure

```
app/               # File-based routes (Expo Router)
  _layout.tsx      # Root layout with ThemeProvider
  (tabs)/          # Tab group - renders 2 tabs (home, explore)
    index.tsx      # Home tab
    explore.tsx    # Explore tab
  modal.tsx        # Modal route (modal presentation)

components/        # Reusable UI components
  themed-*.tsx     # Text/View with theming support
  haptic-tab.tsx   # Tab wrapper for haptic feedback
  ui/              # Lower-level UI primitives (IconSymbol, Collapsible)

constants/
  theme.ts         # Colors, fonts (light/dark modes)

hooks/
  use-color-scheme.ts    # Re-export from react-native
  use-theme-color.ts     # Selects color from theme based on mode
  use-theme-color.web.ts # Web-specific override (if needed)
```

## Critical Patterns

### 1. Theming & Color Management

- **Single source**: All colors in `constants/theme.ts` with `light`/`dark` variants
- **Usage**: Pass `lightColor` and `darkColor` props to `ThemedText`/`ThemedView`, or use `useThemeColor()` hook
- **Example**: `<ThemedText lightColor="#11181C" darkColor="#ECEDEE">Content</ThemedText>`
- **Color scheme detection**: `useColorScheme()` from React Native (returns 'light' | 'dark' | null)
- **Important**: Never hardcode colors—always reference `Colors` from theme.ts

### 2. Cross-Platform Behavior

- **Platform-specific imports**: Files like `use-color-scheme.web.ts` override behavior for web
- **Pattern**: `file.web.ts`, `file.ios.ts`, `file.android.ts` (Expo/React Native auto-selects)
- **External links**: `ExternalLink` component opens in-app browser on native, default browser on web
- **Assets**: Icons use `expo-symbols` (SF Symbols on iOS, Material on Android)

### 3. Navigation & Routing

- **Root layout** (`app/_layout.tsx`): Wraps app in `ThemeProvider` and `Stack` (root navigator)
- **Typed routes**: TypeScript paths alias `@/*` points to workspace root
- **Tab navigation**: `(tabs)` group uses `Tabs` from Expo Router with `HapticTab` wrapper
- **Modal route**: Accessed via `router.push('/modal')` or Link href, uses `presentation: 'modal'`

### 4. Component Composition

- **Themed wrappers**: `ThemedText` and `ThemedView` are the base for styled content
- **Utility components**: `ParallaxScrollView`, `Collapsible`, `HapticTab` abstract common patterns
- **No inline styles encouraged**: Use `StyleSheet` and theme constants

## Development Workflow

### Local Development

```bash
npm install              # Install dependencies
npm start                # Start development server (watch mode)
npm run ios              # Open iOS simulator
npm run android          # Start Android emulator
npm run web              # Open web browser
npm run lint             # Run ESLint (config: eslint-config-expo)
```

### Building for Production

- Expo handles native builds via EAS (Expo Application Services)
- Project ID in `app.json`: `65277663-f257-4c6c-82ed-2ce310a8b23b`
- New Architecture enabled (`newArchEnabled: true`) for Bridgeless React Native

### Reset Project (Blank Slate)

```bash
npm run reset-project    # Moves starter code → app-example/, creates blank app/
```

## Key Conventions

1. **TypeScript strict mode**: `"strict": true` in tsconfig.json
2. **Expo experiments enabled**: React Compiler + typed routes (see `app.json`)
3. **Mobile-first design**: Built for iOS/Android primary; web is secondary
4. **Path alias**: Use `@/` for imports from workspace root (e.g., `@/components/themed-text`)
5. **Dark mode**: Must handle both light/dark in any new themed component

## Common Tasks

### Adding a New Screen/Route

1. Create file in `app/` directory (e.g., `app/settings.tsx`)
2. Use `Stack.Screen` or `Tabs.Screen` in appropriate layout
3. Import and use `ThemedText`/`ThemedView` for consistent theming

### Creating a Reusable Component

1. Place in `components/` with TypeScript props interface
2. If it has theme-aware colors, use `useThemeColor()` hook
3. Export as named export, import with `@/components/...`

### Adding External Dependencies

- Use `expo install <package>` to auto-add compatible versions
- Check Expo SDK support (currently SDK 54)

## Integration Points & External Services

- **Expo Router**: File-based routing; typed routes feature enabled
- **React Navigation**: Manages native navigation (bottom tabs, stack)
- **Haptic Feedback**: `expo-haptics` in `HapticTab` for tactile feedback
- **Web Browser**: `expo-web-browser` for opening external links in-app (native only)
- **Status Bar**: Auto-styled via `expo-status-bar`
- **Icons**: Mix of `expo-symbols` (SF Symbols) and vector icons library

## Testing & Debugging

- No test framework configured yet (common in Expo starter projects)
- Use `expo lint` to catch code issues
- Debugging: React DevTools available via `expo start` menu (shake device or press `Ctrl+M`/`Cmd+D`)
