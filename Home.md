# Current high-level goal
## **Contiguous, fixed-memory game state**
- [ ] Separate game instance from game scene
- [ ] Define generic allocator interface
- [ ] Implement fixed-memory allocators for *all* game instance objects
- [ ] ECS components are all POD data
- [ ] All game instance memory lives in GameState + ECS components

# Next high-level goal
## Reliable UDP implementation
- [ ] Socket abstraction
- [ ] Come up with a plan based on [these posts](https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/)

# Completed high-level goals
## **Refine game feel, mechanics, glaring bugs**
- [x] Proper serve mechanic
- [x] A reasonable AI implementation
- [x] More control over ball trajectory
- [x] Support for dash
- [x] Tuning for difficulty and precision (paddle size, ball speed)
- [x] BUG: Spaces render as exclamation points in font rasterizer

## **Proper end-to-end game loop flow**
- [x] Render centered text in buttons using `VolumetricTextRenderer`
- [x] Support for button press, button release
- [x] Support for disabling buttons
- [x] Button release drives transition from `MainMenuScene` to `GameScene`
- [x] Game completion transitions back to `MainMenuScene`
- [x] Game can pause
