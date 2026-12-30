# Installation and runtime prerequisites

## Offline pattern

The bundled Blackbird account-result fixture is normalized using Python's standard library. It does not require Blackbird, platform accounts, usernames, credentials, or network access:

```bash
python examples/pattern.py
python -m unittest discover -s tests -v
```

## Optional Blackbird tool

The README lists Blackbird in historical fleet tooling but does not pin a version or dependency set. Follow the official [Blackbird project](https://github.com/p1ngul1n0/blackbird), select an exact release/commit, review its supported Python version and dependencies, and install in a dedicated isolated environment. Record exact versions before claiming reproducibility.

Live username checks can expose personal account associations and trigger provider defenses. Search only usernames you own or are explicitly authorized to research. Respect site terms, rate limits, and privacy requirements; do not automate access-control bypass or high-volume enumeration. The offline fixture does not verify live platform coverage.

**Status: offline fixture runnable; Blackbird installation and live site checks remain unverified.**
