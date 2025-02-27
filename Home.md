# Welcome to the Animation Manager Plugin Wiki!

Here you can learn how to use the Animation Manager Plugin for Unreal Engine. On the right, you can switch between the documentation steps!

If you need more help, message me on [Discord](https://discord.gg/RqjRZpEkux)

---

**Current Version:** 1.0

**Last Update:** February 27, 2025

**Powered by**: Unreal Engine World Subsystem for high performance and scalability.

---

### **Overview**

The Animation Manager Plugin is an innovative tool for Unreal Engine developers, designed to efficiently manage and control animated skeletal meshes within your world using unique identifiers (`FAnimatedMeshID`). Leveraging Unreal Engine’s World Subsystem architecture, the plugin enables dynamic creation, animation playback, and transform manipulation of skeletal meshes, supporting both editor and runtime environments. It is perfect for projects requiring advanced animation systems, such as action, RPG, or simulation games, offering flexible and scalable mesh management with full Blueprint and C++ integration.

The plugin provides a robust framework for creating, animating, and querying animated actors, ensuring high performance and ease of use. It also offers tools to help developers customize animation logic and manage large numbers of animated characters efficiently.

---

### **Features**

- **Unique ID Management**: Utilizes `FAnimatedMeshID` for precise tracking and manipulation of animated meshes, ensuring scalability and uniqueness.
- **Dynamic Mesh Creation**: Spawn animated skeletal mesh actors at any location, optionally attaching them to other actors to follow their transforms (without scale inheritance).
- **Animation Control**: Play, stop, and switch animations with support for looping, using any `UAnimationAsset`.
- **Transform Management**: Set location, full transform (position, rotation, scale), or update mesh positions dynamically via unique IDs.
- **Query and Filtering**: Find, filter, and remove meshes by animation name, asset, or unique ID, enhancing usability and performance.
- **Editor Support**: Animations play in the Unreal Editor, enabling real-time preview and testing with unique ID tracking.
- **Blueprint and C++ Integration**: Fully exposed functions with detailed tooltips and categorized access for both Blueprint and C++ developers.

---

### **Core Functions**

#### Mesh Management:
- **Dynamic Creation**: Create animated skeletal mesh actors with unique IDs at specified locations, optionally attaching them to other actors.
- **Removal**: Remove and destroy specific meshes or all meshes using a particular animation, identified by unique IDs or animation assets.
- **Transform Control**: Adjust mesh location or full transform (position, rotation, scale) using unique IDs for precise positioning.

#### Animation Management:
- **Playback Control**: Play or stop animations on meshes, with optional looping, using unique IDs.
- **Animation Switching**: Set and play new animations or set animations without playback, all managed via unique IDs.

#### Query Functions:
- **Find Meshes**: Retrieve all mesh IDs, or filter by animation name or asset, using unique IDs for tracking.
- **Check Existence**: Verify if meshes with specific animations exist in the world, identified by unique IDs.

---

### **Installation**
1. **Download the Plugin**: Obtain the Animation Manager Plugin from the Unreal Engine Marketplace or NordVader Inc.’s official website.
2. **Enable in Project**: In Unreal Editor, go to `Edit > Plugins`, search for "Animation Manager Plugin," and enable it for your project.
3. **Setup**: Add the plugin to your project’s world subsystem in C++ or Blueprint, and include necessary headers (`#include "AnimationSubsystem.h"` and `#include "AMPTypes.h"`).
4. **Build**: Rebuild your project in Visual Studio or Unreal Build Tool to integrate the plugin.

---

### **Usage Examples**
- **Creating an Animated Mesh**:
  - In Blueprint: Use `Add Animated Mesh` to spawn a skeletal mesh at a location, attach it to another actor, and play an animation with a unique ID.
  - In C++: Call `UAnimationSubsystem::AddAnimatedMesh()` to create and manage animated actors dynamically.
- **Animating in Real-Time**:
  - Use `Play Animation` or `Set And Play Animation` to switch animations on the fly, tracked by `FAnimatedMeshID`.
- **Managing Transforms**:
  - Adjust mesh position or transform using `Set Mesh Location` or `Set Mesh Transform`, ensuring precise control via unique IDs.

---

### **Troubleshooting**
- **Animations Not Playing**: Ensure `UAnimationAsset` is compatible with the skeletal mesh’s skeleton, and check `SetUpdateAnimationInEditor(true)` for editor playback.
- **Mesh Not Attaching**: Verify `AttachToActor` is valid and not pending kill, and enable `SetActorTickEnabled(true)` for transform updates.
- **Compilation Errors**: Ensure all header files (`Engine/World.h`, `GameFramework/Actor.h`, `Components/SkeletalMeshComponent.h`, `Animation/AnimationAsset.h`) are included, and use `TObjectPtr<UAnimationAsset>` or `TWeakObjectPtr<UAnimationAsset>` for `CurrentAnimation` in `FAnimatedMeshInfo`.

---

### **Support**
- **Contact**: For further assistance, join the NordVader Inc. Discord server at [https://discord.gg/gh4Z9cyNQ6](https://discord.gg/gh4Z9cyNQ6) or contact us via the Unreal Engine Marketplace.
- **Updates**: Regular updates, bug fixes, and new features will be released based on user feedback, available on GitHub or the Unreal Marketplace.

---

### **Changelog**
- **Version 1.0** (February 27, 2025):
  - Initial release with full functionality for mesh creation, animation management, and transform control using unique `FAnimatedMeshID` identifiers.
  - Blueprint and C++ integration with detailed documentation, tooltips, and categories.
  - Support for Unreal Engine 5.0 and above.