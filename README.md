# Purchase Price Allocation ASC 805 Model

## What this is
Allocates Rs 850 crore simulated consideration across identifiable assets and liabilities at fair value, with goodwill as the ASC 805 residual. Net identifiable assets are Rs 461.0 crore, so goodwill is Rs 389.0 crore (45.8% of consideration). Identifiable intangibles (customer relationships, developed technology, trade name, non-compete) total Rs 291 crore. A 10% swing in intangible fair value moves goodwill between Rs 367.2 crore and Rs 410.8 crore after deferred tax, showing where valuation judgement concentrates.

## Method
Python analysis on simulated data, labelled simulated throughout. Inputs, allocation/test logic and sensitivities are in the CSV outputs in this folder; the build script and findings.json sit in the parent project folder.

## Limitations
Simulated data only; this models ASC 805/350/360/718 and 409A mechanics for learning and interview discussion. It is not a valuation opinion, not audit evidence, and does not use Capital IQ, Thomson Reuters or live market data.

## How to run
Run the parent build script with Python 3 and numpy; it regenerates the CSV outputs and findings.json deterministically (seed 42).

## Action and impact
Finding: Rs 389 crore goodwill is 45.8% of Rs 850 crore simulated consideration. Action: negotiation guardrail, cap price at Rs 768.3 crore to hold goodwill at 40% of consideration, or cover the Rs 21.8 crore sensitivity swing with earnout/contingent consideration. Impact: Rs 81.7 crore price protection identified before signing. Simulated deal.
