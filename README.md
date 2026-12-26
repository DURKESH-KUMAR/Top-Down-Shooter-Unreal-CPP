# Top-Down Shooter (Unreal C++)

> A top-down shooter in Unreal Engine 5.5 and C++, with projectile weapons and AI enemies.

The player and enemies share one base character class, so both use the same shooting and damage code.

## Features

- Top-down movement and automatic fire with a fire-rate limit
- Projectiles that apply damage on overlap
- Enemies driven by a behaviour tree that tracks the distance to the player and shoots
- Weapon base class with damage calculation
- Main menu map

## Files

- `Source/CPPTutorialBasics/Private/BaseMagicCharacter.cpp` - shared movement, shooting and damage
- `Source/CPPTutorialBasics/Private/BasePlayerCharacter.cpp`, `Source/CPPTutorialBasics/Private/BaseEnemyCharacter.cpp` - player and enemy
- `Source/CPPTutorialBasics/Private/BaseBullet.cpp`, `Source/CPPTutorialBasics/Private/BaseWeapon.cpp` - projectile and weapon
- `Source/CPPTutorialBasics/Private/BaseEnemyController.cpp` - enemy AI controller
- `Source/CPPTutorialBasics/Private/BTS_UpdateDistanceToPlayer.cpp`, `Source/CPPTutorialBasics/Private/BTT_EnemyBasicShoot.cpp` - behaviour-tree nodes
- `Source/CPPTutorialBasics/CPPTutorialBasicsPlayerController.cpp` - player input
- `Content/TopDown/Maps/TopDownMap.umap` - game level
- `Content/MyContent/Maps/main_menu.umap` - main menu
- `Plugins/` - Advanced Sessions plugins for Steam multiplayer

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/Top-Down-Shooter-Unreal-CPP.git
cd Top-Down-Shooter-Unreal-CPP
```

The repository is large (about 1.0 GB), so `--depth 1` skips the older history.

1. Install Unreal Engine **5.5** and Visual Studio 2022 with the **Game development with C++** workload.
2. Right-click `CPPTutorialBasics.uproject` and choose **Generate Visual Studio project files**.
3. Open `CPPTutorialBasics.uproject`, let Unreal build the `CPPTutorialBasics` module when asked, then press **Play**.

## License

Shared for learning and demonstration purposes.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
