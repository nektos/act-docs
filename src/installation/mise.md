# [mise](https://github.com/jdx/mise/) (Linux/macOS/Windows)

If you are a passionate user of mise, then you can use that to install and manage `act`:

No need to declare the plugin, it's already known by mise.

Install/configure act:

```shell
# Show all installable versions
mise ls-remote act

# Install specific version
mise install act@latest

# Set a version globally (on your ~/.tool-versions or .mise.toml file)
mise use -g act@latest

# Now action-validator commands are available
act --help
```
