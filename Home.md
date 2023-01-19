# Current high-level goal
## Rollback and Synctest
- [ ] Factor out input controllers from game instance (includes AI)
- [ ] Drive game loop tick purely on current state and input
- [x] Maintain circular buffer of serialized state frames
- [ ] Debug controls allow for stepping back, forward through circular buffer
- [ ] Synctest with frame checksum validation

# Next high-level goal
## P2P Netplay (details TBD)

# Completed high-level goals
## **Rollback-friendly game state representation and serialization**
- [x] Separate game instance from game scene
- [x] All game object data lives in linear allocator
- [x] ECS components are all POD data
- [x] All rollback state is serializable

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
