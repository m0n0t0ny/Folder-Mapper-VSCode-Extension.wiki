Custom Ignore Presets allow you to create and switch between different sets of ignore patterns for various situations and projects:

1. **Create Presets**: Define multiple `.foldermapignore` files for different scenarios (e.g., `.foldermapignore.frontend`, `.foldermapignore.backend`).

2. **Easy Switching**: Use the command palette to quickly switch between presets without manually editing your ignore file.

3. **Project-Specific Presets**: Store presets in your project repository to share with team members or use across different machines.

4. **Global Presets**: Create global presets that can be applied to any project.

To create and use Custom Ignore Presets:

1. Create multiple `.foldermapignore` files with different suffixes (e.g., `.foldermapignore.minimal`, `.foldermapignore.full`).

2. Use the command palette (Ctrl+Shift+P) and type "Folder Mapper: Select Ignore Preset" to choose a preset.

3. Create global presets by placing `.foldermapignore` files in the Folder Mapper extension directory.

Example preset for a minimal map (`.foldermapignore.minimal`):
```
node_modules/
*.log
.git/
dist/
build/
```

Example preset for a full map with only sensitive data excluded (`.foldermapignore.full`):
```
.env
**/password*.txt
```

By using Custom Ignore Presets, you can quickly adapt your project mapping to different scenarios, whether you're doing a code review, planning refactoring, or sharing your project structure with an AI assistant.