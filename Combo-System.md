# Combo System / 连击系统

## How It Works

Rapidly click the lobster to trigger combo effects. Each threshold triggers once per combo chain.

| Combo | Effect | Duration |
|-------|--------|----------|
| ×3 | 🌀 360° spin | 0.7s |
| ×5 | ⭐ Bounce + star burst (10 stars) | 0.85s |
| ×7 | 🌈 Rainbow hue-rotate + screen flash | 1.2s |
| ×10 | 💃 Dance animation | 3s |

- **Reset window**: 1 second of no clicks resets the counter
- **Loop**: At ×20, counter resets and you can trigger all effects again
- **Stackable**: Animations can play simultaneously thanks to nested shell architecture

## Architecture

The combo system uses a `useReducer` for clean state management and a 4-layer nested shell structure:

```
dance-shell > rainbow-shell > spin-shell > bounce-shell > lobster-img
```

Each shell controls one animation independently, so they can stack without interfering. This is more robust than toggling CSS classes on a single element.

## CSS Animations

All animations use GPU-accelerated properties (`transform`, `filter`) with `will-change` hints for smooth 60fps performance.
