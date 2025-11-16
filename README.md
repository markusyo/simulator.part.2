# Chain Reaction - Match 3 Puzzle Game

A web-based match-3 puzzle game with unique compound abilities and chain reaction mechanics.

## 🎮 Play the Game

Simply open `index.html` in any modern web browser to start playing!

## 🎯 Game Features

### Core Mechanics
- **8x8 Grid**: Match colored molecular compounds
- **Swipe to Match**: Click and drag to swap adjacent compounds
- **Chain Reactions**: Create cascading combos for bonus points
- **Progressive Difficulty**: Levels get harder with increasing score targets

### Compound Types

#### 🔴 RDX (Red/Orange)
- **Match 3**: Basic clear
- **Match 4**: Creates line clear (entire row or column)
- **Match 5**: Creates cross-pattern clear (row AND column)

#### 🔵 HMX (Blue/Cyan)
- **Match 3**: Triggers adjacent compounds
- **Match 4**: Creates expanding shockwave (2-tile radius)
- **Match 5**: Clears all HMX on the board

#### 🟢 NTO (Green/Lime)
- **Match 3**: 2x score multiplier for next match
- **Match 4**: 3x score multiplier for next 2 matches
- **Match 5**: 5x score multiplier for next 3 matches

#### 🟣 MCX (Purple/Violet)
- **Match 3**: Transforms one adjacent compound
- **Match 4**: Transforms all adjacent compounds
- **Match 5**: Transforms up to 8 surrounding compounds

### Power-Ups
- **🔨 Hammer** (3 uses): Remove a single compound
- **🔀 Shuffle** (1 use): Randomize the entire board

## 🎲 How to Play

1. **Objective**: Reach the target score before running out of moves
2. **Make Matches**: Click and drag to swap adjacent compounds
3. **Create Combos**: Match 3+ compounds of the same type
4. **Use Abilities**: Match 4 or 5 compounds for special effects
5. **Chain Reactions**: Cascading matches multiply your score!

## 🌟 Scoring System

- Base match: 100 points per compound
- Combo multiplier: Each cascade increases combo count
- Score = compounds × 100 × combo × multiplier
- NTO matches boost your multiplier!

## 🏆 Star System

- ⭐ 1 Star: Complete the objective
- ⭐⭐ 2 Stars: Exceed target by 20%
- ⭐⭐⭐ 3 Stars: Exceed target by 50%

## 🎨 Visual Features

- **Glowing Compounds**: Each type has a unique color and glow effect
- **Particle Effects**: Satisfying explosions and cascades
- **Smooth Animations**: Polished swapping and falling animations
- **Combo Text**: Visual feedback for chain reactions
- **Pulse Effects**: Compounds gently pulse with energy

## 🛠️ Technical Details

- **Technology**: Vanilla JavaScript + HTML5 Canvas
- **No Dependencies**: Self-contained single HTML file
- **Mobile Support**: Touch controls for mobile devices
- **60 FPS**: Smooth gameplay performance
- **File Size**: ~30KB (ultra-lightweight)

## 📱 Browser Compatibility

Works on all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers (iOS/Android)

## 🚀 Deployment

### Local
```bash
# Simply open the file
open index.html
# or
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Web Hosting
Upload `index.html` to any web hosting service:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting

## 🎯 Game Strategy Tips

1. **Look for Cascades**: Position matches to create chain reactions
2. **Save HMX Matches**: Use for clearing difficult sections
3. **Stack NTO Multipliers**: Combine with large matches for huge scores
4. **MCX Transformations**: Create opportunities for matches
5. **Plan Ahead**: Think 2-3 moves in advance

## 🔧 Customization

The game is highly customizable. Edit the JavaScript to:
- Add more compound types
- Adjust difficulty curves
- Create custom levels
- Modify visual effects
- Add new power-ups

## 📊 Game Balance

- **Level 1**: Score 5,000 points in 30 moves
- **Level 2**: Score 6,500 points in 30 moves
- **Level 3**: Score 8,450 points in 30 moves
- Each level increases target by 30%

## 🎵 Future Enhancements

Potential additions:
- Sound effects and background music
- More level types (clear X compounds, timed mode)
- Achievement system
- Daily challenges
- Leaderboards
- Special tiles (locked, frozen, multiplier)
- More power-ups
- World map progression

## 📝 License

This is a demonstration project. Feel free to use and modify as needed.

## 🎮 Have Fun!

Master the compounds, create massive chain reactions, and aim for 3 stars on every level!
