# Terminology (condensed from `00 - Core/04 - Terminology.md`; the vault note wins)

Implementation note: **`Run` is the current implementation term for the active Expedition lifetime.**

| Term | Meaning |
|---|---|
| Ability | Player-activatable combat behaviour that exists independently of what grants it |
| Ability Unlock | *Persistent* access to an ability in the progression/preparation ecosystem (doesn't mean it's equipped every run) |
| Ability Acquisition | *Expedition-owned* ownership of an ability by a character during one run |
| Support Character | Autonomous persistent character accompanying the hero, acting by configured tactics |
| Targeting Policy | Rules an autonomous actor uses to choose between valid targets |
| Targeting Priority | Preference layered on a policy (Prefer Elite / Rare); influences candidate preference, not a new hard-coded mode |
| Threat Class | Combat importance: Normal / Elite / Boss |
| Opportunity Rarity | How unusual/desirable a monster/encounter is as a reward opportunity, independent of combat threat |
| Level Encounter | Player-understandable threat/opportunity above low-level spawn-group implementation |
| Encounter Definition | Authored, portable gameplay content describing an encounter independent of location/occurrence (ScriptableObject) |
| Encounter Site | Authored world location able to host compatible encounters |
| Runtime Encounter | One occurrence of an encounter in an active expedition (Available → Selected → Started → Completed/Expired) |
| Encounter Directive | Player's current instruction for which encounter/destination the party travels to |
| Encounter Commitment | State once selected/started so normal expiry no longer removes it |
| Encounter Supply | Process maintaining current/future encounter opportunities (≥3 selectable in normal play) |
| Forecast / Schedule | Player-facing plan of upcoming encounters/events (a plan, not an immutable script) |
| Escalation | Long-term increasing danger of an expedition |
| Intensity | Immediate gameplay pressure right now; may fall while Escalation rises |
| World Event | Temporary expedition/regional condition affecting the world (not one selectable encounter) |
| Ambient Route | Designer-authored connected path guiding ambient population and automatic exploration |
| Route Node / Segment / Group | Meaningful position / traversable relationship / exact authored collection of geography; Tags are separate semantic data assets |
| World Time | Accelerated 24-hour clock for an expedition |
| Expedition Day / World Timestamp | Numbered day / day + time-of-day (event identity needs the day, not bare 18:00) |
| Daily Schedule Profile | (Exploratory) recurring time-of-day tendencies for the scheduler |
| Persistent Progression | Survives expedition success and failure; affects preparation |
| Expedition Progression | Temporary, owned by one expedition, discarded at its end |
| Prepared Build | Persistent/pre-run configuration brought into an expedition |
| Expedition Build | Temporary build developed during one expedition (`RunBuild`) |
| Expedition Success | Clearing the Apex success threshold (level/region clear ≠ success) |
| Post-Apex Endurance | Optional continued play after success with continuing escalation |
| Character roles | Signature / Utility / Sustain (Sustain ≠ healing; may be shields, regen, damage-based recovery, mitigation) |
