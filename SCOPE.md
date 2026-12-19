# What the Lean proofs cover

The supplement proves all three theorems of *Counterexamples to the optimality of Han–Kobayashi coding at every fixed letter length*. The first supplement assumed that the marked construction was admissible and that the short-letter bound held. We prove both results for the channel in the paper.

[Check.lean](formal/Check.lean) prints the three statements and lists the axioms used by eight results. The declaration names start with `Letters.` in Lean. The source files are in [formal/Letters](formal/Letters/).

## Which schemes compete?

A letter of length $n$ lets each sender choose $n$ consecutive inputs jointly. The code can use many letters. In [Channel.lean](formal/Letters/Channel.lean), each sender chooses a joint law for a common label and a vector of inputs. The two senders draw independently. The real numbers $a$ and $b$ multiply the interfering signals at receivers 1 and 2. Thus $a^2=b^2=g$ allows either sign on either link.

A public state determines the length and the two laws. [Averaging.lean](formal/Letters/Averaging.lean) averages the two powers and the eight decoding bounds over states. Each state's weight is its share of channel uses. One rate split must meet all eight averages. The entries of the split are in doubled units. Its rate pair and sum are in ordinary nats per channel use. `Averaging.H` takes the supremum of the sum over the closure of the region.

[ScheduleExact.lean](formal/Letters/ScheduleExact.lean) reduces any such schedule to at most eleven states. It preserves all ten averages exactly. [MACAverage.lean](formal/Letters/MACAverage.lean) uses this reduction to prove the common corner of Lemma 2 with independent private seeds. [MACStochastic.lean](formal/Letters/MACStochastic.lean) proves the converse for stochastic encoders.

[Operational.lean](formal/Letters/Operational.lean) defines capacity through codes. Each message has its own energy bound. The messages are independent and uniform. An error occurs if either decoder makes a mistake.

## When does a longer letter help?

Fix $1/4\le g<1$. For every sufficiently large integer $K$, Theorem 1 holds for every positive integer $d$ with $128d\le K$. Put $P=N^K$ and $Q=N^{K-1}$. As $N$ tends to infinity through the positive integers, the limit inferior of $P(H_N-H_d)$ is strictly positive. The exact bound is in `Channel.quantitative_liminf` in [AllExponents.lean](formal/Letters/AllExponents.lean).

The same file contains `Channel.long_limsup` and `Channel.short_liminf` for Propositions 3 and 6. The first uses the marked directions and two Gaussian phases. The second applies to all input laws under the length limit. In the short-letter proof, Lean uses finite differences of entropy for the shift estimate and two conditionally independent samples for the score estimate. The main formal argument adds Gaussian noise of variance $N^6$ where the paper uses $P^{0.04}$. [PrintedCommon.lean](formal/Letters/PrintedCommon.lean) also proves Lemma 7 and Proposition 6 at the variance in the paper. [WeightedConditional.lean](formal/Letters/WeightedConditional.lean) gives the shift bound of Lemma 5 for mixtures with a common component covariance, specified by a measurable Gaussian noise factor.

Proposition 8 concerns positive powers. The result `Operational.closed_forward` in [Capacity.lean](formal/Letters/Capacity.lean) proves that the capacity region contains the closed HK region at each length. The equality in `Operational.sum_capacity` gives sum capacity as the supremum of the HK sums over all finite lengths. In the same file, `Operational.counterexamples` states the consequence directly. For every fixed length limit there are positive powers at which the best permitted sum is strictly below sum capacity. The powers may depend on the limit.

## How large can the loss be?

In Theorem 9 we fix the gain $g$ and the length limit $d$. The supremum of $C_{\rm sum}(P,Q)-H_d(P,Q)$ over $0\le Q\le P$ has order $1/P$ as $P$ tends to infinity. See `Sharp.sharp` and the explicit two inequalities in `Sharp.two_sided` in [SharpLower.lean](formal/Letters/SharpLower.lean).

The paper chooses $Q=P^{1-1/K}$ for the lower bound. The formal proof takes $N=\lfloor P^{1/K}\rfloor$ and $Q=P/N$. It increases both powers from the integer construction by the same factor. This suffices because the theorem takes a supremum over $Q$. [SharpCapacity.lean](formal/Letters/SharpCapacity.lean) gives the upper bound with two scalar Gaussian phases. It also proves the positive loss from decoding scalar phases separately at equal high powers.

## What changes if we allow a small loss?

In Theorem 10 the length depends only on the tolerance. See `Pilot.uniform` in [UniformChannel.lean](formal/Letters/UniformChannel.lean). The same length works for all real gains, all nonnegative powers and every rate pair in the capacity region. For a tolerance $\epsilon>0$ and target rates $(R_1,R_2)$, the resulting region contains $((R_1-\epsilon)_+,(R_2-\epsilon)_+)$. In [PilotDelivery.lean](formal/Letters/PilotDelivery.lean), `Pilot.oneLetter` uses that exact length and a single state. There is no closure in this definition.

The formal proof repeats the two inputs after choosing their coefficients and correcting their powers. The paper repeats the underlying tuple first. Neither proof gives a numerical length for a given tolerance.

The kernel checks the formal statements. Readers can compare the definitions and the quantifiers above with the paper. Whether one channel at fixed powers defeats every finite length remains open.
