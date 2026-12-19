# suraes project template

A starting point for a [suraes](https://github.com/ilhamelmujib/suraes) program. Press
**Use this template** on GitHub, then set `name` in `suraes.toml` to your program's name
(lowercase letters, digits and `_`); `suraes build` writes `build/<name>`.

The same files come from `suraes new <name>`, which also names the project for you.

```sh
suraes run              # build and run src/main.sur
suraes test             # run the tests in tests/
suraes fmt              # format the code
suraes build --release  # an optimized binary in build/
```

- `src/` holds the modules; `src/main.sur` is the program.
- `tests/` holds the tests: functions marked `@test`.
- `suraes add <package>` adds a dependency to `suraes.toml`.
- `.github/workflows/ci.yml` checks the formatting and runs the tests on GitHub.
