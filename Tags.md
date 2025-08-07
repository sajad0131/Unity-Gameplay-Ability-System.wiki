# Tags

Tags are a powerful way to manage states, immunities, and other gameplay logic.

## Core Components

* **`GameplayTag`**: A simple `ScriptableObject` that acts as a unique identifier.
* **`TagSystem`**: A `MonoBehaviour` that keeps track of which tags are currently active on a GameObject.

## How to Use Tags

1.  Create `GameplayTag` assets for each state you want to track (e.g., "Stunned," "Invulnerable").
2.  In your `AbilityDefinition`s, you can:
    * Add tags to `Required Tags` to make the ability require those tags to be active.
    * Add tags to `Blocked By Tags` to prevent the ability from being used if those tags are active.
3.  In your `GameplayEffect`s, you can add tags to `Granted Tags` to have the effect apply those tags for its duration.