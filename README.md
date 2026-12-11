# Event gate check in React Native

Matches ticket holders to their photo at the entrance. I put this together in TypeScript for React Native.

Fast capture at the gate. Staff get a manual fallback when the match fails.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Things to know

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

I tested this on a couple of devices only. Your results may differ.
