These are a collection of thoughts about how we might support a POSIX layer in fish, hereafter referred to as 'pfish', and what that support may look like. https://github.com/fish-shell/fish-shell/issues/257 is an example use case.

## Goals

The primary use case of pfish is to enable fish users to take advantage existing shell scripts within fish. This includes both initialization (.bash_profile, etc.), and tools like RVM. Supporting POSIX syntax interactively is a non-goal. This is a simplifying assumption, because it allows us to neglect features like syntax highlighting for POSIX.

Perfect compatibility is also not required. All that is necessary is to support sufficient features to enable the N most common bash scripts. Obscure or deprecated bash constructs that nobody uses can be omitted. On the other hand, extensions to POSIX shells in bash (e.g. `[[`) do need to be supported. This suggests that the target is a subset of bash and/or zsh functionality.

There must be some amount of cross-talk between fish's native layer and POSIX layer. For example, at least some variables defined in the native layer must be available in POSIX, such as $PWD. Likewise event handlers defined in POSIX must be available in the native layer, to support RVM, etc.

It's likely we will want to support invoking pfish functions from native fish, so that bash scripts that expose functions that are designed for interactive use will work. It's less clear whether pfish will need to invoke native fish functions.

## Implementation

As far as possible, we should maintain a unified core. pfish jobs should be represented with the same structure as fish jobs.

Subshells will be a challenge. I hope we can implement them in fish via a background thread, leveraging the "exotic execution model" machinery planned for things like piping between functions.

More to come...