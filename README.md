# SwordOrbit

SwordOrbit la prototype game survive-style cho mobile. App duoc chia lam 2 lop:
- `React Native`: shell native, lifecycle, haptics va host `WebView`.
- `Web game`: HTML5 Canvas + TypeScript chua toan bo gameplay, HUD va UI level-up.

## Dev Workflow

```sh
# Metro cho React Native
npm start

# Chay app Android va tu dong bundle web game local vao WebView
npm run android

# Mo web game doc lap trong browser de tuning nhanh
npm run webgame:dev

# Build web game va nhung HTML bundle vao app
npm run webgame:bundle
```

## Cau truc chinh

- `App.tsx`: vao app va render game host.
- `src/native/`: bridge RN <-> WebView.
- `src/game/shared/`: schema, balance, config va progression logic dung chung.
- `webgame/`: Canvas game chay doc lap bang Vite.
- `docs/sword-orbit-plan.md`: GDD tom tat, roadmap, asset checklist va bang tuning.

## Ghi chu

- Build Android prototype offline, portrait-only.
- Art/audio that se duoc thay sau; hien tai dung placeholder shape, particle va synth audio.
- `npm run android` se goi `npm run webgame:bundle` truoc de dam bao app nhan bundle moi nhat.
