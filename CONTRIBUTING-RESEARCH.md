# Proposing a research hypothesis

Search the issues in [farabi-research](https://github.com/farabi-labs/farabi-research/issues). If the question is new, open an issue there with the **Hypothesis** form before running the experiment.

You can suggest an idea without offering to run it. Say which part, if any, you can do. The founder decides which proposals the lab takes up.

## What to include

- **Claim.** Describe one change to the architecture and make a claim that an experiment could show to be wrong.
- **Prediction.** Say what result you expect and why. Link to earlier work where you can. Give a criterion for deciding what would support the claim and what would count against it.
- **Evaluation.** Name the baseline and explain why it is a fair comparison. Say what you will keep fixed, which inputs you will use, what you will measure and how many runs you plan.
- **Compute.** Estimate the hardware, memory, running time and cost for both the baseline and the proposed change. Say who would provide the compute. Mark any unknowns.

Here is an example of a prediction about memory use.

> Sharing input and output embeddings will reduce peak training memory by at least 5% compared with separate embeddings, with the same vocabulary, batch size, sequence length and optimiser.

A smaller reduction would count against the claim. The measurement alone would say nothing about model quality.

## Experiment records and reports

If you run the experiment, copy the [experiment template](EXPERIMENT_TEMPLATE.md) for the experiment ledger in [farabi-research](https://github.com/farabi-labs/farabi-research). Link the proposal under **Related issue or report** and complete the sections marked "before" before the run.

Record changes to the plan, all results and the steps needed to repeat the run. Link the record from the issue even if the result is negative or inconclusive.

If a technical report (FTR) uses the result, cite the experiment ID and link to the record in the report. In the experiment record, link back to the report by its FTR number.
