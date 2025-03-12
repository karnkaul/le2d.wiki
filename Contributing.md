## Git

1. All development must happen in short-lived branches that are (auto) deleted after a PR is created and merged
1. Long lived branches:
    1. `main`: stable, goal is to have each commit be release-worthy
    1. `develop`: semi-stable, stuff goes in here before it merges into `main`
    1. `feature/*`: shared branches for collaborative development, gets merged into `develop`
1. Use `<user>/*` naming pattern for short-lived / personal branches

## Code Style

* Variables
    * Local (includes parameters), public member: `snake_case`
    * Non-public member: `m_snake_case`
    * Non-public static: `s_snake_case`
    * Constant expression: `snake_case_v`
* Namespacees: `snake_case`
* Functions: `snake_case()`
* Types: `PascalCase`
* Interfaces: `IPascalCase`
* Concepts: `PascalCaseT`
* Template parameters: `PascalCase` or `PascalCaseT`

Most other stuff is enforced by clang-format.

## Filesystem

* `snake_case` for all filenames (includes directories)
* `*.hpp` / `*.cpp` for C++ header / source files
* Tabs for indents (enforced by editorconfig)
* Trailing newline in text files

## Development

* Install Vulkan SDK and keep Vulkan Configurator (`vkconfig-gui`) open while debugging/running; make sure to turn on Synchronization Validation
    * This loads validation layers and ensures correct Vulkan usage
    * Chances of validation errors are very low, but not zero

![image](https://github.com/user-attachments/assets/787d9ac1-cd6d-4722-be3b-9dfdaad9c262)


