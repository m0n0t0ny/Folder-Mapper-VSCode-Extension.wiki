# Folder Mapper VSCode Extension

Welcome to the official wiki for the Folder Mapper VSCode Extension!

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Features](#features)
4. [Usage](#usage)
5. [Configuration](#configuration)
6. [Ignore Patterns](#ignore-patterns)
7. [Troubleshooting](#troubleshooting)
8. [Contributing](#contributing)
9. [Changelog](#changelog)
10. [License](#license)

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

If problems persist, please [open an issue](https://github.com/YourUsername/folder-mapper/issues) on our GitHub repository.

## Contributing

We welcome contributions to Folder Mapper! If you'd like to contribute:

1. Fork the repository
2. Create a new branch for your feature or bugfix
3. Make your changes
4. Submit a pull request

Please ensure your code adheres to our coding standards and includes appropriate tests.

## Changelog

### v1.2.31
- Added support for .gitignore-like exclusion patterns
- Improved performance for large projects
- Fixed minor UI bugs

## License

Folder Mapper is released under the MIT License. See the [LICENSE](https://github.com/m0n0t0ny/Folder-Mapper-VSCode-Extension/blob/main/LICENSE) file for details.

---

For more information or support, visit our [GitHub repository](https://github.com/m0n0t0ny/Folder-Mapper-VSCode-Extension) or contact me at [anto.bertu@gmail.com](mailto:anto.bertu@gmail.com).