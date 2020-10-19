## Description:
We use at `TechNovus Morocco` Angular, Here is a list of conventions to respect during your development journey.

The conventions listed are inspired by the Angular style guide and our experience with building Angular apps, it may be subject to changes and updates, so please keep an eye on this wiki page, and respect everything written.

### Project & files structure:
1. **One thing per file**: each file should do only one thing (following the single responsibility pattern).
Like if you have an ``addUserLogic`` and ``ListUsersLogic``. They should be in separate files.
This helps with avoiding collision, write readable & maintainable code. 

2.**use core module**: The core module is a module that contains the essential components, pipes, services... For the project to work.
Or some utilities and helpers used across all the project. see also naming core module in [https://github.com/TechNovus-Morocco/workflow/wiki/Front-End#naming-conventions](Naming conventions)


### Component structure 

### Naming conventions
1. **files:** files name should always follow this convention ``file-name.(component|module|pipe|service).(ts|html|css|spec)``
2. **Core, Shared modules directory**: Core and Shared module directory  should always be prefixed by `_` like follow ``_shared``

### Handling state:

### Project structure 