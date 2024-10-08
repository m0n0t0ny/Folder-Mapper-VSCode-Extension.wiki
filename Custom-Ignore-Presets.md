Custom Ignore Presets allow you to create and switch between different sets of ignore patterns for various situations and projects:

### Features

- **Create Presets**: Define multiple `.foldermapignore` files for different scenarios (e.g., `base.foldermapignore`, `Project_1.foldermapignore`).
- **Easy Switching**: Quickly switch between presets without manually editing your ignore file each time.
- **Project-Specific Presets**: Store presets in a dedicated folder for easy access and management.
- **Global Presets**: Create global presets that can be applied to any project.

### Preset Location

By default, ignore presets are stored at `os.homedir/Folder Mapper/Ignore Presets`, which translates to:

Linux:
```
/home/username/Folder Mapper/Ignore Presets
```
Windows:
```
C:\Users\username\Folder Mapper\Ignore Presets
```
macOS:
```
/Users/username/Folder Mapper/Ignore Presets
```

### How to Use Custom Ignore Presets

1. Navigate to the preset location: `os.homedir/Folder Mapper/Ignore Presets`
2. Create or edit `.foldermapignore` files. Name them with different prefixes (e.g., `minimal.foldermapignore`, `full.foldermapignore`) for easy identification and reuse.
3. Before mapping your project, choose a preset from the dropdown window in the Folder Mapper interface.

### Default Preset

By default, Folder Mapper generates a `.foldermapignore` file at: `os.homedir/Folder Mapper/Ignore Presets`

⚠️ **Remember**: Comment or uncomment the patterns you need before using a preset!

### Example Preset

Here's an example preset for a minimal map (`minimal.foldermapignore`):

```
node_modules/
*.log
.git/
dist/
build/
```

By using Custom Ignore Presets, you can quickly adapt your project mapping to different scenarios, whether you're doing a code review, planning refactoring, or sharing your project structure with an AI assistant.