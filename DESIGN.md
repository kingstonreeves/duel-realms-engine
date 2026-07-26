🔷 PILLAR 1 — AR-First Dueling
The engine must support an AR glasses dueling experience where:

Monsters are rendered as 3D holograms via waveguide optics (XREAL Ultra → Meta Orion path)
Cards are physical but recognized via computer vision
The dueling arena is spatially anchored to a real-world surface
JARVIS AI serves as duel assistant, rules arbiter, and HUD
Engine impact: The Lua core remains authoritative for game state, but a new C# rendering bridge must expose game events (summon, attack, destroy, activate) as structured messages consumable by Unity AR.

🔷 PILLAR 2 — EDOPro Compatibility
The engine must remain a proper superset of EDOPro:

All 12,000+ cards must function identically to EDOPro
Custom card scripts (.lua) must be drop-in compatible
Replay format (.yrp) must be compatible
Banlist format (lflist.conf) must be compatible
YGOPRODeck API integration for card database sync
Engine impact: The fork strategy is to keep EDOPro's ocgcore untouched and build Duel Realms as a new frontend layer. The C# bridge wraps libocgcore.so via Unity Native Plugin.

🔷 PILLAR 3 — Multiplayer Spatial Anchoring
Two players in the same physical space:

Shared AR coordinate space via spatial anchor negotiation
Low-latency P2P duel sync (target: <50ms)
Network layer: protobuf serialization over WebRTC data channels
Graceful fallback to remote dueling (standard EDOPro netplay)
Engine impact: New networking module — duel-realms-net — that extends EDOPro's existing TCP-based netplay with WebRTC + spatial anchor metadata.

🔷 PILLAR 4 — JARVIS AI Integration
JARVIS serves four roles:

Duel Assistant — "JARVIS, what does that face-down do?" → card lookup
Rules Arbiter — real-time chain explanation, timing clarifications
HUD Renderer — LP tracker, card info overlays, phase indicator
Post-Game Analyst — replay breakdown, misplay detection, improvement suggestions
Engine impact: The bridge must expose a structured game state snapshot at every chain link resolution and phase transition that JARVIS can query.

🔷 PILLAR 5 — Physical Card Recognition
Players use physical cards; the glasses scan them:

Computer vision pipeline: card art → feature extraction → YGOPRODeck image DB match
Must handle sleeves, glare, partial occlusion, angled views
Fallback: manual card name entry via voice ("JARVIS, I summon Dark Magician")
Engine impact: Card recognition is a Unity-side concern. The engine must support an "external card source" mode where card identity is fed from CV rather than deck file.
✅ Acceptance Criteria
 DESIGN.md exists at repo root with all 5 pillars documented
 Each pillar includes engine impact analysis
 EDOPro fork strategy is clearly defined (untouched core + new rendering/multiplayer bridge)
 Architecture diagram (ASCII or mermaid) showing: Physical Cards → CV → Lua Core → C# Bridge → Unity AR → Glasses
 Non-goals section (what this engine will NOT do in Phase 1)
 