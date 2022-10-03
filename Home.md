# Current high-level goal
## **Refine game feel, mechanics, glaring bugs**
- [x] Proper serve mechanic
- [ ] A reasonable AI implementation
- [ ] More control over ball trajectory
- [x] Support for dash
- [ ] Dash tuning
- [x] Tuning for difficulty and precision (paddle size, ball speed)
- [ ] Fix font rendering bugs (' ' -> '!', 'D' contours)

# Next high-level goal
## **Contiguous, fixed-memory game state**
- [ ] Separate game instance from game scene
- [ ] Define generic allocator interface
- [ ] Implement fixed-memory allocators for *all* game instance objects
- [ ] ECS components are all POD data
- [ ] All game instance memory lives in GameState + ECS components

# Completed high-level goals

## **Proper end-to-end game loop flow**
- [x] Render centered text in buttons using `VolumetricTextRenderer`
- [x] Support for button press, button release
- [x] Support for disabling buttons
- [x] Button release drives transition from `MainMenuScene` to `GameScene`
- [x] Game completion transitions back to `MainMenuScene`
- [x] Game can pause
