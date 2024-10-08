# Folder Mapper VSCode Extension

Welcome to the official wiki for the Folder Mapper VSCode Extension!

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Features](#features)
4. [Usage](#usage)
5. [Configuration](#configuration)
6. [Ignore Patterns](#ignore-patterns)
7. [AI-Assisted Coding Integration](#ai-assisted-coding-integration)
8. [Depth Limiter](#depth-limiter)
9. [Custom Ignore Presets](#custom-ignore-presets)
10. [Troubleshooting](#troubleshooting)
11. [Contributing](#contributing)
12. [Changelog](#changelog)
13. [License](#license)

## Introduction

Folder Mapper is a Visual Studio Code extension designed to help developers quickly visualize and navigate their project structure. It's particularly useful for those working with AI-assisted coding tools, providing an easy way to map out project hierarchies while allowing for customizable file and directory exclusions.

## Installation

1. Open Visual Studio Code
2. Go to the Extensions view (Ctrl+Shift+X)
3. Search for "Folder Mapper"
4. Click Install
5. Reload Visual Studio Code when prompted

Alternatively, you can install the extension directly from the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=m0n0t0ny.folder-mapper).

## Features

- Generate a visual map of your project structure
- Exclude files and directories using .gitignore-like patterns
- Customizable mapping options
- Integration with VS Code's file explorer
- Support for various programming languages and project types

## Usage

1. Open a project folder in VS Code
2. Access the command palette (Ctrl+Shift+P)
3. Type "Folder Mapper: Generate Map" and press Enter
4. The extension will generate a map of your project structure
5. Use the generated map to navigate your project easily

## Configuration

You can customize Folder Mapper's behavior through VS Code's settings:

1. Go to File > Preferences > Settings
2. Search for "Folder Mapper"
3. Adjust the settings according to your preferences

Available settings include:
- `folderMapper.maxDepth`: Maximum depth for folder mapping (default: 5)
- `folderMapper.excludePatterns`: Array of glob patterns to exclude from mapping
- `folderMapper.includeHiddenFiles`: Whether to include hidden files in the map (default: false)

## Ignore Patterns

Folder Mapper supports .gitignore-like exclusion patterns. Create a `.foldermapignore` file in your project root to specify exclusion rules. Here are some examples:

```
# Exclude a specific file
ignore_this_file.txt

# Exclude a directory and its contents
node_modules/

# Exclude all files with a specific extension
*.log

# Exclude files that start with a specific prefix
temp_*

# Negate a rule (include a file that would otherwise be excluded)
!important.log

# Exclude files or directories with spaces
"my documents/"

# Exclude a range of files
file[1-3].txt
```

For more information on ignore patterns, refer to the [.gitignore documentation](https://git-scm.com/docs/gitignore).

## Troubleshooting

If you encounter any issues while using Folder Mapper, try these steps:

1. Ensure you have the latest version of the extension installed
2. Reload VS Code (File > Reload Window)
3. Check your `.foldermapignore` file for syntax errors
4. Verify that your VS Code settings are correct

If problems persist, please [open an issue](https://github.com/m0n0t0ny/Folder-Mapper-VSCode-Extension/issues) on our GitHub repository.

## Changelog

### v1.2.31
- Added support for .gitignore-like exclusion patterns
- Improved performance for large projects
- Fixed minor UI bugs

[View full changelog](https://github.com/YourUsername/folder-mapper/blob/main/CHANGELOG.md)

## License

Folder Mapper is released under the MIT License. See the [LICENSE](https://github.com/YourUsername/folder-mapper/blob/main/LICENSE) file for details.

---

For more information or support, visit our [GitHub repository](https://github.com/YourUsername/folder-mapper) or contact us at support@foldermapper.com.

## AI-Assisted Coding Integration

Folder Mapper is designed to enhance the workflow of developers using AI coding assistants. Here's how it can benefit your AI-assisted coding process:

1. **Context Provision**: Quickly generate a project structure that you can share with AI agents, providing them with a clear understanding of your project layout.

2. **Focused Discussions**: Use the map to guide conversations with AI, pointing to specific areas of your project that need attention.

3. **Efficient Navigation**: Rapidly locate files and directories when following AI suggestions, reducing time spent searching for relevant code.

4. **Exclusion of Sensitive Data**: Utilize ignore patterns to exclude sensitive or irrelevant information from your project maps, ensuring that you only share necessary details with AI tools.

5. **Integration with AI Workflows**: Many AI coding assistants can use the generated map as a reference, improving their understanding of your project's architecture and relationships between different components.

## Depth Limiter

The Depth Limiter feature allows you to control the level of detail in your project maps:

1. **Customizable Depth**: Set a maximum depth for folder mapping using the `folderMapper.maxDepth` setting in VS Code preferences.

2. **Performance Optimization**: Limit the depth for large projects to improve mapping speed and reduce resource usage.

3. **Focused Mapping**: Create high-level overviews or detailed deep-dives by adjusting the depth limit as needed.

4. **Dynamic Adjustment**: Change the depth limit on-the-fly for different mapping scenarios without modifying your ignore files.

To use the Depth Limiter:

1. Go to File > Preferences > Settings
2. Search for "Folder Mapper"
3. Find the `folderMapper.maxDepth` setting
4. Set your desired maximum depth (e.g., 3 for a high-level overview, 10 for a detailed map)

## Custom Ignore Presets

Custom Ignore Presets allow you to create and switch between different sets of ignore patterns for various situations and projects:

1. **Create Presets**: Define multiple `.foldermapignore` files for different scenarios (e.g., `.foldermapignore.frontend`, `.foldermapignore.backend`).

2. **Easy Switching**: Use the command palette to quickly switch between presets without manually editing your ignore file.

3. **Project-Specific Presets**: Store presets in your project repository to share with team members or use across different machines.

4. **Global Presets**: Create global presets that can be applied to any project.

To create and use Custom Ignore Presets:

1. Create multiple `.foldermapignore` files with different prefixes (e.g., `minimal.foldermapignore`, `full.foldermapignore`).

2. Use the command palette (Ctrl+Shift+P) and type "Folder Mapper: Select Ignore Preset" to choose a preset.

3. Create global presets by placing `.foldermapignore` files in the Folder Mapper extension directory.

Example preset for a minimal map (`minimal.foldermapignore`):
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

[Sections 10-13 remain unchanged]

---

For more information or support, visit our [GitHub repository](https://github.com/YourUsername/folder-mapper) or contact us at support@foldermapper.com.