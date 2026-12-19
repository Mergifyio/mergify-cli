# cargo test, go test, PHPUnit and JUnit: `mergify ci test`

**Preview:** it may still change.

`mergify ci test -- <test command>` runs the job's test command as written and
drives the framework from outside: its tests get quarantine, flaky detection,
test retry and Fail First, as a plugin's do, and their results reach Mergify.
There is no dependency to add, no report file and no upload step.

It drives:

- **cargo test**, with Rust's own test harness. cargo-nextest is not driven:
  keep its JUnit upload (`junit.md`). Doctests run as before and are not
  reported.
- **go test**. A subtest counts within its top-level test: a failing subtest
  fails its test, and a retry runs the whole test.
- **PHPUnit 11 or later**, run as `vendor/bin/phpunit`, `php vendor/bin/phpunit`
  or `php artisan test`. PHPUnit 10 and older, and Pest, keep a JUnit upload
  (`junit.md`).
- **JUnit 5.9 or later (Jupiter), on Java 8 or later**, through Maven 3.9 or
  later (`mvn`, `./mvnw`) or Gradle (`gradle`, `./gradlew`), with
  `mergify` 2026.12.21 or later. Only Jupiter's tests are driven: JUnit 4
  tests that JUnit Vintage runs, Spock and Cucumber run as before and are not
  reported, so a job whose tests are all JUnit 4 or TestNG keeps its JUnit
  upload (`junit.md`). A Gradle test task found up to date, or taken from the
  build cache, runs no test, so none of its tests are reported. Read the
  versions from the build (`junit-jupiter` or `junit-bom` in `pom.xml` or the
  Gradle build, Maven's in `.mvn/wrapper/maven-wrapper.properties`): below
  them, keep a JUnit upload.

## Install the CLI in the job

With its install script, which installs `mergify` to `~/.local/bin`: put that
on `PATH`. Its latest release has `mergify ci test`.

```bash
curl -fsSL --retry 8 --retry-max-time 300 --connect-timeout 10 https://github.com/Mergifyio/mergify-cli/releases/latest/download/install.sh | sh
```

On GitHub Actions, in a step of its own before the tests (`shell: bash` on a
Windows runner):

```yaml
- name: Install the Mergify CLI
  run: |
    curl -fsSL --retry 8 --retry-max-time 300 --connect-timeout 10 https://github.com/Mergifyio/mergify-cli/releases/latest/download/install.sh | sh
    echo "$HOME/.local/bin" >> "$GITHUB_PATH"
```

When the tests run in a container, install it there and run `mergify ci test`
inside, with the variables `containers.md` passes through.

## Wrap the test command

Put `mergify ci test --` in front of the command the step runs, and keep its
flags as they are:

```bash
mergify ci test -- cargo test --workspace
mergify ci test -- go test -race ./...
mergify ci test -- vendor/bin/phpunit
mergify ci test -- ./mvnw --batch-mode --fail-at-end test
mergify ci test -- ./gradlew test --continue
```

- **A wrapper** (`make test`, a script) names no framework: add
  `--framework cargo`, `--framework go`, `--framework phpunit` or
  `--framework junit` before `--`. Without it, the command runs as written,
  and the end of the run says Mergify drove none of its tests.
- **Gradle behind a wrapper**: the driver adds an init script to Gradle's
  command line, which only a command whose program is `gradle` or `gradlew`
  gets. A wrapper reaches Maven only, through `MAVEN_ARGS`. As for PHPUnit
  below, replacing the wrapper with the Gradle command it runs is the user's
  call.
- **Maven's own `-Dmaven.test.additionalClasspath`**, on the command line or
  in `MAVEN_ARGS`, replaces the one that reaches the tests: the command runs
  as written, and the run says why.
- **PHPUnit behind a wrapper**: the driver adds arguments to the command, so
  the wrapper must pass them on to PHPUnit, as `php artisan test` does. A
  `make test` or a Composer script that drops them runs as written, even with
  `--framework phpunit`, and the run says to call PHPUnit directly. Replacing
  it with the PHPUnit command it runs changes the job's test command: ask the
  user first, and without their go keep a JUnit upload for that job.
- **One framework a step.** A command that runs two (a `make test` running
  cargo and go) has only the one it names driven. Tell the user: a step per
  framework drives both, and adding one is their call.
- **go's own `-exec`** on the command line replaces Mergify's: the command
  runs as written, and the run says to set it in `GOFLAGS` instead.

The step's exit code is the run's verdict: a failure Mergify quarantines, or
a test that passes on retry, no longer fails it, and a failure outside the
tests (a build error) still does. Add no upload step, no `if:` guard and no
`continue-on-error`.

## Reaching Mergify

As for a plugin (SKILL.md, steps 5 and 8): on GitHub Actions, `id-token: write`
on the job and no `MERGIFY_TOKEN`; elsewhere, `MERGIFY_TOKEN` on the step. It
reports only when `CI` is `true` (Jenkins does not set it) or
`MERGIFY_CI_ENABLE` is. Without a credential (a fork's pull request) it sends
nothing and the step ends as the tests did. Name matrix legs and repeated
steps with `MERGIFY_TEST_JOB_NAME`, as for a plugin.

## Check locally

```bash
MERGIFY_CI_ENABLE=true MERGIFY_CI_DEBUG=true mergify ci test -- <test command>
```

After the framework's own output, the `Mergify Test Engine` section prints a
`MERGIFY SPAN` line per test instead of sending it.
