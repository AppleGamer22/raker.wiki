# macOS
Please make sure you follow [Homebrew’s documentation](https://docs.brew.sh/Shell-Completion), which is mirrored below.

## `bash`
To make Homebrew’s completions available in bash, you must source the definitions as part of your shell’s startup. Add the following to your `~/.bash_profile`:

```bash
for COMPLETION in "$(brew --prefix)/etc/bash_completion.d/"*; do
    [[ -r "${COMPLETION}" ]] && source "${COMPLETION}"
done
```

## `zsh`
1. Edit `~/.zshrc` such that `FPATH="$(brew --prefix)/share/zsh/site-functions:${FPATH}"` is called before `autoload -Uz compinit; compinit`
    ```sh
    FPATH="$(brew --prefix)/share/zsh/site-functions:$(brew --prefix)/share/zsh-completions:${FPATH}"
    autoload -Uz compinit; compinit
    ```
1. In my case, the following configuration worked the best, since other tools (such as [`vagrant`](https://github.com/hashicorp/vagrant)) keep the completions in other places:
    ```sh
    FPATH="$(brew --prefix)/share/zsh/site-functions:/usr/local/share/zsh-completions:${FPATH}"
    autoload -Uz compinit; compinit
    ```
1. You may also need to forcibly rebuild `zcompdump`:
    ```sh
    rm -f ~/.zcompdump; compinit
    ```
1. Additionally, if you receive `zsh compinit: insecure directories` warnings when attempting to load these completions, you may need to run this:
    ```sh
    chmod -R go-w "$(brew --prefix)/share"
    ```