# Divisor Sum Sprint: Fastest Python

[![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/Unicatsolana/divisor-sum-sprint-e1/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/Unicatsolana/divisor-sum-sprint-e1/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

Entry for the make.fun bounty
[u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3](https://make.fun/c/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3).

![make.fun](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)

`main.py` reads the case from `/input/<id>.in` and writes sigma(X) for
each X to `/output/<id>.out`. It strips small factors with one gcd
against the primorial of the primes up to 1000, checks squares and
cubes exactly, decides primality with deterministic Miller-Rabin bases
for 64-bit integers, catches close-prime products with a few Fermat
steps, then splits hard composites with a packed Brent rho screen,
staged Pollard p-1, and a full packed Brent rho: up to four numbers
share one modulus (their product), so one packed iteration advances
all of them.
