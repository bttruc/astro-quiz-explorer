# Astro Quiz Explorer - Game Design Document (GDD)

**Version:** 1.0  
**Target Platform:** Google Chrome (Desktop & Mobile Web)  
**Target Audience:** Children aged 7-13  

---

## 1. PROJECT OVERVIEW

### 1.1 Game Concept
"Astro Quiz Explorer" is an educational space-themed quiz game where players pilot a spaceship through the galaxy, answering astronomy questions to fuel their journey. The game combines learning with engaging gamification across 100 progressively challenging levels.

### 1.2 Core Experience Pillars
- **Educational:** Teach astronomy concepts appropriate for ages 7-13
- **Engaging:** Constant progression, rewards, and visual stimulation
- **Accessible:** Intuitive controls suitable for young children
- **Rewarding:** Clear feedback, badges, and celebration moments

---

## 2. VISUAL DESIGN SYSTEM

### 2.1 Color Palette

| Color Name | Hex Code | Usage |
|------------|----------|-------|
| Deep Space Black | #0A0E27 | Primary background |
| Cosmic Blue | #1E3A5F | Secondary backgrounds, panels |
| Nebula Purple | #6B4E9E | Accent elements, highlights |
| Star Gold | #FFD700 | Points, rewards, stars |
| Alien Green | #00E676 | Correct answers, positive feedback |
| Asteroid Red | #FF5252 | Wrong answers, warnings |
| Moonlight White | #F0F4FF | Text, UI elements |
| Rocket Orange | #FF6B35 | Buttons, interactive elements |

### 2.2 Typography

| Element | Font | Size | Weight |
|---------|------|------|--------|
| Title/Logo | 'Orbitron', sans-serif | 48-72px | Bold |
| Level Headers | 'Orbitron', sans-serif | 32px | Bold |
| Question Text | 'Nunito', sans-serif | 24px | SemiBold |
| Body Text | 'Nunito', sans-serif | 18-20px | Regular |
| Button Text | 'Nunito', sans-serif | 20px | Bold |
| Small Labels | 'Nunito', sans-serif | 14-16px | Regular |

### 2.3 Visual Style
- **Aesthetic:** Sci-fi cartoon with soft edges and vibrant colors
- **Space Backgrounds:** Parallax star fields with animated planets
- **UI Elements:** Rounded corners (16-24px radius), subtle glow effects
- **Animations:** Bouncy, playful transitions (300-500ms)

---

## 3. UI COMPONENT SPECIFICATIONS

## 3.1 MAIN MENU SCREEN

### Layout Structure
```
┌─────────────────────────────────────────────┐
│  [Animated Starfield Background]            │
│                                             │
│         ╔═══════════════════════╗           │
│         ║   🪐 ASTRO QUIZ       ║           │
│         ║   EXPLORER            ║           │
│         ╚═══════════════════════╝           │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │     [Player Avatar Display]         │    │
│  │     "Cosmic Explorer"               │    │
│  │     ★ Level 15 | 🔥 Streak: 8      │    │
│  │     💎 2,450 Points                │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  ▶ PLAY  │  │  🏆      │  │  ⚙️      │   │
│  │          │  │  BADGES  │  │ SETTINGS │   │
│  └──────────┘  └──────────┘  └──────────┘   │
│                                             │
│        [Sound Toggle]  [Help Button]        │
└─────────────────────────────────────────────┘
```

### Main Menu UI Elements

| Element ID | Component | Description | States |
|------------|-----------|-------------|--------|
| MENU_001 | Game Logo | Animated title with floating planets | Default, Hover (glow pulse) |
| MENU_002 | Player Card | Displays avatar, name, level, stats | Default |
| MENU_003 | Play Button | Large CTA to start game | Default, Hover (scale 1.1), Active (scale 0.95) |
| MENU_004 | Badges Button | Opens badge collection screen | Default, Hover |
| MENU_005 | Settings Button | Opens settings modal | Default, Hover |
| MENU_006 | Sound Toggle | Mute/unmute all audio | On, Off |
| MENU_007 | Help Button | Opens tutorial overlay | Default, Hover |

### Main Menu Interactions
- **Play Button Click:** Navigate to Level Selection Map
- **Starfield Background:** Subtle parallax on mouse move
- **Floating Elements:** Gentle hover animations on decorative items

---

## 3.2 LEVEL SELECTION MAP SCREEN

### Layout Structure
```
┌─────────────────────────────────────────────┐
│  [Top Bar]                                  │
│  ← Back    Level Map    🔊  💎1,250        │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │    🚀 SPACESHIP SELECTION           │    │
│  │    [Ship 1] [Ship 2] [Ship 3]       │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ═══════ STAGE MAP ═══════════════════════  │
│                                             │
│  [🌍Earth]───[🌙Moon]───[🚀Mars]───[...    │
│      1-20     21-40    41-60       61-100   │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  📍 Current Region: Earth's Orbit   │    │
│  │  Progress: ████████░░ 80% (16/20)   │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  [Zoom Controls: +/-]  [Region Filter]      │
└─────────────────────────────────────────────┘
```

### Level Selection UI Elements

| Element ID | Component | Description | States |
|------------|-----------|-------------|--------|
| MAP_001 | Top Navigation Bar | Back button, title, points display | Default |
| MAP_002 | Ship Selector | Choose spaceship for this level | Default, Selected, Locked |
| MAP_003 | Region Navigator | Visual tabs for 4 regions | Default, Active |
| MAP_004 | Level Node | Individual level circle (1-100) | Locked, Available, Completed (3 stars), Current |
| MAP_005 | Path Connector | Lines connecting level nodes | Default, Highlighted |
| MAP_006 | Region Lock | Unlocks when previous region complete | Locked, Unlocked |
| MAP_007 | Progress Bar | Shows region completion percentage | 0-100% filled |
| MAP_008 | Zoom Controls | Zoom in/out on map | Default, Hover |
| MAP_009 | Mini Map | Overview of all 100 levels | Default |

### Level Node States
- **Locked:** Grayed out, padlock icon, non-interactive
- **Available:** Glowing outline, pulsing animation
- **In Progress:** Highlighted border, progress indicator
- **Completed (1 Star):** Bronze star, basic completion
- **Completed (2 Stars):** Silver stars, good performance
- **Completed (3 Stars):** Gold stars, perfect score

### Map Regions

| Region | Levels | Theme | Mechanics | Visual |
|--------|--------|-------|-----------|--------|
| Earth's Orbit | 1-20 | Low Earth orbit, ISS view | Basic multiple choice | Blue-green Earth backdrop |
| Lunar Base | 21-40 | Moon surface, colonies | True/False + Timer | Gray lunar landscape |
| Mars Mission | 41-60 | Mars surface, rovers | Image questions + MC | Red/orange Mars terrain |
| Deep Space | 61-100 | Asteroids, nebulae, galaxies | Timed + Dodge mechanic | Dark purple cosmic |

---

## 3.3 GAMEPLAY SCREEN

### Layout Structure (Standard Quiz)
```
┌─────────────────────────────────────────────┐
│  [Top HUD Bar]                              │
│  ❤❤❤    Level 15    ⏱️ 0:45    💎+100    │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  Question 8 of 20                   │    │
│  │  ════════════════════════════════   │    │
│  │                                     │    │
│  │  What planet is known as the        │    │
│  │  "Red Planet"?                      │    │
│  │                                     │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  [A] Mercury                        │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │  [B] Mars  ✓                        │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │  [C] Jupiter                        │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │  [D] Saturn                         │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  [💡 50:50]  [❄️ Freeze]  [⏭️ Skip]        │
│                                             │
└─────────────────────────────────────────────┘
```

### Layout Structure (Asteroid Dodge - Deep Space)
```
┌─────────────────────────────────────────────┐
│  [Top HUD Bar - Same as Standard]           │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  [Spaceship Visual - Center]        │    │
│  │         🚀 ←→                       │    │
│  │                                     │    │
│  │  ┌───────────────────────────┐      │    │
│  │  │    Question in cockpit    │      │    │
│  │  └───────────────────────────┘      │    │
│  │                                     │    │
│  │  ☄️ Asteroid ← [Timer Bar] → ☄️     │    │
│  │                                     │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  [Answer Options - Same as Standard]        │
│                                             │
└─────────────────────────────────────────────┘
```

### Gameplay Screen UI Elements

| Element ID | Component | Description | States |
|------------|-----------|-------------|--------|
| GAME_001 | Lives Display | 3 heart icons | Full, Empty, Animation (losing life) |
| GAME_002 | Level Indicator | Current level number | Default |
| GAME_003 | Timer Display | Countdown timer | Default, Warning (<10s), Critical (<5s) |
| GAME_004 | Score Display | Current points earned | Default, Incrementing animation |
| GAME_005 | Progress Bar | Question X of 20 | 0-100% with number |
| GAME_006 | Question Card | Container for question text | Default, Image mode |
| GAME_007 | Question Text | The actual question | Default |
| GAME_008 | Question Image | Optional image for image questions | Default, Loading, Loaded |
| GAME_009 | Answer Button A | Option A container | Default, Hover, Correct, Wrong, Disabled |
| GAME_010 | Answer Button B | Option B container | Same as GAME_009 |
| GAME_011 | Answer Button C | Option C container | Same as GAME_009 |
| GAME_012 | Answer Button D | Option D container | Same as GAME_009 |
| GAME_013 | Lifeline Button (50:50) | Remove 2 wrong answers | Available, Used, Cooldown |
| GAME_014 | Lifeline Button (Freeze) | Pause timer | Available, Used, Cooldown |
| GAME_015 | Lifeline Button (Skip) | Skip question (penalty) | Available, Used, Cooldown |
| GAME_016 | Spaceship Visual | Animated player ship | Default, Moving, Hit, Victory |
| GAME_017 | Asteroid Visual | Enemy asteroid (Deep Space) | Default, Approaching, Destroyed |
| GAME_018 | Fuel Bar | Ship fuel level | 0-100%, depleting animation |
| GAME_019 | Shield Display | Ship shield integrity | Full, Damaged, Broken |

### Answer Button States
- **Default:** Dark blue background, white text, subtle border
- **Hover:** Lighter blue, scale 1.02, glow effect
- **Selected:** Orange border, waiting for result
- **Correct:** Green background, checkmark icon, bounce animation
- **Wrong:** Red background, X icon, shake animation
- **Disabled:** Grayed out, no interaction (after 50:50)

### Timer States
- **Normal (>10s):** White text, steady
- **Warning (5-10s):** Yellow text, pulse animation
- **Critical (<5s):** Red text, fast pulse, warning sound

---

## 3.4 RESULTS SCREEN

### Layout Structure
```
┌─────────────────────────────────────────────┐
│  [Starfield Celebration Background]         │
│                                             │
│        ╔═══════════════════════════╗        │
│        ║   🎉 LEVEL COMPLETE! 🎉   ║        │
│        ╚═══════════════════════════╝        │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  ⭐⭐⭐  PERFECT SCORE!            │    │
│  │                                     │    │
│  │  Correct: 20/20                     │    │
│  │  Time: 2:34                         │    │
│  │  Bonus Points: +250                 │    │
│  │  ─────────────────────             │    │
│  │  TOTAL: +2,250 💎                  │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  🏆 NEW BADGE EARNED:               │    │
│  │  "Mars Pioneer"                     │    │
│  │  [Badge Visual]                     │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  [🔄 Retry]    [▶️ Next Level]    [🏠 Home] │
│                                             │
└─────────────────────────────────────────────┘
```

### Results Screen UI Elements

| Element ID | Component | Description | States |
|------------|-----------|-------------|--------|
| RESULT_001 | Result Title | Level Complete / Try Again | Success, Failure |
| RESULT_002 | Star Rating | 1-3 stars based on performance | 1 Star, 2 Stars, 3 Stars |
| RESULT_003 | Score Breakdown | Detailed scoring display | Default |
| RESULT_004 | New Badge Display | Badge earned notification | Hidden, Revealing, Shown |
| RESULT_005 | Retry Button | Restart current level | Default, Hover |
| RESULT_006 | Next Level Button | Proceed to next level | Default, Hover, Locked |
| RESULT_007 | Home Button | Return to main menu | Default, Hover |
| RESULT_008 | Confetti Animation | Celebration particles | Triggered on success |

### Scoring Breakdown
- **Base Points:** 100 per correct answer (20 × 100 = 2,000)
- **Time Bonus:** +1 point per second remaining
- **Perfect Bonus:** +500 for 20/20 correct
- **Streak Bonus:** +50 per consecutive correct (max +500)

---

## 3.5 BADGES COLLECTION SCREEN

### Layout Structure
```
┌─────────────────────────────────────────────┐
│  [Top Bar: ← Back | 🏆 My Badges (12/25)]   │
├─────────────────────────────────────────────┤
│                                             │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐    │
│  │ 🌟    │ │ 🚀    │ │ 🔒    │ │ 🔒    │    │
│  │ First │ │ Level │ │ Mars  │ │ Mars  │    │
│  │ Steps │ │ 10    │ │探索者 │ │ Pioneer│   │
│  │ ✓     │ │ ✓     │ │ 16/20 │ │ Locked│    │
│  └───────┘ └───────┘ └───────┘ └───────┘    │
│                                             │
│  [Filter: All | Earned | Locked]            │
│                                             │
│  [Badge Categories Tab:                    ]│
│  │ Regions │ Milestones │ Special │         │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 3.6 SETTINGS SCREEN

### Layout Structure
```
┌─────────────────────────────────────────────┐
│  [Modal Overlay]                            │
│  ┌─────────────────────────────────────┐    │
│  │  ⚙️ SETTINGS              [X Close] │    │
│  ├─────────────────────────────────────┤    │
│  │                                     │    │
│  │  🔊 Sound Effects    [━━━━━━━━●━━]  │    │
│  │  🎵 Background Music [━━━━━━━━━━●]  │    │
│  │                                     │    │
│  │  ⏱️ Timer Duration   [ 30s ▼ ]      │    │
│  │                                     │    │
│  │  🔤 Text Size        [ Normal ▼ ]   │    │
│  │                                     │    │
│  │  🌙 Dark Mode        [●━━━] Toggle  │    │
│  │                                     │    │
│  │  [Reset Progress]   [Clear Data]    │    │
│  │                                     │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

---

## 4. ANIMATION SPECIFICATIONS

### 4.1 Transitions

| Animation | Duration | Easing | Description |
|-----------|----------|--------|-------------|
| Screen Fade | 400ms | ease-out | Opacity 0→1 for screen transitions |
| Button Pop | 200ms | cubic-bezier(0.68, -0.55, 0.265, 1.55) | Scale 0.9→1.1→1 on click |
| Star Spin | 1000ms | linear | 360° rotation for decorative stars |
| Float | 3000ms | ease-in-out | Y position oscillation ±10px |

### 4.2 Feedback Animations

| Animation | Duration | Trigger | Description |
|-----------|----------|---------|-------------|
| Correct Pulse | 500ms | Right answer | Green glow expansion + scale |
| Wrong Shake | 400ms | Wrong answer | X translation shake ±10px |
| Timer Warning | 1000ms | Timer <10s | Opacity pulse 0.5→1 |
| Life Lost | 800ms | Wrong answer | Heart shrink + fade |
| Point Pop | 600ms | Score increase | Number float up + fade |

### 4.3 Micro-interactions

| Element | Trigger | Animation |
|---------|---------|-----------|
| Button Hover | Mouse enter | Scale 1.05, glow increase |
| Button Click | Mouse down | Scale 0.95, 100ms |
| Level Node Hover | Mouse enter | Glow pulse, scale 1.1 |
| Icon Hover | Mouse enter | Rotate 15°, scale 1.1 |

---

## 5. AUDIO SPECIFICATIONS

### 5.1 Sound Effects

| Sound | File | Usage | Duration |
|-------|------|-------|----------|
| Button Click | click.wav | Any button press | 0.2s |
| Correct Answer | correct.wav | Right answer selected | 0.5s |
| Wrong Answer | wrong.wav | Wrong answer selected | 0.5s |
| Timer Warning | warning.wav | 10 seconds remaining | 1s |
| Level Complete | victory.wav | Success screen appears | 2s |
| Badge Earned | badge.wav | New badge received | 1s |
| Button Hover | hover.wav | Button mouse enter | 0.1s |

### 5.2 Background Music
- **Menu Music:** Ambient space synth, loop 60s
- **Gameplay Music:** Upbeat space rock, loop 120s
- **Victory Music:** Celebratory fanfare, 10s

---

## 6. RESPONSIVE DESIGN BREAKPOINTS

| Breakpoint | Width | Layout Adjustments |
|------------|-------|-------------------|
| Mobile Portrait | <480px | Single column, larger buttons, stacked HUD |
| Mobile Landscape | 480-768px | Side-by-side elements where possible |
| Tablet | 768-1024px | Comfortable spacing, 2-column option |
| Desktop | >1024px | Full layout, hover states enabled |

### Touch Target Requirements
- **Minimum Touch Target:** 44×44px
- **Recommended Touch Target:** 60×60px for primary actions
- **Button Padding:** 16px minimum
- **Spacing Between Buttons:** 12px minimum

---

## 7. ACCESSIBILITY GUIDELINES

### 7.1 Visual Accessibility
- **Color Contrast:** Minimum 4.5:1 for text
- **Focus Indicators:** Visible focus rings on all interactive elements
- **Text Scaling:** Support up to 200% zoom
- **Reduced Motion:** Option to disable animations

### 7.2 Cognitive Accessibility
- **Clear Labels:** Descriptive button text (not just icons)
- **Progress Indicators:** Always show current position in game
- **Error Prevention:** Confirm before destructive actions
- **Consistent Layout:** Predictable screen structure

---

## 8. DATA PERSISTENCE

### 8.1 Local Storage Structure
```javascript
{
  playerProfile: {
    name: "Cosmic Explorer",
    avatarId: 3,
    createdAt: "2024-01-15T10:30:00Z"
  },
  progress: {
    currentLevel: 15,
    completedLevels: [1, 2, 3, ...14],
    starsPerLevel: {1: 3, 2: 3, 3: 2, ...14: 1},
    unlockedRegions: ["Earth", "Moon"]
  },
  stats: {
    totalPoints: 12500,
    questionsAnswered: 280,
    correctAnswers: 245,
    currentStreak: 8,
    bestStreak: 45,
    badgesEarned: ["first_steps", "level_10", ...]
  },
  settings: {
    soundEffects: 0.8,
    music: 0.5,
    timerDuration: 30,
    reducedMotion: false
  }
}
```

---

## 9. ERROR STATES & EDGE CASES

### 9.1 Error Handling

| Scenario | UI Response |
|----------|-------------|
| JSON load failure | "Houston, we have a problem!" message with retry button |
| No internet (if online features) | Offline mode indicator, cached content available |
| Empty question set | Prevent level start, show "Level coming soon" message |
| Timer expires | Auto-select as wrong, proceed to next question |
| All lives lost | Show "Mission Failed" with retry option |

### 9.2 Empty States

| Screen | Empty State Message |
|--------|---------------------|
| No saved progress | "Your space adventure awaits! Start your first mission." |
| No badges earned | "Complete missions to earn badges!" |
| All levels complete | "🚀 You've explored the entire galaxy! Watch for updates." |

---

## 10. STAGE-SPECIFIC MECHANICS

### Stage 1-20: Earth's Orbit
- **Question Types:** Multiple Choice only
- **Timer:** 45 seconds (generous for beginners)
- **Lifelines:** All available
- **Visual Theme:** Blue-green Earth, ISS station, stars
- **Lives:** 3 hearts

### Stage 21-40: Lunar Base
- **Question Types:** Multiple Choice + True/False
- **Timer:** 30 seconds
- **Lifelines:** All available
- **Visual Theme:** Gray moon surface, lunar colonies, Earth view
- **Lives:** 3 hearts

### Stage 41-60: Mars Mission
- **Question Types:** Multiple Choice + Image-based
- **Timer:** 25 seconds
- **Lifelines:** 50:50 and Skip only (no Freeze)
- **Visual Theme:** Red Mars terrain, rovers, dust storms
- **Lives:** 3 hearts

### Stage 61-100: Deep Space
- **Question Types:** All types (MC, TF, Image)
- **Timer:** 20 seconds
- **Lifelines:** Skip only (hardcore mode)
- **Special Mechanic:** "Asteroid Dodge" - Answer before asteroid reaches ship
- **Visual Theme:** Dark purple space, nebulae, galaxies, asteroids
- **Lives:** 3 hearts

---

*Document Version: 1.0*  
*Last Updated: 2024*  
*Author: Lead Game Developer - Astro Quiz Explorer Team*