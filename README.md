# 3D Crossy Road Betting Game

A 3D browser-based game inspired by Crossy Road, where you bet money and your winnings multiply with each step forward. Avoid the cars or lose your bet!

## Features

- **3D Graphics**: Built with Three.js for smooth 3D rendering
- **Betting System**: Place bets and watch your multiplier grow with each step
- **Dynamic Gameplay**: Randomly spawning cars with varying speeds and colors
- **Realistic Collision Detection**: Get hit and lose your bet
- **Cash Out Anytime**: Secure your winnings before it's too late
- **Smooth Animations**: Fluid chicken movement and camera following

## How to Play

1. **Place Your Bet**: Enter your bet amount (starting balance: $1000)
2. **Click START GAME** or press Enter
3. **Move the Chicken**:
   - Use **Arrow Keys** or **WASD** to move
   - Move **Forward** (Up/W) to increase your multiplier
   - Move **Left** (A) or **Right** (D) to dodge cars
   - Move **Backward** (Down/S) if needed
4. **Avoid Cars**: Don't get hit or you'll lose your bet!
5. **Cash Out**: Press **SPACE** or click **CASH OUT** button to secure your winnings

## Game Mechanics

- **Starting Balance**: $1000
- **Multiplier**: Starts at 1.0x and increases by 0.2x per step forward
- **Collision**: If a car hits the chicken, game over and bet is lost
- **Cash Out**: Take your winnings anytime (Bet × Multiplier)
- **Cars**: Spawn randomly, move at different speeds in different directions

## Controls

- **Arrow Keys** / **WASD**: Move chicken
- **SPACE**: Cash out
- **Enter**: Start game (when on betting screen)

## Game Strategy

- Each forward step increases your multiplier by 0.2x
- Cars move at different speeds - watch for patterns
- You can move sideways or backward without increasing the multiplier
- The longer you survive, the more you can win
- Balance risk vs reward - cash out early for small wins or push forward for bigger payouts

## Technical Details

- **Framework**: Vanilla JavaScript with Three.js
- **3D Engine**: Three.js r128
- **Rendering**: WebGL with shadow mapping
- **Physics**: Custom collision detection using bounding boxes

## Installation

Simply open `index.html` in a modern web browser. No build process or dependencies required!

## Browser Support

Works in all modern browsers that support WebGL:
- Chrome
- Firefox
- Safari
- Edge

## Credits

Created as a fun betting twist on the classic Crossy Road game concept.
