# 📺 Android TV & D-Pad Navigation Guide

Exalere is designed for a first-class **10-foot television experience** (Android TV, Google TV, Amazon Fire TV). Interacting with the app on a TV relies exclusively on directional remote controls (D-Pad Up, Down, Left, Right, Select/Enter, Back).

---

## 🚨 Cardinal Rule: Never Break TV Navigation

Every clickable, selectable, or interactive widget on TV-supported screens **MUST** support directional D-Pad focus traversal.

### Using `TvFocusable`
Instead of standard `InkWell` or `GestureDetector`, wrap interactive widgets in `TvFocusable` (`lib/ui/widgets/tv_focusable.dart`):

```dart
TvFocusable(
  onTap: () => _handleAction(),
  builder: (context, isFocused) {
    return AnimatedContainer(
      duration: const Duration(milliseconds: 200),
      decoration: BoxDecoration(
        borderRadius: BorderRadius.circular(12),
        border: Border.all(
          color: isFocused ? Colors.amber : Colors.transparent,
          width: 2.5,
        ),
        boxShadow: isFocused ? [
          BoxShadow(
            color: Colors.amber.withOpacity(0.4),
            blurRadius: 16,
            spreadRadius: 2,
          ),
        ] : [],
      ),
      child: MyWidgetContent(),
    );
  },
)
```

---

## 🎯 TV Focus Principles

1. **High-Contrast Focus Indicators:** Focus borders must be prominent (accent color like Amber/Teal with a subtle bloom shadow) so users immediately know their cursor position from 10 feet away.
2. **Prevent Text Selection:** TV screens must not wrap content in `SelectionArea`, which can interfere with remote control navigation.
3. **Carousel Stability:** Featured banner carousels in TV mode keep action buttons stationary while navigating, preventing the remote cursor from getting desynced during auto-scroll animations.
4. **Dialog Traversal:** Modal dialogs (such as external player selectors or subtitle pickers) must autofocus the first item on open and trap focus within the dialog until dismissed.
