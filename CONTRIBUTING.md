# Contributing

Thanks for taking the time. This guide covers every Aero-by-AI project that does not have its own.

## Where to go

- **Question, idea or result you want to show:** the Discussions tab of the project.
- **Something is broken:** open an issue with the bug form.
- **Small fix (typo, broken link, clear bug):** send the pull request directly.
- **New feature or large change:** open an issue or a discussion first, so nobody spends a weekend on something that will not be merged.

English is best, because more people can read it. Portuguese is welcome too.

## Reporting a bug

Say what you ran, what you expected and what happened. For anything that touches a model, these details usually decide whether the bug can be reproduced:

- the exact model file and its quantization (for example `Q4_K_M`);
- the engine and its version (Demiurge, gufo, llama.cpp);
- system, processor, graphics card, RAM and VRAM;
- the full error text, not a summary of it.

Remove keys, passwords and personal paths from logs before you paste them.

## Sending a pull request

1. Fork the repository and create a branch.
2. Change one thing per pull request.
3. Run the tests, if the project has them. The README says how.
4. Add a test when you fix a bug or add a feature, if the project has tests.
5. Say what you tested and what you did not. "Not tested on a real model" is a fine answer; leaving it out is not.

Keep the style of the file you are editing, and leave out reformatting that has nothing to do with the change.

## Numbers and claims

Many of these projects publish measurements. If your change adds or alters one, include:

- the model, the engine and the machine;
- how many cases you ran;
- what you compared against;
- the command or script that produces the number.

Results that did not work are useful too. Please report them the same way.

## Code from other people

Only send code you wrote or have the right to share. If part of it comes from another project, name the project and its license in the pull request. This matters because most repositories here are MIT, and GPL or AGPL code cannot be copied into them.

You may use AI tools. You are still responsible for what you send: read it, run it and be able to explain it.

## License

By sending a contribution, you agree that it is published under the license of that repository. Check its `LICENSE` file: most projects are MIT, and `live-weights` is AGPL-3.0.

## Reviews

One person maintains these projects, so a reply can take a while. Some contributions will be declined even when the code is good, because they do not fit the project.

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
