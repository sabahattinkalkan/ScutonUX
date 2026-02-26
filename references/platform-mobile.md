# Mobile Platform Patterns

## Table of Contents
- [Framework Comparison](#framework-comparison)
- [React Native / Expo](#react-native--expo)
- [Flutter](#flutter)
- [SwiftUI (iOS)](#swiftui-ios)
- [Jetpack Compose (Android)](#jetpack-compose-android)
- [Navigation Patterns](#navigation-patterns)
- [Touch and Gestures](#touch-and-gestures)
- [Platform Guidelines](#platform-guidelines)
- [Performance](#performance)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Framework Comparison

| Feature | React Native/Expo | Flutter | SwiftUI | Jetpack Compose |
|---------|------------------|---------|---------|-----------------|
| Platforms | iOS + Android + Web | iOS + Android + Web + Desktop | iOS + macOS + watchOS + visionOS | Android + (Desktop preview) |
| Language | TypeScript | Dart | Swift | Kotlin |
| Rendering | Native views | Custom engine (Skia/Impeller) | Native UIKit | Native Android Views |
| Hot reload | Yes (Fast Refresh) | Yes (Hot Reload) | Yes (Previews) | Yes (Live Edit) |
| Best for | JS/TS teams, web devs going mobile | Custom UI, pixel-perfect, cross-platform | Apple ecosystem only | Android-first teams |
| Ecosystem | npm (largest) | pub.dev (growing) | Apple frameworks | Android libraries |

### When to Choose
- **React Native/Expo**: Team knows JS/TS, web + mobile from same codebase, largest ecosystem
- **Flutter**: Custom branded UI across platforms, consistent pixel-perfect rendering
- **SwiftUI**: Apple-only product, deep OS integration, small focused iOS app
- **Jetpack Compose**: Android-only or Android-first, modern Android development

## React Native / Expo

### Project Structure (Expo Router)
```
app/
├── _layout.tsx          # Root layout (Stack/Tab navigation)
├── index.tsx            # Home screen
├── (tabs)/
│   ├── _layout.tsx      # Tab navigator
│   ├── home.tsx
│   ├── search.tsx
│   └── profile.tsx
├── (auth)/
│   ├── login.tsx
│   └── register.tsx
└── [id].tsx             # Dynamic route
components/
├── ui/                  # Shared UI components
├── layout/              # Screen layouts
└── features/            # Domain components
lib/
├── tokens.ts            # Design tokens
├── hooks/               # Custom hooks
└── api/                 # API client
```

### Design Token Integration
```typescript
export const tokens = {
  color: {
    primary: { default: '#2563eb', hover: '#1d4ed8' },
    background: { default: '#ffffff', subtle: '#f8fafc' },
    text: { default: '#0f172a', muted: '#64748b' },
  },
  spacing: { xs: 4, sm: 8, md: 16, lg: 24, xl: 32, xxl: 48 },
  radius: { sm: 4, md: 8, lg: 12, xl: 16, full: 9999 },
  fontSize: { xs: 12, sm: 14, md: 16, lg: 18, xl: 20, xxl: 24 },
} as const;
```

### Styling Approaches
```typescript
// 1. StyleSheet (default, fast)
const styles = StyleSheet.create({
  container: { padding: tokens.spacing.md, backgroundColor: tokens.color.background.default },
});

// 2. NativeWind (Tailwind for RN)
<View className="p-4 bg-white rounded-lg shadow-sm">

// 3. Tamagui (design system framework)
<YStack padding="$md" backgroundColor="$background">
```

## Flutter

### Widget Architecture
```dart
// Stateless for pure UI
class AppButton extends StatelessWidget {
  final String label;
  final VoidCallback onPressed;
  final ButtonVariant variant;

  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    return ElevatedButton(
      style: _getStyle(theme, variant),
      onPressed: onPressed,
      child: Text(label),
    );
  }
}
```

### Theme System
```dart
ThemeData(
  colorScheme: ColorScheme.fromSeed(
    seedColor: const Color(0xFF2563EB),
    brightness: Brightness.light,
  ),
  textTheme: const TextTheme(
    displayLarge: TextStyle(fontSize: 57, fontWeight: FontWeight.w400),
    headlineMedium: TextStyle(fontSize: 28, fontWeight: FontWeight.w400),
    bodyLarge: TextStyle(fontSize: 16, fontWeight: FontWeight.w400, height: 1.5),
  ),
  elevatedButtonTheme: ElevatedButtonThemeData(
    style: ElevatedButton.styleFrom(
      padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 12),
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(8)),
    ),
  ),
);
```

## SwiftUI (iOS)

### Design System Setup
```swift
// Tokens
enum AppColor {
    static let primary = Color("Primary")
    static let background = Color("Background")
    static let textPrimary = Color("TextPrimary")
}

enum AppSpacing {
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
}

// Component
struct AppButton: View {
    let title: String
    let variant: ButtonVariant
    let action: () -> Void

    var body: some View {
        Button(action: action) {
            Text(title)
                .font(.headline)
                .padding(.horizontal, AppSpacing.lg)
                .padding(.vertical, AppSpacing.sm)
        }
        .buttonStyle(variant.style)
    }
}
```

## Jetpack Compose (Android)

### Material 3 Theme
```kotlin
@Composable
fun AppTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colorScheme = if (darkTheme) darkColorScheme(
        primary = Color(0xFF93C5FD),
        surface = Color(0xFF0F172A),
    ) else lightColorScheme(
        primary = Color(0xFF2563EB),
        surface = Color(0xFFFFFFFF),
    )
    MaterialTheme(colorScheme = colorScheme, typography = AppTypography, content = content)
}
```

## Navigation Patterns

### Standard Mobile Navigation
| Pattern | Use Case |
|---------|----------|
| **Tab Bar** (bottom) | 3-5 primary destinations, always visible |
| **Stack Navigation** | Linear flow, detail screens, forms |
| **Drawer** (hamburger) | Many destinations, settings, secondary nav |
| **Bottom Sheet** | Contextual actions, filters, quick input |
| **Modal** | Interrupting flow, confirmations, focused tasks |

### Tab Bar Rules
- 3-5 tabs maximum
- Icons + labels (icon-only is less accessible)
- Active tab: filled icon + primary color
- Inactive: outline icon + muted color
- Each tab maintains its own stack

### iOS vs Android Navigation
| Aspect | iOS (HIG) | Android (Material) |
|--------|-----------|-------------------|
| Back | Swipe from left edge / back button in nav bar | System back button / gesture |
| Tab bar | Bottom, always visible | Bottom (Material 3) |
| Title | Large title (collapses on scroll) | Top app bar (centered or left) |
| Actions | Right side of nav bar | Top app bar actions or FAB |

## Touch and Gestures

### Touch Targets
- **iOS**: 44pt minimum (44×44 points)
- **Android**: 48dp minimum (48×48 density-independent pixels)
- **Spacing between targets**: 8dp minimum

### Common Gestures
| Gesture | Action |
|---------|--------|
| Tap | Primary action |
| Long press | Context menu, selection mode |
| Swipe horizontal | Delete (left), archive (right), navigate back |
| Swipe vertical | Pull-to-refresh (down), dismiss (down on modal) |
| Pinch | Zoom in/out |
| Double tap | Zoom, like/favorite |

### Haptic Feedback
- **Light**: UI selections (toggle, picker)
- **Medium**: Action completion (send, save)
- **Heavy**: Destructive actions (delete confirmation)
- **Error**: Invalid input, failed action

## Platform Guidelines

### iOS Human Interface Guidelines (Key Points)
- **Safe areas**: Respect notch, home indicator, status bar
- **SF Symbols**: Use system icons when possible
- **Dynamic Type**: Support system font size preferences
- **Dark Mode**: Automatic with semantic colors
- **Translucency**: Blur effects for overlays (UIBlurEffect)

### Material Design 3 (Key Points)
- **Dynamic Color**: Generate theme from wallpaper (Android 12+)
- **Shapes**: Token-based corner radius system
- **Elevation**: Tonal elevation (surface color shift, not shadow)
- **Navigation**: Bottom nav, nav rail, nav drawer (responsive)
- **Motion**: Shared axis, fade through, container transform

## Performance

### Rendering
- **Avoid unnecessary re-renders**: `React.memo`, `useMemo`, `useCallback` (RN), `const` widgets (Flutter)
- **FlatList over ScrollView**: Virtualized lists for 50+ items
- **Image optimization**: Resize server-side, cache locally, use progressive loading

### Startup Time
- Minimize splash → first frame time
- Lazy load non-critical screens
- Prefetch critical data during splash

### Memory
- Dispose listeners and subscriptions
- Paginate large datasets
- Compress cached images

## Anti-Patterns

- **Web patterns on mobile**: Hover states, tiny text links, infinite nested scrolling
- **Ignoring platform conventions**: iOS users expect swipe-back, Android users expect system back
- **Fixed keyboard handling**: Content must scroll/resize when keyboard appears
- **No loading states**: Always show skeleton/spinner during data fetch
- **Hardcoded dimensions**: Use flex/percentage for varying screen sizes
- **Ignoring safe areas**: Content behind notch/home indicator

## Checklist

- [ ] Framework selected with platform justification
- [ ] Design tokens defined for mobile (spacing, colors, typography)
- [ ] Navigation pattern chosen (tabs, stack, drawer)
- [ ] Touch targets verified (44pt iOS / 48dp Android)
- [ ] Safe areas handled on all screens
- [ ] Gesture interactions defined
- [ ] Platform-specific guidelines followed (HIG / Material)
- [ ] Dark mode supported with theme switching
- [ ] Performance: virtualized lists, image caching, lazy loading
- [ ] Accessibility: Dynamic Type (iOS), font scaling (Android), screen reader support
