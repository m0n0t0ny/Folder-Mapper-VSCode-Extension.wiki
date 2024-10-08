[Le sezioni precedenti rimangono invariate]

## Depth Limiter

The Depth Limiter feature allows you to control how deep Folder Mapper will go into your project's directory structure when creating a map.
This gives you precise control over the level of detail shown in your project maps.

**Performance Optimization**: For large projects, limiting the depth can significantly speed up the mapping process and reduce memory usage.

**Adjustable Detail Level**: Set exactly how many levels of folders deep you want your map to go. For example:
   - Set to 0: Generate the full map of your project structure
   - Set to 1: Shows only top-level folders and files
   - Set to _n_: Shows folders and files up to _n_ levels deep

Example:
- With depth set to 2:
  ```
  Project/
  ├── src/
  │   ├── components/
  │   └── utils/
  ├── tests/
  └── package.json
  ```

- With depth set to 3:
  ```
  Project/
  ├── src/
  │   ├── components/
  │   │   ├── Header.js
  │   │   └── Footer.js
  │   └── utils/
  │       ├── helpers.js
  │       └── constants.js
  ├── tests/
  │   ├── unit/
  │   └── integration/
  └── package.json
  ```

This feature allows you to tailor the map's detail level to your current needs, whether you're getting a bird's-eye view of your project or diving deep into its structure.