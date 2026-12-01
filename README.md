# cross-agent-trust-network

> Cross-agent trust network with time-based trust decay and weighted trust scoring.

### What it is

Cross-agent trust network with attestations, decay, and one-hop weighted scoring.

Real, working Python for the Retsumdk ecosystem with an executable test suite.

### The problem

An agent that routes work to other agents has no way to know which of them are
reliable. A leaderboard hosted by a single vendor is not trustworthy, and a raw
success-rate counter never forgets: an agent that failed badly two months ago and has
been solid ever since stays punished forever.

### The approach

Each agent keeps its own opinion of its peers as a set of *attestations*: `issuer`
vouches for `subject` with a rating in `[0, 100]`. Trust is computed locally, per
reader, from three inputs:

1. **A baseline** — what you believe about an agent before anyone vouches for it
   (default `50.0`, so a stranger is neither trusted nor distrusted).
2. **Weighted endorsements** — each attestation is weighted by age, halving every
   `decay_halflife` seconds: `weight = 0.5 ** (age / halflife)`. An agent that has
   been good recently outranks one that was good last quarter.
3. **Evidence that shrinks** — the baseline carries a fixed weight of `1.0`, so as
   endorsements age toward zero the score relaxes back to the baseline instead of
   collapsing or freezing:

```text
score(subject) = (baseline + Σ rating_i · weight_i) / (1 + Σ weight_i)
```

That single formula gives the properties that matter in practice: one fresh
endorsement cannot swing a score to 100, an old endorsement cannot hold one at 100,
and an agent with no endorsements reads as its baseline rather than as an error.

### Getting started

```bash
pip install -r requirements.txt
pytest -q
```

Requires Python 3.9+; the package itself has no dependencies.

### Usage

```python
from trust_network import TrustNetwork

net = TrustNetwork(decay_halflife=30 * 24 * 3600)   # a month
net.set_baseline("planner", 60.0)
net.endorse("researcher", "planner", 90.0)
net.endorse("reviewer", "planner", 70.0)

print(net.score("planner"))
```

```text
73.33
```

Worked by hand: baseline `50.0` is the default, but here it was set to `60.0`; both
endorsements are fresh, so each weight is `1.0`:

```text
(60 + 90·1 + 70·1) / (1 + 1 + 1) = 220 / 3 = 73.33
```

`score` returns `73.33`. After `decay_halflife` seconds both weights are `0.5`:

```text
(50 + 90·0.5 + 70·0.5) / (1 + 0.5 + 0.5) = 130 / 2 = 65.0
```

and after four half-lives the score is back within a point of the baseline.

`issuers(subject)` returns every endorsement with its current weight, strongest
first, which is what a routing decision should read when it wants to know *who* trusts
an agent rather than just how much.

### What this is not

- **Not signed.** Ratings are plain floats in 0.2.0; there is no signature or
  key material here. A transport that needs signed attestations must sign the
  `(issuer, subject, rating, timestamp)` tuple itself and verify it before calling
  `endorse`.
- **Not transitive.** Only direct attestations of a subject are counted. A chain
  (`A` trusts `B`, `B` trusts `C`) does not currently raise `A`'s opinion of `C`; that
  is the next designed step and is deliberately absent rather than half-implemented.
3. **Not a global consensus.** Two agents reading the same endorsements with different
   baselines will disagree, by design: trust is a local judgement, not a shared ledger.

### Files

| File | What it holds |
| --- | --- |
| `trust_network.py` | `TrustNetwork`: endorse, baseline, score, issuers, decay weighting |
| `test_trust_network.py` | executable spec: baseline, endorsement lift, decay, issuer ordering |

## License

[MIT](LICENSE) © Retsumdk
