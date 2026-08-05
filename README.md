# Lia — animated character assets

Animation assets for **Lia**, the ghost mascot on the Talk Screen. Six motion states,
plus the still artwork they were built from.

Everything here was produced with the Magnific MCP: the character art with Nano Banana Pro,
the motion with Seedance 2.0 Pro (image-to-video, static camera).

## What's in here

```
assets/lia/
├── lia-master.png            1:1 hero artwork (opaque)
├── lia-sprite.png            transparent PNG cutout — for static UI, avatars, tiles
├── lia-scene-portrait.png    9:16 scene plate — the locked start keyframe / video poster
└── animations/
    ├── lia-idle.mp4
    ├── lia-greeting.mp4
    ├── lia-talking.mp4
    ├── lia-listening.mp4
    ├── lia-happy.mp4
    ├── lia-thinking.mp4
    └── manifest.json         state metadata: loop flags, when to play, motion notes
preview/index.html            phone-frame preview with a state switcher
```

## States

| State | Loop | When to play | Motion |
|---|---|---|---|
| `idle` | yes | default resting state | slow float, squash & stretch, arm sway, flame flicker, blinks |
| `greeting` | no → `idle` | screen entry, pairs with the "Hey! I'm Lia!" bubble | hop, waves, open smile |
| `talking` | yes | assistant is speaking / streaming | mouth in speech rhythm, body bob, head tilt |
| `listening` | yes | mic open, user speaking | leans in, head tilt, slow nods |
| `happy` | no → `idle` | success, streak, goal hit | double bounce, arms up, sparkles, flame flare |
| `thinking` | yes | waiting on a response | head tilts, eyes drift up, pondering gesture |

All clips are 5s, 1080×1920, and share one start frame — sky, hill, shadow and character
position are pixel-identical across states, so crossfading between them reads as one
continuous character rather than a cut.

## Preview

```bash
python3 -m http.server 8080
# open http://localhost:8080/preview/
```

## Integration

The clips are **full-bleed 9:16 plates** — the lavender sky and white hill are baked in.
Play one behind the Talk Screen and overlay the app chrome (back button, speech bubble,
CTA) on top. No separate background layer needed.

### React Native

```jsx
import { useEffect, useState } from 'react';
import { StyleSheet, View } from 'react-native';
import { useVideoPlayer, VideoView } from 'expo-video';

const CLIPS = {
  idle:      require('./assets/lia/animations/lia-idle.mp4'),
  greeting:  require('./assets/lia/animations/lia-greeting.mp4'),
  talking:   require('./assets/lia/animations/lia-talking.mp4'),
  listening: require('./assets/lia/animations/lia-listening.mp4'),
  happy:     require('./assets/lia/animations/lia-happy.mp4'),
  thinking:  require('./assets/lia/animations/lia-thinking.mp4'),
};

// states that play once, then hand back to idle
const ONE_SHOT = { greeting: 'idle', happy: 'idle' };

export function Lia({ state = 'idle', onSettle }) {
  const player = useVideoPlayer(CLIPS[state], (p) => {
    p.loop = !ONE_SHOT[state];
    p.muted = true;
    p.play();
  });

  useEffect(() => {
    const next = ONE_SHOT[state];
    if (!next) return;
    const sub = player.addListener('playToEnd', () => onSettle?.(next));
    return () => sub.remove();
  }, [state, player, onSettle]);

  return (
    <View style={StyleSheet.absoluteFill}>
      <VideoView
        style={StyleSheet.absoluteFill}
        player={player}
        contentFit="cover"
        nativeControls={false}
      />
    </View>
  );
}
```

Drive it from your conversation state:

```jsx
const [liaState, setLiaState] = useState('greeting');

// mic opens        -> setLiaState('listening')
// request in fligh -> setLiaState('thinking')
// response playing -> setLiaState('talking')
// goal completed   -> setLiaState('happy')

<Lia state={liaState} onSettle={setLiaState} />
```

To avoid a visible cut when switching, mount two `VideoView`s and crossfade opacity over
~450ms — `preview/index.html` does exactly this and is the reference implementation.

### Web

```html
<video src="assets/lia/animations/lia-idle.mp4"
       poster="assets/lia/lia-scene-portrait.png"
       autoplay loop muted playsinline></video>
```

`muted` and `playsinline` are both required for iOS Safari to autoplay.

## Notes

- The character was rebuilt from the Talk Screen mockup rather than from a source file.
  If you have the original vector, drop it in and the same six prompts will re-render
  against it — the motion direction is independent of the artwork.
- MP4 has no alpha channel. `lia-sprite.png` is the transparent asset for static use;
  if you need a transparent *animated* Lia over arbitrary backgrounds, that wants a Lottie
  or Rive rig rather than video.
