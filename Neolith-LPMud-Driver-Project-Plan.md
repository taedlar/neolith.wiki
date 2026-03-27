> The initial commit to the repository was the code from neolith-0.1.2 (latest stable version used in ES2).
> The original code repository is in a local CVS which was lost with the ES2 hardware failure.
> Since git is now industry-standard of source code control, I think it better stay here than in my hard-disks. [#Annihilator](https://github.com/taedlar)

# TODO
- Add CURL efuns
- Add JSON efuns `to_json()`, `from_json()`
- Git integration (to enable git-based mudlib update while MUD running)
- Support Clang on macOS

# DONE
- Integration with CMake
- Fix i18n integration
- Migrate legacy C code to mode recent C standards
- Fix compile warnings
- Organize the source files in a more structured way
- Documentations about LPMud internals
- Unit-tests
- Console Mode for testing automations
- Supports MSVC
- Supports Clang / ClangCL
- Added asynchronous runtime framework to create **worker** threads for various blocking operations.
- Incorporate Boost/OpenSSL/CURL to enable interaction with cloud APIs, LLM, ... etc.
- Refactored DNS resolver. It no longer blocks the main thread.
- Added **dot-call** syntax for AI coding friendly: `ob.environment()` is equivalent to `environment(ob)`. Chaining is ok, for example: `ob.environment().first_inventory()`
  - The dot-call ignores `valid_override` master apply and must be declared with `#pragma allow_dot_call` in `func_spec.c`
