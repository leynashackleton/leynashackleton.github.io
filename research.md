@def title = "Research Interests"

Broadly speaking, I am interested in emergent collective phenomena in strongly correlated quantum systems. A central theme of my research is the interplay between analytical theory and numerical simulation. I am particularly interested in how the universal properties of quantum phases of matter, such as symmetry, topology, and fractionalization, affect our ability to efficiently simulate them.

## Fractionalization and competing orders

One of the more remarkable features of strongly interacting electron systems is that their collective excitations can bear little resemblance to the electrons themselves. For example, excitations can carry fractions of an electron's charge, or carry its spin and charge separately [\cite{polaron}].

Much of my work has focused on developing field-theoretic descriptions of fractionalized phases of matter and their instabilities [\cite{gapless,anisotropic,dirac}]. I am particularly interested in the extent to which seemingly disparate ordered phases can be understood as instabilities of a common fractionalized parent state [\cite{competing,nodal}]. Conversely, understanding these instabilities may allow us to identify fractionalized phases experimentally through the more conventional orders that emerge in their vicinity [\cite{magnetic}].

Systems of interest include frustrated quantum magnets, high-temperature superconductors, and moiré materials. In the latter context, I am particularly interested in the relationship between unconventional superconductivity and fractional quantum anomalous Hall phenomena [\cite{chiral}].

## Many-body physics of anyons

In two dimensions, particles known as anyons can exhibit exchange statistics intermediate between those of bosons and fermions. A surprisingly simple question that has remained unsettled for several decades is what happens when one takes a finite density of such particles and turns off all interactions. Can exchange statistics alone give rise to collective phenomena such as superfluidity?

Together with collaborators, I have developed neural network wavefunctions tailored to studying many-body systems of anyons [\cite{anynet}]. I am interested in understanding the phase diagram of the free anyon gas as a function of exchange statistics, as well as extending these techniques to more realistic models of fractional quantum anomalous Hall systems.

## Simulatability of quantum matter

Quantum phases of matter are classified according to universal properties which have profound consequences for their observable behavior. To what extent do these same properties determine the computational difficulty of simulating a quantum system?

One manifestation of this question is the sign problem in quantum Monte Carlo simulations. I am interested in understanding when a sign problem is intrinsic to a phase of matter [\cite{twisted}], and when it can be circumvented through a judicious choice of representation [\cite{triangular}]. Of particular interest to me are topologically ordered phases and unconventional quantum critical points.

A related question that I am interested in concerns the ability of neural networks to efficiently represent quantum many-body wavefunctions. For example, when comparing the energies of a quantum spin liquid and a magnetically ordered state, to what extent does the choice of neural network architecture systematically favor one phase over the other? Understanding the physical origins of these biases is an important step towards using these methods to resolve outstanding questions in strongly correlated systems.

## References

\biblabel{polaron}{1}[1] **L. Shackleton** and S. Zhang, *Emergent polaronic correlations in doped spin liquids*, [arXiv:2408.02190](https://arxiv.org/abs/2408.02190) (2024).

\biblabel{gapless}{2}[2] **L. Shackleton**, A. Thomson, and S. Sachdev, *Deconfined Criticality and a Gapless $\mathbb{Z}_2$ Spin Liquid in the Square-Lattice Antiferromagnet*, [Phys. Rev. B **104**, 045110 (2021)](https://doi.org/10.1103/PhysRevB.104.045110).

\biblabel{anisotropic}{3}[3] **L. Shackleton** and S. Sachdev, *Anisotropic Deconfined Criticality in Dirac Spin Liquids*, [J. High Energy Phys. **2022**, 141 (2022)](https://doi.org/10.1007/JHEP07(2022)141).

\biblabel{dirac}{4}[4] A. Feuerpfeil, **L. Shackleton**, A. Maity, R. Thomale, S. Sachdev, and Y. Iqbal, *Unifying Dirac Spin Liquids on Square and Shastry-Sutherland Lattices via Fermionic Deconfined Criticality*, [SciPost Phys. **21**, 111 (2026)](https://doi.org/10.21468/SciPostPhys.21.5.111).

\biblabel{competing}{5}[5] M. Christos, Z.-X. Luo, **L. Shackleton**, Y.-H. Zhang, M. S. Scheurer, and S. Sachdev, *A Model of d-Wave Superconductivity, Antiferromagnetism, and Charge Order on the Square Lattice*, [Proc. Natl. Acad. Sci. **120**, e2302701120 (2023)](https://doi.org/10.1073/pnas.2302701120).

\biblabel{nodal}{6}[6] M. Christos, **L. Shackleton**, S. Sachdev, and Z.-X. Luo, *Deconfined quantum criticality of nodal d-wave superconductivity, Néel order, and charge order on the square lattice at half-filling*, [Phys. Rev. Research **6**, 033018 (2024)](https://doi.org/10.1103/PhysRevResearch.6.033018).

\biblabel{magnetic}{7}[7] M. Koike, T. Senthil, and **L. Shackleton**, *Anyon-induced magnetic order: magnetization plateau transitions from chiral spin liquids*, [arXiv:2612.18673](https://arxiv.org/abs/2612.18673) (2026).

\biblabel{chiral}{8}[8] Y. Zhang, **L. Shackleton**, and T. Senthil, *Pathways from a chiral superconductor to a composite Fermi liquid*, [Phys. Rev. B **113**, 144510 (2026)](https://doi.org/10.1103/txjx-s4zx).

\biblabel{anynet}{9}[9] A. Perez Fadon, P. M. Tam, and **L. Shackleton**, *Anyonic Neural Network Wavefunctions*, [arXiv:2610.23815](https://arxiv.org/abs/2610.23815) (2026).

\biblabel{twisted}{10}[10] **L. Shackleton**, *Twisted quantum doubles are sign problem-free*, [Phys. Rev. Lett. **136**, 186503 (2026)](https://doi.org/10.1103/j6h1-hzyz).

\biblabel{triangular}{11}[11] **L. Shackleton** and S. Sachdev, *Sign-problem-free effective models of triangular lattice quantum antiferromagnets*, [Phys. Rev. B **111**, 075101 (2025)](https://doi.org/10.1103/PhysRevB.111.075101).
