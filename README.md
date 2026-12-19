# Parametric Pair Bonding - nano-FTIR readout feasibility

Prepared for: Dr. Jun Nishida (IMS Okazaki) - single-molecule nano-FTIR

Specific question: Can nano-FTIR at single-bond scale resolve a tongue-shaped resonance of width ~h/4, or would near-field averaging wash it out?

## Read in this order
1. PPB_CONCEPT_NOTE.md - falsifiable predictions
2. ppb_fig4_quantum.png - squeezing and entropy signatures
3. ppb_fig1_tongue.png - sweep observable
4. parametric_pair_bonding_quantum.py - predicted signatures

## Headline results
- Isotope tongue: pump amplifies H (+0.0275 w0) while D stays stable (-0.0025 w0); band shifts as 1/sqrt(mu).
- Pair conversion: growth 0.0422 (theory 0.045), correlation 0.992, E2/E1 = 1.254 vs Manley-Rowe 1.250.
- Quantum from vacuum: entanglement entropy approx. 0.87 nats on-tongue vs 0.18 off-tongue; squeezing to 0.45 (vacuum = 1.0); n2/n1 = 1.002.

## Run
    pip install numpy scipy matplotlib
    python parametric_pair_bonding_demo.py
    python parametric_pair_bonding_quantum.py

## Full project
Master repository (proposal, validation plan, contacts, outreach drafts): https://github.com/danielosinor123-gif/parametric-pair-bonding

## Honest framing
Gravity does not act in molecules at chemical scales. What transfers from arXiv:2612.28316 is the dynamical architecture: driven pump, mass-dependent band, pair creation, vanishing back-reaction. Parametric vibrational excitation and polariton chemistry are prior art; this is their integration as a bonding mechanism. See the prior-art audit in the master repo proposal.

Seed: Lin, arXiv:2612.28316 (2026). Witness toolbox: Dorlis, Mavromatos & Sarkar, arXiv:2612.28593 (2026).
