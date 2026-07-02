Installation steps:

`npm create @iwsdk@latest`
`npm run dev`
`npx  iwsdk adapter sync`

https://iwsdk.dev/guides/01-project-setup.html

https://iwsdk.dev/ai/modes.html

https://iwsdkadventures.dev/

```javascript
      ai: { mode: "oversight" },
```

Update the existing IWSDK / Immersive Web app sphere demo.

Requirements:

- Generate 24 colorful floating spheres in front of the user.
- The spheres must not overlap or intersect the panel visually or spatially.
- Place the sphere cluster clearly above and/or to the sides of the panel, with enough margin for sphere radius and animation.
- Each sphere should:
  - Have a random x/y/z position within a visible cluster.
  - Stay in place positionally. Do not bob or move up/down.
  - Animate in place by smoothly scaling slightly in and out using a sine wave.
  - Be ray-interactable with XR controllers using `RayInteractable`.
  - On trigger/select, pulse briefly, shrink/vanish, then dispose itself.

Implementation:

- Use ECS components and systems.
- Add or update a `FloatingSphere` component with:
  - `baseScale`
  - `scalePhase`
  - `state`
  - `animTime`
  - `pulseStartScale`

- Remove bobbing fields/logic such as:
  - `baseY`
  - vertical sine-wave position animation

- Add or update `SphereSystem` so that:
  - It queries `[FloatingSphere, Transform]`.
  - In the normal `bobbing` or idle state, it keeps position fixed and only changes scale:
    - `scale = baseScale * (1 + sin(time * speed + scalePhase) * 0.08)`
  - It watches `[FloatingSphere, Pressed]` and transitions:
    - `idle -> pulse -> vanish -> dispose`
  - During `pulse`, scale up briefly.
  - During `vanish`, scale down to zero.
  - Use `entity.dispose()` when the vanish finishes.

Layout constraints:

- Keep the panel unobstructed.
- Spawn sphere centers high enough and/or wide enough that:
  - the sphere radius
  - the idle scale animation
  - the pulse animation
    do not overlap the panel.
- Prefer a cluster above the panel, for example centered around `y >= 2.1`, with smaller sphere radii, and avoid placing spheres in front of the panel body.

Testing:

1. Run `npx tsc --noEmit` first and fix all type errors.
2. Check IWSDK runtime status before starting a dev server.
3. Start or reuse the dev server.
4. Enter XR.
5. Query one sphere and confirm it has:
   - `Transform`
   - `RayInteractable`
   - `FloatingSphere`
6. Use a browser screenshot to confirm the sphere cluster does not overlap the panel.
7. Aim `controller-right` at an exposed sphere with `xr_look_at`.
8. Confirm the target sphere gains `Hovered`.
9. Use `xr_select` on `controller-right`.
10. Confirm the sphere count decreases by 1 after the pulse/vanish animation.
11. Repeat controller interactions 3 times more
12. Report final before/after counts.
