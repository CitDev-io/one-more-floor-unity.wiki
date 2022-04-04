## Script Types
1. CORE SCRIPTS - Game state, Game Logic, C# scripts. Standalone, playable C# game. Bundled together. Cannot access MONO scripts.
2. MONO SCRIPTS - Uses listeners to detect events in the CORE scripts and "performs" the events in Unity. Can access CORE script bundle.

### PERFORMANCE (Mono script only concept)
- An asynchronous operation where an event fired in a CORE script must be displayed to the user. Ex: A tile has a "onSelected" event. When this fires, we need to show the user that it was selected! Maybe it flips, turns, changes color. Maybe a rocket flies into the screen and smashes into it. Whatever it is, we can't assume it's a synchronous operation. 

### PAUSE (Mono script only concept)
- Disable Player+Board inputs
- Suspend any running timers/async events

### CLEAN PAUSE (Mono script only concept)
Await all performances to complete, then:

- Suspend any performance timers
- Disable inputs


