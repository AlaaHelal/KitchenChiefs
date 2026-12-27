# Kitchen Chiefs

> A 3D time-management cooking game built with Unity and C#.

**Project status:** In development

## Overview

Kitchen Chiefs is a 3D cooking and kitchen-management game in which the player takes the role of a chef working against the clock. Customers' recipe orders arrive during each round, and the player must collect ingredients, prepare them at the appropriate stations, assemble the dishes on plates, and deliver the completed orders before time runs out.

The gameplay focuses on quick movement, using kitchen stations efficiently, keeping track of multiple orders, and preparing the correct combination of ingredients under time pressure.

## Gameplay

A typical round follows this loop:

1. **Review incoming orders.** Recipe requests appear in the order queue.
2. **Collect ingredients.** Pick up the required ingredients from the kitchen's ingredient counters.
3. **Prepare ingredients.** Chop ingredients at the cutting counter and cook suitable ingredients at the stove.
4. **Assemble the dish.** Pick up a plate and add the prepared ingredients required by the recipe.
5. **Deliver the order.** Take the completed plate to the delivery counter. The game checks its contents against the waiting recipes.
6. **Manage the remaining time.** Complete as many orders as possible before the round ends.

The player can carry one kitchen object at a time. To interact with a station, move close to it and face it so that it becomes the selected counter.

### Kitchen stations

| Station | Purpose |
|---|---|
| Ingredient counters | Provide ingredients such as bread, cabbage, cheese, tomato, and uncooked meat. |
| Cutting counter | Processes supported ingredients into their sliced versions. Repeated alternate interactions advance the cutting progress. |
| Stove counter | Cooks suitable ingredients over time. Food can progress from raw to cooked and then to burned if it is left unattended. |
| Plate counter | Supplies plates for assembling orders. The current implementation maintains a limited number of available plates. |
| Delivery counter | Checks a plated dish against the active recipe requests and reports whether the delivery is successful. |
| Trash counter | Discards the kitchen object currently being held. |

### Recipes and ingredients

Recipes and kitchen objects are configured with Unity ScriptableObjects, so recipe data is kept separate from the gameplay code.

The repository currently includes recipe assets for:

- Burger
- Cheese Burger
- Mega Burger
- Salad

The included ingredient assets cover bread, cabbage and cabbage slices, cheese and cheese slices, tomato and tomato slices, and meat in uncooked, cooked, and burned states.

### Round and order management

The current gameplay implementation includes:

- A short start sequence followed by a countdown.
- A **60-second** gameplay round.
- Automatically generated recipe requests selected from the configured recipe list.
- A maximum of **four waiting orders** at a time; new orders are attempted periodically while the queue has room.
- A game-over screen that displays the number of successfully delivered recipes.
- Pause and resume functionality.

These values describe the current code and may change during development.

## Controls

The default keyboard controls are:

| Action | Default input |
|---|---|
| Move | `W`, `A`, `S`, `D` or the arrow keys |
| Interact | `E` |
| Alternate interaction | `F` |
| Pause / resume menu | `Esc` |

A gamepad left stick is also mapped for movement in the Input System actions. The options screen lets the player rebind the movement, interaction, alternate-interaction, and pause actions.

## Options and audio

The options screen currently provides:

- Rebinding for movement and interaction controls.
- Separate music and sound-effects volume controls.
- Local persistence for the selected input bindings and volume settings using Unity PlayerPrefs.

Sound effects are connected to gameplay events such as picking up and dropping objects, chopping, discarding an object, and successful or failed deliveries.

## Built with

| Technology | Version / use |
|---|---|
| Unity Editor | `6000.4.7f1` |
| C# | Gameplay and application logic |
| Universal Render Pipeline (URP) | `17.4.0` |
| Input System | `1.19.0` |
| Cinemachine | `3.1.5` |
| Unity UI (uGUI) | `2.0.0` |
| TextMeshPro | UI text |

## Code organization

The main gameplay systems are separated by responsibility:

- **GameManager** controls the round states, countdown, timer, pause state, and game-over transition.
- **PlayerController** handles player movement, counter selection, interactions, and the object the player is carrying.
- **InputManager** reads the Unity Input System actions and manages configurable bindings.
- **BaseCounter** defines the shared interaction and object-holder behaviour for kitchen counters. Specific counter classes implement ingredient dispensing, chopping, cooking, plating, delivery, and disposal.
- **KitchenObjects** and **PlateKitchenObject** manage object ownership, ingredient attachment, and plate contents.
- **DeliveryManager** creates incoming recipe requests, checks submitted plates, and tracks successful deliveries.
- **ScriptableObjects** store ingredient definitions and the data used by cutting, frying, burning, and complete recipes.
- **UI scripts** display the menus, order queue, progress indicators, options, pause screen, and game-over results.

## Development notes

This project is a work in progress. Gameplay balance, recipe content, controls, and presentation may change as development continues. The timings and order limits documented above reflect the current implementation rather than fixed design requirements.
