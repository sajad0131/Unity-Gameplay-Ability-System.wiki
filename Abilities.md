# Abilities

Abilities are actions a character can perform, like casting a spell or using an item.

## Core Components

* **`AbilityDefinition`**: A `ScriptableObject` that defines an ability's cost, cooldown, cast time, targeting, and effects.
* **`AbilitySystem`**: The central `MonoBehaviour` that manages a character's abilities. It handles activation, cooldowns, and casting.

## How to Create an Ability

1.  Right-click in the Project window and go to `Create > GAS > Ability Definition`.
2.  Configure the ability in the Inspector, including its cost, cooldown, targeting, and effects.
3.  Add the `AbilityDefinition` to the `Initial Abilities` list on a character's `AbilitySystem` component.

## Example: Activating a "Fireball" Ability

```csharp
// In your character's control script
public class PlayerController : MonoBehaviour
{
    public AbilitySystem abilitySystem;
    public AbilityDefinition fireballAbility;
    public GameObject target;

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.F))
        {
            abilitySystem.TryActivateAbility(fireballAbility, target);
        }
    }
}