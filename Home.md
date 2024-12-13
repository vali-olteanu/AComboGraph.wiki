
# AComboGraph Plugin User Manual

Welcome to the **AComboGraph Plugin**! This plugin allows developers to create and manage complex combo systems for their Unreal Engine projects, enabling fluid, branching animations and interactions based on player or AI inputs. This manual will guide you through the features, setup, and use of the plugin.

---

## Table of Contents
1. [Key Features](#key-features)
2. [Installation](#installation)
3. [Getting Started](#getting-started)
4. [Core Concepts](#core-concepts)
   - Combo Graph
   - Combo Node
   - Transitions
   - Conditions
5. [Using the Plugin](#using-the-plugin)
   - Creating a Combo Graph
   - Adding Nodes and Transitions
   - Defining Transition Conditions
   - Using Anim Montages and Notifies
   - Configuring AComboComponent
6. [Debugging Tools](#debugging-tools)
7. [Known Limitations](#known-limitations)
8. [Best Practices](#best-practices)
9. [Support](#support)

---

## Key Features

- **Visual Graph System**: Design combo chains using an intuitive node-based editor.
- **Customizable Transitions**: Define conditions for transitioning between combo states.
- **Input Handling**: Easily integrate with Unreal Engine’s Enhanced Input System.
- **Dynamic AI Support**: Create combo logic for both players and NPCs.
- **Debugging Utilities**: Debug combo flows in real-time.

> **Warning**: The plugin does not support multiplayer or replication out-of-the-box.

---

## Installation

1. Download the **AComboGraph Plugin** from the Unreal Engine Marketplace.
2. Extract the plugin into your project’s `Plugins` folder.
3. Open your Unreal Engine project.
4. Go to `Edit > Plugins`, find **AComboGraph**, and enable it.
5. Restart your project to finalize the installation.

---

## Getting Started

1. **Enable Plugin**: Ensure the plugin is active in the `Plugins` menu.
2. **Setup Input Actions**: Define input actions using the Enhanced Input System. These will be used for combo transitions.
3. **Create a Combo Graph**:
   - Right-click in the `Content Browser` and select `AComboGraph` from the `Blueprint` or `Miscellaneous` categories.
   - Open the graph editor to start building your combo logic.

---

## Core Concepts

### Combo Graph
The central container for your combo logic. It contains nodes (states) and edges (transitions) that define the flow of combos.

### Combo Node
A state in the combo graph, typically representing a specific animation or action.

- **Start Node**: The entry point of the combo.
- **Combo Node**: Represents a step in the combo sequence.

### Transitions
Edges between nodes that define how and when a transition from one state to another occurs.

### Conditions
Define logic to determine if a transition is allowed. Examples include input matches, timers, or random probabilities.

---

## Using the Plugin

### Creating a Combo Graph
1. Right-click in the `Content Browser` and create a new `AComboGraph`.
2. Double-click to open the graph editor.

### Adding Nodes and Transitions
1. Drag and drop a `Start Node` to begin your combo.
2. Add `Combo Nodes` to represent steps in the sequence.
3. Connect nodes using edges by dragging from one node to another.

### Defining Transition Conditions
1. Select an edge (transition).
2. Add conditions (e.g., input checks, cooldown timers, random chance) in the `Details` panel.
3. Use built-in condition types or create custom ones by extending `UAComboCondition`.

### Using Anim Montages and Notifies
To integrate animations into your combo logic:
1. Assign an **Anim Montage** to each `Combo Node` in the `Details` panel.
   - Ensure that the montage corresponds to the desired animation for the combo step.
2. Add **Anim Notifies** within the montage timeline to trigger combo-related events.
   - Example: Use `ComboWindowStart` and `ComboWindowEnd` notifies to mark when the next input can be accepted.
3. Use the **AComboComponent** to manage montage playback and listen for animation-related events:
   - The `PlayMontage_Implementation` method ensures the assigned montage is played when a combo node becomes active.
   - Implement event binding with `OnMontageEnded` and `OnMontageStarted` in your character's `AnimInstance` to handle combo state updates.
4. Leverage `Anim Notifies` to trigger transitions dynamically by calling `StartTransitionFromNotify` from the `AComboComponent`.

### Configuring AComboComponent
The **AComboComponent** is the core runtime system that manages combo execution. Key settings available in `AComboComponent` include:

- **Combo Graph**:
   - Assign the desired `AComboGraph` asset to this component to define the combo logic.

- **Input Buffering**:
   - Configure buffering behavior to handle input timing during gameplay.
   - **`BufferTime`**: The duration (in seconds) that inputs can be buffered before execution.

- **Animation Events**:
   - **`PlayMontage_Implementation`**: Automatically plays the assigned Anim Montage for the current node.
   - **Montage-Driven Transitions**: Set up notifies to call `StartTransitionFromNotify` for seamless chaining.

- **Debug Options**:
   - **`bEnableDebug`**: Toggle this setting to enable detailed logs about combo states and transitions.
   - **`PrintDebugMessage`**: Outputs runtime messages to track the combo system's internal operations.

- **Character Reference**:
   - Ensure the `CharacterOwner` property is correctly assigned to link the combo system to the player or NPC executing it.

To customize behavior, you can extend `AComboComponent` in C++ or Blueprints.

---

## Debugging Tools

- **On-Screen Debug Messages**: Enable debug messages in the graph settings to see real-time information about active nodes and transitions.
- **Log Output**: Use Unreal’s `Output Log` to track detailed debugging information.
- **Breakpoint Support**: Pause and inspect transitions during runtime using breakpoints in the combo graph.
- **Debug Options in `AComboComponent`**:
   - Set `bEnableDebug` to `true` for detailed logs.
   - Use `PrintDebugMessage` to output debug information for combo actions, transitions, and animation events.

---

## Known Limitations

1. **No Multiplayer Support**: The plugin does not handle replication or multiplayer functionality.
2. **Performance**: Large graphs with complex conditions may impact performance on lower-end systems.
3. **Limited Animation Syncing**: Ensure animations are synced manually if necessary.

---

## Best Practices

1. **Modular Design**: Break down large combo sequences into smaller, reusable graphs.
2. **Optimize Conditions**: Avoid overly complex conditions to maintain performance.
3. **Test Frequently**: Use debugging tools to identify issues early in development.
4. **Animation Integration**: Regularly test your anim notifies and montage setup to ensure smooth transitions.

---

## Support

For issues, feature requests, or feedback, contact **VAO Support**:

- **Email**: support@vao.dev
- **Forum**: [VAO Developer Forum](https://vao.dev/forum)
- **Documentation**: Visit the official [AComboGraph Documentation](https://vao.dev/acombograph/docs)

Thank you for using **AComboGraph Plugin**! We’re excited to see what you create!

