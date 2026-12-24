# Contributing

Farabi Labs is run by one person, the founder. Contributions are welcome, but review can be slow and some proposals will be declined for lack of time. This guide applies to every repository in the organization that does not have its own.

By taking part you agree to follow the [Code of Conduct](https://github.com/farabi-labs/.github/blob/main/CODE_OF_CONDUCT.md).

## Ways to contribute

- **Research.** [Propose an architectural hypothesis](https://github.com/farabi-labs/.github/blob/main/CONTRIBUTING-RESEARCH.md) or point out a problem in published work.
- **Engineering.** Implement a module, make it run faster or use less memory, fix a bug, or improve tests or documentation. Small fixes can go straight to a pull request. For anything larger, open an issue first.
- **Evaluation.** Independently repeat a published experiment using its [experiment record](https://github.com/farabi-labs/.github/blob/main/EXPERIMENT_TEMPLATE.md). Use the **Reproduction report** form even if the attempt fails.
- **Compute.** Run an agreed experiment on different hardware. Use the **Hardware report** form to describe how the software behaves on your machine.

See the [repository map](https://github.com/farabi-labs/.github/blob/main/REPOSITORIES.md) for where each kind of work belongs.

## Offering compute

To offer machine time, open a blank issue with the hardware, how long it is available and any restrictions. Agree the experiment and budget before running anything. The lab does not pay for or reimburse compute.

Never post passwords, access keys or private machine details in an issue.

## Proposing work

1. Search existing issues.
2. Open an issue with the form that fits, or a blank issue if none does.
3. Wait for a reply before starting work that would be costly to lose. An open issue is not an agreement to accept the result.
4. For an experiment, copy the [experiment template](https://github.com/farabi-labs/.github/blob/main/EXPERIMENT_TEMPLATE.md) and fill in the hypothesis, configuration, budget, baseline and method before running it.

## Pull requests

- Keep each pull request to one change, and link the issue if there is one.
- Say what changed, why, and how you checked it. If you did not test something, say so.
- Say where AI tools were used, as described in [AUTHORSHIP](https://github.com/farabi-labs/.github/blob/main/AUTHORSHIP.md).
- Submit only work you have the right to contribute. Identify third-party code or data and its licence.
- Contributions are accepted under the licence of the repository they are made to.

## How work is reviewed

The founder reviews all contributions at present.

- **Code** is checked for correctness, scope, tests and clarity.
- **Experiments** are checked for a hypothesis written before the run, a fair baseline, enough detail to repeat the work, and conclusions that match the results. A negative result is not a reason for rejection.
- **Reproductions** are checked for differences from the original setup. They are recorded whether or not they agree with it.

A review ends in acceptance, a request for changes, or a decline with a reason. If you disagree, reply in the same thread with new information. The founder makes the final decision, as set out in [GOVERNANCE](https://github.com/farabi-labs/.github/blob/main/GOVERNANCE.md).

The founder's own work currently has no independent reviewer. Comments on it are welcome in public issues.

## Security problems

Do not open a public issue. Follow [SECURITY](https://github.com/farabi-labs/.github/blob/main/SECURITY.md).
