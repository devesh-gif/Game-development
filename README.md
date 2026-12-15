# 🪳 CHAPPAL
### A 3D Hide-and-Seek Survival Game | Unreal Engine 5.8

## 📖 About the Game

**Chappal** is a 3D hide-and-seek survival game developed using Unreal Engine 5.8 and Blueprint Visual Scripting.

The game takes place inside a house where a human player must protect two grain sacks from hungry cockroaches. The cockroaches attempt to consume all the grains while avoiding being caught by the Seeker.

The game combines survival, strategy, character movement, interaction mechanics and a humorous concept inspired by the familiar human-versus-cockroach experience.

## 🎯 Game Objective

The game features two opposing roles:

**1. Seeker (Human Player)**
- Protect both grain sacks.
- Find and eliminate cockroaches.
- Prevent cockroaches from consuming all the grains.
- Survive until the round timer expires.

**2. Cockroach**
- Find the grain sacks inside the house.
- Consume grains to survive.
- Avoid the Seeker and its chappal attacks.
- Consume all available grains before being eliminated.

## 🏠 Game Environment

The game takes place inside a 3D house environment.

- Indoor house environment with multiple rooms.
- Two grain sacks placed at random indoor locations.
- Different areas provide hiding and movement opportunities for cockroaches.
- Collision-based interaction zones around grain sacks.
- Character spawning at designated locations.

## 🪳 Characters

### Seeker – Human Character

The Seeker is responsible for protecting the grain sacks.

**Abilities:**
- First-person movement.
- Camera rotation using mouse controls.
- Chappal-based projectile attack.
- Chappal-based melee attack.
- Search for and eliminate cockroaches.

### Cockroach Character

The Cockroach is the survival character that tries to consume the available grains.

**Abilities:**
- 3D character movement.
- Walking animation.
- Grain sack interaction.
- Continuous grain consumption.
- Eating interruption when moving away from the sack.
- Avoiding the Seeker.

## 🌾 Grain Consumption System

Each grain sack starts with a defined grain quantity.

- Two grain sacks are placed inside the house.
- Each sack contains 20 grains in the current prototype.
- A cockroach must enter the sack's interaction area to eat.
- Each successful bite reduces the grain quantity by one.
- Eating takes a random duration of approximately 1–1.5 seconds per bite.
- Eating stops when the cockroach leaves the interaction area.
- When the grain quantity reaches zero, the grain sack disappears.

## 📊 Grain Monitoring UI

The game includes a custom grain monitoring interface built using Unreal Motion Graphics (UMG).

**UI Features:**
- Progress bar showing remaining grains.
- Text showing current and maximum grain quantities.
- Visibility controlled by the cockroach's proximity to a grain sack.
- Updates based on grain consumption.

## ⚔️ Chappal Attack System

The Seeker uses a chappal as the primary weapon.

Planned attack mechanics include:

- Projectile attack using left mouse click.
- Melee attack using right mouse click.
- Attack and charging mechanics.
- Cockroach elimination through successful attacks.

## ⏱️ Game Rules

| Rule | Description |
|---|---|
| Round duration | 3 minutes |
| Grain sacks | 2 |
| Initial grains per sack | 20 |
| Total initial grains | 40 |
| Eating duration | Random 1–1.5 seconds per bite |
| Seeker objective | Protect the grain sacks |
| Cockroach objective | Consume all available grains |

### 🏆 Winning Conditions

**Seeker wins when:**
- The round timer reaches zero while at least one grain remains, or
- All cockroaches are eliminated.

**Cockroaches win when:**
- All available grains from both sacks are consumed.

## 🎮 Controls

| Action | Input |
|---|---|
| Move forward | W |
| Move backward | S |
| Move left | A |
| Move right | D |
| Look around | Mouse movement |
| Cockroach eating | Left mouse button |
| Seeker projectile attack | Left mouse button |
| Seeker melee attack | Right mouse button |
| Developer character switching | C |

*Controls and character-specific input behaviour are subject to the final gameplay implementation.*

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Unreal Engine 5.8 | Game development |
| Blueprint Visual Scripting | Gameplay programming |
| Enhanced Input System | Player input handling |
| UMG | User interface |
| Animation Blueprints | Character animation |
| Skeletal Meshes | Character models |
| Collision Detection | Interaction and overlap systems |
| Blender | 3D modelling and animation preparation |

## 🧩 Technical Architecture

The project uses separate Blueprints for different gameplay systems.

| Blueprint | Responsibility |
|---|---|
| `BP_Seeker` | Human player character and movement |
| `BP_Cockroach` | Cockroach movement and eating interaction |
| `BP_GrainSack` | Grain quantity and consumption logic |
| `BP_GameMode` | Game mode and default pawn configuration |
| `WBP_GrainBar` | Grain quantity display |
| `ABP_AdventureGuy` | Seeker character animation |
| `ABP_Cockroach` | Cockroach character animation |

## 🚀 Future Scope

The project can be expanded with the following features:

- Intelligent cockroach AI.
- Randomized grain sack spawning.
- Multiple cockroach characters.
- Improved chappal throwing and melee mechanics.
- Advanced character animations.
- Sound effects and background music.
- Main menu and game settings.
- Score system and survival statistics.
- Multiplayer gameplay.
- Improved house environments and interactive objects.

## 🎯 Project Vision

The goal of Chappal is to create an entertaining and interactive survival experience with unique gameplay mechanics.

The project also serves as a practical exploration of Unreal Engine development, including Blueprint programming, character controllers, animation systems, collision detection, UI development and gameplay architecture.

## 👨‍💻 Developer

**Devesh Patil**

- GitHub: https://github.com/devesh-gif
- LinkedIn: https://www.linkedin.com/in/patil-vijay-devesh-05b73b392/

---

**Chappal – Protect the grains. Catch the cockroaches. Survive the house.**
