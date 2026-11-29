# cross-agent-trust-network

> Cross-agent trust network with signed attestations, time-based trust decay, and weighted trust scoring.

### What it is

Cross-agent trust network with attestations, decay, and transitive scoring.

Real, working Python for the Retsumdk ecosystem with an executable test suite.

## Getting started

```bash
pip install -r requirements.txt
pytest -q
```

## License

[MIT](LICENSE) © Retsumdk

## Usage

```python
from trust_network import TrustNetwork

net = TrustNetwork(decay_halflife=30.0)     # seconds; inject now= for tests
net.set_baseline("new-agent", 50.0)         # prior for an agent with no history
net.endorse(issuer="agent-a", subject="agent-b", rating=90)

print(net.score("agent-b"))                 # weighted, time-decayed trust
print(net.issuers("agent-b"))               # who vouched, and with what weight
```

## API

- `endorse(issuer, subject, rating)` — a rating in `[0, 100]`; out-of-range values are clamped rather than rejected, and re-endorsing replaces that issuer's earlier rating for the subject
- `set_baseline(agent, value)` — the prior used before anyone has vouched
- `score(subject)` — blends the baseline (fixed weight 1.0) with attestations, each weighted `0.5 ** (age / decay_halflife)`; as endorsements age the score relaxes back toward the baseline instead of holding a peak forever
- `issuers(subject)` — `(issuer, current weight)` pairs behind a score, heaviest first, so a number can be audited

## Behaviour worth knowing

Decay is the point: an endorsement from last month does not count the same as one from today, so a stale reputation cannot carry an agent forever. The clock is injectable (`now=`), which is how the tests check decay without waiting.

## Using it

```python
from trust_network import TrustNetwork

net = TrustNetwork(decay_halflife=30.0)      # seconds; inject now= for deterministic tests
net.endorse(issuer="auditor", subject="worker-a", rating=90)
net.endorse(issuer="peer",    subject="worker-a", rating=70)

print(net.score("worker-a"))     # baseline blended with decay-weighted endorsements
print(net.issuers("worker-a"))   # [(issuer, current_weight), ...] heaviest first
```

## API

| Call | Behaviour |
| --- | --- |
| `TrustNetwork(decay_halflife, now)` | An endorsement's weight halves every `decay_halflife` seconds; `now` is injectable |
| `endorse(issuer, subject, rating)` | Rating is clamped to 0–100; re-endorsing replaces that issuer's earlier attestation and restamps it |
| `set_baseline(agent, value)` | The prior an agent relaxes back toward as its endorsements age (default 50.0) |
| `score(subject)` | `(baseline + Σ rating × weight) / (1 + Σ weight)` — the baseline keeps a fixed weight of 1.0, so a stalled network cannot drift a score on its own |
| `issuers(subject)` | Which agents endorsed the subject, and how much their word still counts |

An agent with no endorsements scores exactly its baseline, and `score()` returns a rounded float so repeated reads are stable.
