# What the Lean files prove

The PDF contains the proof on paper. This supplement covers parts of the argument. Each file in the list below is in `formal/Letters/`.

## Why longer letters help

The senders choose rates to satisfy eight decoding bounds. In `MarkedRows.lean`, `achievable_rows` constructs a single rate split for all eight bounds. The proof gives the leading constant in Proposition 3. It includes a list decoder and a bound on the information needed to predict a vector of marks. For the latter bound the formal proof compares two product distributions directly.

The list construction must correspond to an admissible channel law. `ListChannel.lean` proves a lower bound at the second receiver for the normalized observation under the specified joint law. A complete treatment of the channel and all the conditional information terms remains open in Lean.

## Why shorter letters lose

`Smoothed.lean` proves the continuity estimate in equation (17) for conditional differential entropy with independent Gaussian noise. `Quantize.lean` and `FiniteLabels.lean` cover finite approximations of the inputs and labels. These parts still need to be assembled for the whole region.

In `RestoreShift.lean`, `from_outputs` starts with two divergence bounds for the channel outputs. It bounds the increase in entropy when a linear image of the weaker signal shifts a finite Gaussian mixture. The formal proof works in coordinates with unit component covariance. It includes the cost of restoring the rare signals that were cut off. It uses finite differences of entropy in place of its derivative. The average over conditioning variables and its use in the full converse remain separate steps.

`TwoObservations.lean`, `Subspace.lean`, `Heated.lean` and `ScoreTest.lean` prove parts of the two-observation and smoothing estimates. The remaining work includes the information derivative for the Gaussian channel and the application of these estimates to all admissible schemes.

## The main theorem

In `Admission.lean`, `gap` combines the two sides **under hypotheses**. In particular, `Admits` asks for the construction in the specified family of laws. `ShortInputs` asks for bounds on its short letters. Lean has yet to discharge these hypotheses for the channel in the paper. Neither the main counterexample nor the operational capacity claims of Theorems 9 and 10 have a complete formal proof here.
