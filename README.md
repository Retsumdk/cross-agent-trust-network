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
