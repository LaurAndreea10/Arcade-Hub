# 🕹️ Arcade Hub

> Hub interactiv cu 4 mini-jocuri · Vanilla JS · Canvas API · Zero dependențe

**[▶ Live Demo](https://laurandreea10.github.io/Arcade-Hub/)** &nbsp;·&nbsp; [Portofoliu](https://laurandreea10.github.io/codepen-portfolio)

---

## Jocuri disponibile

| Mod | Tip | Mecanic principal |
|-----|-----|-------------------|
| 🏃 **Pixel Runner** | Endless runner | Obstacole procedurale, speed scaling progresiv |
| 🚀 **Neon Shooter** | Space shooter | Valuri de inamici, dificultate crescătoare per wave |
| 🧩 **Logic Grid** | Memory match | Perechi de termeni CRM/tech, 6 seturi rotative |
| ⚡ **Quiz Master** | Trivia | 10 întrebări tech/CRM, timer 15s, sistem streak |

## Sistem comun

- **Leaderboard local** — scoruri persistente via `localStorage` per mod
- **Achievement toasts** — notificări pentru milestone-uri (Speed Demon, Hot Streak, Wave cleared etc.)
- **Scor dinamic** — bonus pe streak la Quiz, eficiență la Grid, distanță la Runner
- **Restart fără reload** — fiecare joc se resetează în-place

## Stack tehnic

```
HTML5 Canvas API     — rendering Runner & Shooter
Vanilla JS ES6+      — game loop, state management, collision detection
localStorage         — persistență scoruri între sesiuni
Zero npm / bundler   — un singur fișier HTML, deploy direct
```

## Structură joc

```
arcade-hub.html
│
├── HUB SCREEN          — selector mod + scoruri best
│
├── PIXEL RUNNER        — requestAnimationFrame loop
│   ├── Generare obstacole procedurală
│   ├── Fizică simplă (gravity + jump)
│   └── Particle system la coliziune
│
├── NEON SHOOTER        — requestAnimationFrame loop
│   ├── Wave spawner cu dificultate scalată
│   ├── Auto-fire cu rată variabilă
│   └── Thruster animat + starfield
│
├── LOGIC GRID          — DOM-based, fără canvas
│   ├── 6 seturi de cuvinte CRM/tech
│   ├── Scor bazat pe moves + timp
│   └── Flip lock pentru UX corect
│
└── QUIZ MASTER         — DOM-based, fără canvas
    ├── 12 întrebări randomizate, 10 per sesiune
    ├── Timer countdown cu urgency state
    └── Streak multiplier + time bonus
```

## Deploy local

```bash
# Clonează repo-ul
git clone https://github.com/LaurAndreea10/Arcade-Hub.git

# Deschide direct în browser — nu necesită server
open arcade-hub.html
```

## Ce demonstrează

Proiectul există ca probă de competențe tehnice într-un context de portofoliu:

- **Game loop** cu `requestAnimationFrame` și delta-time management
- **Collision detection** AABB (axis-aligned bounding box)
- **Procedural generation** — obstacole și valuri generate aleator cu seed de dificultate
- **State machine** simplă pentru tranziții hub ↔ joc ↔ game over ↔ restart
- **Particle system** lightweight fără librării externe
- **DOM management** pentru interfețe Quiz și Grid fără framework
- **Persistență** via `localStorage` cu fallback graceful

---

Built by [Laura Andreea](https://laurandreea10.github.io/codepen-portfolio) · Vanilla JS · Canvas API · 2026
