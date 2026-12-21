# Survive - Product Requirements Document

## 1. Document Status

- **Product:** Survive
- **Document owner:** TBD
- **Target release:** First playable vertical slice
- **Last updated:** 2026-12-21
- **Status:** Draft

## 2. Product Summary

Survive is a 3D multiplayer strategy-survival game in which players build defenses, collect loot, and defend their income from rival players. Matches revolve around a five-minute disaster cycle: players use preparation time and their defenses to survive a disaster, while other players may enter the same shared map and attempt to steal loot.

The first release is a vertical slice that proves the core loop:

1. Choose or purchase loot and defense upgrades.
2. Build walls, doors, windows, and turrets.
3. Earn money from loot structures during the preparation phase.
4. Defeat or evade rival players attempting to steal loot.
5. Survive a tiered disaster.
6. Reset defenses and unstolen loot at the end of the disaster.

## 3. Goals

### 3.1 Player Goals

- Build a defensible base quickly and clearly.
- Make meaningful risk-versus-reward decisions when placing loot and defenses.
- Protect earned loot from other players.
- Progress toward rarer, stronger loot and defenses.
- Replay matches with different builds and strategies.

### 3.2 Product Goals

- Deliver a complete 3D five-minute match loop.
- Make the tier system understandable and visually recognizable.
- Create tension between earning income and securing loot.
- Support reliable multiplayer theft and defense interactions.
- Establish reusable systems for future buildings, turrets, disasters, and tiered content.

### 3.3 Success Measures

The exact target values should be validated during playtesting. Initial targets:

- At least 75% of test players understand how to place loot and defenses within five minutes.
- At least 70% complete a full disaster cycle on their first match.
- At least 50% begin a second match.
- Theft is possible in at least 80% of test matches.
- No player action desynchronizes the shared match for more than one second in normal network conditions.

## 4. Non-Goals

The initial release does not include:

- A persistent open world.
- A player-driven trading economy.
- Guilds, clans, or alliances.
- A campaign or story mode.
- Procedural generation of all content.
- Mobile support.
- Advanced anti-cheat beyond server-authoritative validation.

Persistent progression may be considered after the vertical slice is validated.

## 5. Target Audience

Primary players are players of 3D multiplayer survival, tycoon, and base-defense games who enjoy:

- Short competitive matches.
- Building and defending bases.
- Loot rarity and collection.
- Player-versus-player tension.
- Fast upgrade choices and repeated attempts.

## 6. Platform and Technical Requirements

- The game is fully 3D in presentation and gameplay.
- The MVP is intended for desktop platforms.
- The server controls match state, timers, combat, theft, currency, and disaster outcomes.
- The client provides movement, camera, targeting, building, interaction, visual feedback, and non-authoritative prediction only where appropriate.
- The shared environment must support multiple players and rival base interactions.
- Network events must prevent clients from granting themselves currency, items, or defense placements.

## 7. Core Match Flow

### 7.1 Match Phases

#### Lobby

- Players join or are assigned to a match.
- The match loads the arena and shared disaster state.
- Players receive a starting allowance of currency and a basic building set.

#### Preparation

- The preparation timer lasts five minutes.
- Players place defenses and loot structures.
- Loot structures generate currency continuously.
- Players may leave their base to attack or steal from others.
- Players may buy, upgrade, sell, or reposition eligible structures.

#### Disaster

- At the end of preparation, disaster selection and warning occur.
- The disaster lasts for a fixed duration.
- The disaster attacks or modifies the arena according to its tier and type.
- Combat remains active; players may continue stealing loot if the rules permit.
- Defenses and loot structures may be damaged or destroyed.

#### Match Resolution

- At disaster completion, the round ends.
- All unstolen loot and defenses reset for the next round.
- Stolen loot is awarded to its thief according to the economy rules.
- Match results and earned rewards are shown.
- Players return to preparation for the next round or match lobby.

### 7.2 Round Reset

The following reset at the end of a disaster:

- Player defenses.
- Unstolen loot.
- Loot structure placement.
- Defensive structure placement.
- Temporary disaster effects.

The following are not reset unless a separate mode or progression system defines them:

- Persistent account progression.
- Permanent unlocks.
- Player cosmetic selections.

## 8. Shared Map

### 8.1 Roads

The arena contains two primary activity roads:

1. **Loot Road:** Loot-related structures generate money per second. These structures are the main source of match income and are vulnerable to theft.
2. **Defense Road:** Players spend currency on walls, doors, windows, turrets, and other protective structures.

The map also requires clear public routes, base boundaries, loot interaction points, and safe spawn areas.

The visual and mechanical relationship between loot and defense structures must be immediately understandable: loot increases income and risk, while defenses protect that income.

### 8.2 Base Requirements

Each player or team base must support:

- Unambiguous ownership boundaries.
- Clear placement zones.
- Wall and door placement.
- Window or ranged-visibility placement.
- Loot storage or loot structure placement.
- Entry and exit paths.
- Theft interaction points.

## 9. Building System

### 9.1 Building Placement

- Players select an item from the build menu.
- Valid placement previews are shown in real time.
- The preview uses green for valid placement and red for invalid placement.
- Placement is blocked if the location collides with map geometry or another structure.
- Placement is blocked outside an owned build zone.
- Placement can require sufficient currency and an available build slot.
- Placement is confirmed through a server-authoritative request.

### 9.2 Building Categories

#### Defensive Structures

- Walls.
- Doors.
- Windows.
- Gates.
- Reinforcements.
- Cover structures.

#### Turrets

- Miniguns.
- Crossbows.
- Lasers.
- Railguns.
- Additional turret types may be added after the vertical slice.

#### Loot Structures

- Structures that generate money per second.
- Loot storage or extraction points.
- Tiered structures with different income, capacity, and theft risk.

### 9.3 Building Health and Destruction

- Every structure has maximum health and a damage state.
- Turrets can target eligible players or disaster entities.
- Doors and windows are interaction-capable structures, not simply visual props.
- Wall and door health must be represented by visible damage feedback.
- Destroyed structures are removed immediately and affect placement, access, and income.
- A structure being stolen or destroyed must never create duplicate loot or currency.

## 10. Turret System

### 10.1 Turret Requirements

The MVP turret types are:

| Turret | Tier availability | Primary behavior |
| --- | --- | --- |
| Minigun | Common and above | Rapid, lower-damage fire |
| Crossbow | Common and above | Slower, higher-impact ranged fire |
| Laser | Uncommon and above | Continuous or pulse beam damage |
| Railgun | Rare and above | Slow, high-damage line damage |

### 10.2 Turret Behavior

- Turrets acquire targets within a defined range and field of view.
- Turrets consume no player ammunition in the MVP.
- Turrets attack valid rival players and potentially disaster entities.
- Teammates are not targeted in modes that support teams.
- Turret state is synchronized for aiming, firing, damage, and destruction.
- Turrets are placable and upgradeable by tier.

## 11. Tier System

All tiered content uses the following tier order:

1. Common
2. Uncommon
3. Rare
4. Epic
5. Legendary
6. Mythic
7. Secret
8. Godly
9. Eternal
10. Cosmic

### 11.1 Tier Rules

- Higher tiers are rarer and stronger.
- Tier does not replace mechanical identity; every item has a base role.
- Higher-tier items receive more than a simple stat multiplier if that improves strategic identity.
- Tier must be communicated through name, color, icon, and 3D or UI effects.
- Exact drop and purchase weights must be data-driven.
- The same tier system must apply consistently to loot, defenses, turrets, and disasters.

### 11.2 Recommended Tier Color Convention

| Tier | Suggested color |
| --- | --- |
| Common | Gray or white |
| Uncommon | Green |
| Rare | Blue |
| Epic | Purple |
| Legendary | Orange |
| Mythic | Magenta |
| Secret | Cyan |
| Godly | Gold |
| Eternal | White-to-gold |
| Cosmic | Dark purple with rainbow or star effects |

Final colors must maintain sufficient contrast and accessibility.

## 12. Economy

### 12.1 Currency

- Players receive an initial match currency allowance.
- Loot structures generate currency per second.
- Stolen loot or delivered loot provides additional currency.
- Match currency is used for buildings, turrets, repairs, and upgrades.
- Currency earned in one match does not automatically guarantee permanent progression.

### 12.2 Loot Theft

- Rival players may steal loot from another player's base.
- Theft requires a defined interaction, distance, and time.
- Theft progress must have a visible state.
- The server determines whether a theft completes.
- The thief must carry or deliver loot to receive the reward.
- The victim receives a theft alert and visual indicator when possible.
- Loot abandoned or dropped on death must follow server-authoritative rules.

### 12.3 Loot Protection

Defenses protect loot through:

- Physical barriers.
- Locked or reinforced doors.
- Turrets.
- Alarms or theft alerts.
- Limited loot access zones.

The MVP should make theft difficult but achievable, rather than impossible or instantaneous.

## 13. Disaster System

### 13.1 Disaster Frequency

- A disaster occurs after every five-minute preparation period.
- The player-facing timer clearly displays time remaining.
- The game warns players before the disaster begins.
- The disaster tier must be announced before the disaster starts.

### 13.2 Disaster Tiers

Disaster tier follows the shared tier order. Higher tiers cause more severe effects.

Examples:

- Common: Minor fire, debris, or periodic damage.
- Uncommon: Faster or stronger hazards with increased coverage.
- Rare: Multiple hazard types or player movement penalties.
- Epic: Large-area destruction and reinforced hazard behavior.
- Legendary and above: Tier-specific world-changing effects.

The MVP should implement a small set of tested disasters rather than one effect for every tier.

### 13.3 Disaster Rules

- The server decides the active disaster and tier.
- Hazard areas, timing, and damage are synchronized.
- Disaster effects are visually and audibly distinct.
- The disaster must not unfairly eliminate a player outside a mechanically valid hazard.
- At disaster completion, temporary effects are removed.
- A disaster must reset defenses and unstolen loot as required by the round rules.

### 13.4 MVP Disaster Content

The vertical slice should include at least:

- One area hazard.
- One environment or structure hazard.
- One enemy or entity-based hazard.

Examples may include a meteor shower, an earthquake, or hostile creatures.

## 14. Player Controls and UX

### 14.1 Required Controls

- Movement.
- Look or camera control.
- Jump.
- Sprint.
- Interact.
- Build menu.
- Structure selection.
- Placement confirm/cancel.
- Primary fire or combat action.
- Map or base status view.
- Match timer and disaster status.

Exact key bindings are TBD and must be configurable.

### 14.2 Required HUD

- Match timer.
- Active or upcoming disaster.
- Player currency.
- Income per second.
- Health and armor.
- Stolen loot or carried loot indicator.
- Nearby structure health.
- Theft warning.
- Build and upgrade feedback.

### 14.3 Accessibility

- Text and important UI states must not rely on color alone.
- Color-blind-safe alternatives must represent rarity and status.
- Destruction, theft, warnings, and disaster starts require visual and audio feedback.
- Controls and keybindings must be configurable.
- UI must support a readable camera and desktop screen sizes.

## 15. Matchmaking and Multiplayer

### 15.1 MVP Requirements

- Join or host a shared match.
- Assign players to the arena.
- Spawn and respawn players according to match rules.
- Synchronize structures, health, currency, timers, theft, and disaster state.
- Remove disconnected players safely.
- Reconnect or spectate is optional for the MVP.

### 15.2 Server Authority

The server must validate:

- Placement location.
- Placement cost.
- Damage and health.
- Turret eligibility and firing.
- Loot generation.
- Theft starts and completions.
- Currency awards.
- Disaster tier and timing.
- Round resets.

## 16. Content and Data Requirements

The MVP should use data-driven definitions for:

- Tier names and visual settings.
- Rarity weights.
- Structure health and cost.
- Loot generation.
- Loot capacity and theft difficulty.
- Turret damage, range, fire rate, and targeting.
- Disaster type, tier, duration, and damage.
- Reset and award values.

Each definition must include an identifier, display name, description, tier, and required balance values.

## 17. MVP Scope

### 17.1 Included

- One complete 3D arena.
- One shared multiplayer match mode.
- Player movement and interaction.
- One or more rival base layouts.
- Walls, doors, windows, and four turret types.
- Loot Road structures with income per second.
- Defense Road or equivalent upgrade shop.
- Five-minute timer.
- Tiered loot and defense items.
- Three disaster types.
- Theft with carry or delivery behavior.
- Round reset.
- Match timer, health, currency, income, and warning HUD.

### 17.2 Deferred

- Permanent progression.
- Seasonal content.
- Cosmetic marketplace.
- Advanced clans or teams.
- Large anti-cheat infrastructure.
- Multiple maps.
- Full ten-disaster roster.
- Spectator mode.
- Mobile and console ports.

## 18. User Stories

### Building

- As a player, I want to place walls, doors, windows, and turrets so that I can protect loot.
- As a player, I want to preview a structure before buying it so that I do not waste currency.
- As a player, I want to upgrade existing structures so that I can respond to stronger threats.

### Loot

- As a player, I want loot structures to generate money every second so that I can afford stronger defenses.
- As a player, I want to steal another player's loot so that I can compete for income and risk.
- As a player, I want a clear warning when someone is stealing from me.

### Disasters

- As a player, I want a timer and warning before each disaster so that I can prepare.
- As a player, I want disasters to have escalating tiers so that later rounds feel more dangerous.
- As a player, I want defenses and loot to reset after disaster completion so that each cycle creates a new building decision.

### Turrets

- As a player, I want visible turret behavior so that I can judge whether a base is well defended.
- As a player, I want distinct weapon types so that turret placement is strategic.

## 19. Acceptance Criteria

### Match Loop

- A match timer starts when the lobby is ready.
- A disaster begins exactly after the configured preparation duration.
- The disaster tier and warning are visible to all connected players.
- The round reset is applied after the disaster ends.
- No player receives currency or structure creation without a server-validated action.

### Building

- Invalid placement is rejected and clearly communicated.
- Currency is deducted only after successful placement.
- A structure can be damaged and destroyed.
- A structure state is synchronized to all relevant players.

### Loot and Theft

- Loot generates currency at a visible per-second rate.
- Theft requires a valid interaction and can be interrupted.
- Loot cannot be awarded twice.
- The theft result is synchronized to the victim and thief.
- Delivered stolen loot is reflected in the thief's match economy.

### Turrets

- Turrets acquire valid targets only within their configured range and field of view.
- Turret damage is synchronized.
- Turret shots cannot pass through an invalid target or wall when collision rules require them to stop.
- A destroyed turret no longer fires or generates effects.

### Reset

- Player structures are removed or reset after disaster resolution.
- Temporary disaster hazards are removed.
- Unstolen loot is removed or returned to its configured reset state.
- Completed theft awards remain valid according to match rules.

## 20. Analytics

Track at minimum:

- Match starts and completions.
- Preparation and disaster phase duration.
- Lobby abandonment.
- Currency earned per second.
- Most placed structures.
- Most upgraded structures.
- Theft attempts, interruptions, completions, and rewards.
- Victims of theft.
- Turret kills or damage.
- Disaster kills and survival rates.
- Disasters by tier.
- Player return rate.
- Average player placement time.

## 21. Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Building is too complex for the five-minute match | Use limited placement categories and strong valid/invalid previews |
| The economy is too grindy | Start with a useful allowance and tune income in playtests |
| Theft is too easy or impossible | Use server-controlled theft timers and visible defenses |
| Disaster unfairly destroys all preparation | Add warnings, clear hazards, and predictable behavior |
| Tier progression becomes purely numerical | Give higher tiers visual identity and mechanical bonuses |
| Multiplayer state becomes inconsistent | Keep timers, currency, damage, theft, and placement server-authoritative |
| Visual rarity system overwhelms the HUD | Create a compact rarity component and consistent tier colors |

## 22. Open Questions

The following decisions require stakeholder or playtest validation:

1. Does every player receive a base, or do players compete for territory?
2. Is the match solo, team-based, or both?
3. Can loot be physically carried, or is theft instant once an interaction completes?
4. Does carrying loot reduce speed or expose the player to damage?
5. Are defenses lost after every disaster, or only damaged?
6. Can structures be repaired during the round?
7. What disaster tiers are available in the MVP?
8. Is match currency persistent, and if so, for how long?
9. How are players matched and how many players are in a match?
10. Are teams required to share loot and defense progress?

Until these questions are resolved, implementation should isolate these assumptions behind configuration values.
