# Attributes

Attributes are the fundamental numerical properties of your characters, such as **Health**, **Mana**, or **Stamina**.

## Core Components

* **`AttributeDefinition`**: A ScriptableObject that defines a new type of attribute. Here you can set its name, description, default value, min/max values, and regeneration properties.
* **`AttributeSet`**: A `MonoBehaviour` you attach to a GameObject to give it a set of attributes. You assign your `AttributeDefinition` assets to this component.
* **`AttributeValue`**: A class that holds the runtime value of an attribute, including its base value and any modifications from effects.

## How to Create a New Attribute

1.  In the Project window, right-click and go to `Create > GAS > Attribute Definition`.
2.  Name the new asset (e.g., "Health").
3.  Select the asset and configure its properties in the Inspector.

## Example: `AttributeDefinition` for Health

```csharp
// In AttributeDefinition.cs
[CreateAssetMenu(fileName = "NewAttribute", menuName = "GAS/Attribute Definition")]
public class AttributeDefinition : ScriptableObject
{
    [Header("Info")]
    public string attributeName = "Health";
    [TextArea] public string description = "Attribute description.";

    [Header("Values")]
    public float defaultBaseValue = 100f;
    public float minValue = 0f;
    public float maxValue = 100f;

    [Header("Regeneration")]
    public bool hasRegeneration = false;
    public float regenerationRate = 5f; // Per second
    public float regenerationDelay = 2f; // After taking damage
}