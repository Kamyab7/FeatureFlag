# FeatureFlag

## Run in a dev container

Open this repository in VS Code with the Dev Containers extension installed, then run **Dev Containers: Reopen in Container** from the Command Palette. The container uses Go 1.26, installs the Task CLI, and downloads the module dependencies when it is created.

## Common commands

Run these commands from the repository root in the container terminal:

```bash
task          # list available tasks
task run      # run the application
task build    # build to bin/featureflag
task test     # run Go tests
task fmt      # format Go sources
task vet      # run go vet
task tidy     # tidy Go module dependencies
```

For local use outside the Dev Container, install Task using the [official installation instructions](https://taskfile.dev/installation/).

Currently, `task run` prints `Starting server...` and exits; it does not yet start a listening server.