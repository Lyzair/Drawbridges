# GitHub Copilot Instructions for Drawbridges Mod (Continued)

## Mod Overview and Purpose

The "Drawbridges (Continued)" mod for RimWorld introduces new drawbridge structures in various sizes to enhance the functionality and flexibility of player base designs. The primary purpose of this mod is to allow players to create versatile pathing solutions for both sea vehicles and ground vehicles, as well as for pawns, by dynamically adjusting bridge states between raised and lowered.

## Key Features and Systems

- **Drawbridge Varieties**: The mod includes drawbridges in three distinct sizes: 2x6, 3x6, and 5x6. This variety ensures compatibility with a range of base designs and environments.

- **Dynamic Pathing**: 
  - When a drawbridge is raised, it allows sea vehicles to pass beneath it.
  - When lowered, it enables ground vehicles and pawns to traverse over it.

- **Utility Integration**: Drawbridges can carry pipelines and power lines, providing additional utility infrastructure capabilities.

- **Future Developments**: Plans to refine resource costs and power use, with opportunities for community contributions, particularly in expanding medieval-themed art assets.

## Coding Patterns and Conventions

- **C# Structure**: 
  - The mod is implemented using two primary C# files.
  - Key operations, such as drawbridge spawning and setup, are encapsulated within the `Drawbridge` class, leveraging object-oriented practices for mod functionality.

- **Class Members**:
  - `Destroy`: Handles destruction of drawbridge elements.
  - `DrawAt`: Manages the visual representation of the drawbridge.
  - `ExposeData`: Facilitates data exposure for serialization.
  - `GetGizmos`: Returns available actions for the player interface.
  - `RecoverTerrain`: Restores terrain upon drawbridge removal.
  - `SpawnBridge`: Logic related to bridge spawning processes.
  - `SpawnSetup`: Initial setup for a drawbridge after spawning.

## XML Integration

- **XML Files**: 
  - Definitions for the buildings and structures have been outlined in XML files, ensuring easy integration with RimWorld's def infrastructure.
  - Includes `Buildings_Structure.xml` for both def and translation template needs.

## Harmony Patching

- **Harmony**: The mod utilizes the Harmony library (brrainz.harmony) to ensure seamless modification of game mechanics without directly altering the base game code. This allows for robust compatibility with other mods and easy updates.

## Suggestions for Copilot

- **Auto-completions for RimWorld API Calls**: Enable Copilot to suggest relevant RimWorld API function calls and modifications based on the methods such as `SpawnSetup` and `ExposeData` used within the mod.

- **Pattern Recognition for Def Management**: Suggest XML patterns for common tasks like defining new structures or adding translation support.

- **Debugging and Error Handling**: Implement suggestions for common debugging tasks, such as checking error logs or validating def structures, to streamline the troubleshooting process.

- **Optimizing Performance**: Provide Copilot suggestions for performance optimizations in C# code, particularly focusing on frequently invoked methods like `DrawAt`.

- **Collaborative Development**: Encourage use of community contributions in areas like artwork by suggesting branch strategies and pull request templates.

By adhering to the outlined patterns and leveraging Copilot's suggestions, development and maintenance of the Drawbridges mod can be efficient and aligned with industry best practices.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

