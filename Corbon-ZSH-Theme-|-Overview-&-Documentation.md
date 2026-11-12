# Corbon ZSH Theme

Corbon is a lightweight, highly customizable ZSH theme designed to give developers complete control over their terminal prompt.

Built entirely with native ZSH, Corbon focuses on performance, flexibility, and simplicity without requiring external dependencies.

## Overview

Corbon is built around one idea:

> Your prompt should work the way you want.

It provides a configurable prompt system where developers can customize layouts, segments, Git information, colors, symbols, path display, command timing, and more.

## Features

- **Lightweight:** Minimal overhead and fast prompt rendering.
- **Zero External Dependencies:** Built using native ZSH.
- **Git Integration:** Branch information, working-tree status, and ahead/behind indicators.
- **Smart Path Display:** Automatically shortens long directory paths.
- **Python Environment:** Displays active Python virtual environments.
- **Node.js Environment:** Displays Node.js environment information.
- **Command Duration:** Shows execution time for long-running commands.
- **Exit Status:** Displays failed command exit codes.
- **SSH Awareness:** Supports remote host identification.
- **Flexible Layouts:** Supports one-line and two-line prompts.
- **Customizable Segments:** Configure segment order and placement.
- **Custom Colors & Symbols:** Personalize the terminal's appearance.

## Installation

Clone the repository:

~~~sh
git clone https://github.com/spideythedev/corbon-zsh-theme.git ~/.corbon
~~~

Load Corbon in your `.zshrc`:

~~~zsh
source ~/.corbon/corbon.zsh-theme
~~~

Alternatively, load the configuration separately:

~~~zsh
source ~/.corbon/corbon.config.zsh
source ~/.corbon/corbon.zsh-theme
~~~

Restart ZSH:

~~~sh
exec zsh
~~~

## Configuration

Corbon uses native ZSH variables for configuration.

Example configuration:

~~~zsh
CORBON_LAYOUT="two-line"

CORBON_LEFT=(
    context
    path
    git
)

CORBON_RIGHT=(
    python
    node
    duration
    time
)

CORBON_SEPARATOR="  "
CORBON_PROMPT_SYMBOL="❯"
~~~

The segment arrays determine which components appear on each side of the prompt and in what order.

### Available Layouts

| Layout | Description |
|---|---|
| `one-line` | Single-line terminal prompt |
| `two-line` | Two-line terminal prompt (default) |

### Available Segments

~~~text
context
path
git
python
node
duration
time
~~~

## Git Integration

Git information can be configured independently:

~~~zsh
CORBON_GIT_BRANCH=true
CORBON_GIT_STATUS=true
CORBON_GIT_AHEAD_BEHIND=true
~~~

Customize Git status symbols:

~~~zsh
CORBON_GIT_CLEAN_SYMBOL="✓"
CORBON_GIT_DIRTY_SYMBOL="±"
CORBON_GIT_STAGED_SYMBOL="+"
CORBON_GIT_UNTRACKED_SYMBOL="?"
CORBON_GIT_CONFLICT_SYMBOL="!"
~~~

## Path Customization

Enable smart path shortening:

~~~zsh
CORBON_PATH_STYLE="smart"
CORBON_PATH_MAX=4
~~~

For example:

~~~text
~/projects/corbon/src/theme
~~~

Can be displayed as:

~~~text
…/projects/corbon/src/theme
~~~

## Command Duration

Display the execution time of long-running commands:

~~~zsh
CORBON_SHOW_DURATION=true
CORBON_DURATION_THRESHOLD=1
~~~

The threshold is measured in seconds.

## Exit Status

Display the exit code when a command fails:

~~~zsh
CORBON_SHOW_EXIT=true
~~~

Successful commands do not display an exit code.

## Colors

Customize individual prompt components:

~~~zsh
CORBON_COLOR_USER="%F{white}"
CORBON_COLOR_HOST="%F{cyan}"
CORBON_COLOR_PATH="%F{245}"
CORBON_COLOR_GIT="%F{yellow}"
CORBON_COLOR_SUCCESS="%F{green}"
CORBON_COLOR_ERROR="%F{red}"
CORBON_COLOR_MUTED="%F{242}"
CORBON_COLOR_ACCENT="%F{yellow}"
~~~

Corbon does not enforce a fixed color scheme. Developers can customize the palette according to their preferences.

## Symbols

Customize prompt symbols:

~~~zsh
CORBON_PROMPT_SYMBOL="❯"
CORBON_CONTINUATION_SYMBOL="·"
~~~

Git status symbols can also be customized independently.

## SSH Awareness

Control host information display:

~~~zsh
# Show host information only over SSH
CORBON_SHOW_HOST="ssh"

# Always show host information
CORBON_SHOW_HOST=true

# Disable host information
CORBON_SHOW_HOST=false
~~~

## Development

Clone the repository:

~~~sh
git clone https://github.com/spideythedev/corbon-zsh-theme.git
cd corbon-zsh-theme
~~~

Test Corbon directly:

~~~sh
zsh
source ./corbon.zsh-theme
~~~

## Philosophy

Corbon is intentionally small.

It does not require a framework, plugin manager, configuration generator, or collection of external dependencies just to render a shell prompt.

The goal is simple:

**Fast by default. Configurable when you need it. Out of your way when you don't.**

## License

Corbon is distributed under the MIT License.

Copyright © 2026 Fahad Malik.

---

**Repository:** https://github.com/spideythedev/corbon-zsh-theme  
**License:** MIT
