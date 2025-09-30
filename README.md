# Galaxy Defender - 2D Mobile Space Shooter

## Overview
Galaxy Defender is a 2D space shooter game for Android and iOS built with Unity and C#. Players control a spaceship to shoot enemies in waves, collect power-ups, and fight bosses across multiple levels. The game features player progression, monetization, achievements, multi-language support, and optimized performance.

## Prerequisites
- Unity 2021.3 LTS or later
- Unity IAP and Ads packages installed via Unity Package Manager
- Firebase SDK setup (optional, for analytics and leaderboards)
- Mobile build support modules (Android/iOS) installed in Unity Hub

## Installation
1. Clone or download the project repository.
2. Open the project folder in Unity Editor.
3. Allow Unity to import assets and compile scripts.
4. Configure Player Settings for your target platform (Android/iOS).
5. Open **Window > Package Manager**, ensure **Unity IAP** and **Advertisement** packages are installed.
6. Setup Unity IAP and Ads in **Window > Services** and enable them for your project.
7. Follow Firebase setup guide (https://firebase.google.com/docs/unity/setup) if you want analytics and leaderboard functionality.
8. Assign your Firebase config files to the project.

## Running the Project
- Open the scene `Assets/Scenes/MainMenu.unity` and press Play.
- Use the on-screen joystick to move the player left or right.
- The player will automatically shoot bullets at a fixed fire rate.
- Enemies spawn in waves; destroy them to gain score and XP.
- Collect power-ups to gain shield, double shot, or speed boost.
- Every 5 waves, a boss will appear with unique attack patterns.
- Use the main menu to start the tutorial or levels 1-3.
- Pause the game with pause menu and resume anytime.
- Game over screen displays your final and top scores with options to retry or quit.

## Controls
- Move horizontally using the on-screen joystick.
- Automatic shooting with fire rate control.
- Collect power-ups by moving over them.
- Navigate menus with buttons for Play, Options, Tutorial, and Quit.

## Monetization
- Unlock ships, skins, and power-ups through Unity IAP purchases.
- Watch rewarded ads to earn extra lives or coin bonuses.
- Leaderboard syncs top scores globally via Firebase.
- Analytics track sessions, average scores, and player deaths.

## Folder Structure
- **Assets/Scripts/**: Contains C# scripts organized by feature (Player, Enemies, UI, Effects, Audio, Monetization, Analytics, Achievements).
- **Assets/Prefabs/**: Prefabs for player, enemies, bosses, power-ups, and UI components.
- **Assets/Scenes/**: Contains main menu, tutorial, and gameplay levels.
- **Assets/Animations/**: UI animation clips for menus and buttons.
- **Assets/AnimatorControllers/**: Controllers for UI animations.
- **Assets/Input/**: Input actions for joystick configuration.
- **Assets/Audio/**: Audio clips for music and sound effects.

## Building for Android/iOS
- Open **File > Build Settings**.
- Select Android or iOS platform and click **Switch Platform**.
- Configure player settings such as package name, icons, resolution.
- Connect your device or emulator.
- Click **Build and Run** to test on your device.

## Testing Monetization & Analytics
- Enable test mode for Unity Ads and IAP in Services window.
- Use Unity IAP test products to simulate purchases.
- Monitor analytics events in Firebase console.
- Use debug logs for purchase and ad callbacks.

## Troubleshooting
- Ensure all required Unity packages are installed.
- Check console for compile errors or missing references.
- Verify prefab references are assigned properly in the Inspector.
- Confirm Firebase config files are correctly placed.
- Restart Unity Editor if unexpected behavior occurs.

## Contribution
- Fork the repository and create feature branches.
- Follow C# and Unity best practices for scripting.
- Include descriptive commit messages.
- Submit pull requests with clear explanations.

## License
MIT License

---

Enjoy defending the galaxy!
