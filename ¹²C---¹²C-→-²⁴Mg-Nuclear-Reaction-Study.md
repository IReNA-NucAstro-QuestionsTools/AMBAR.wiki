## Table of Contents
- [Team Members](#team-members)
- [Objectives](#objectives)
- [Experimental Procedure](#experimental-procedure)
- [Results](#results)

---

## Argentina-México-Brasil Astrophysics Research (AMBAR) members:
- Jessica Chaves
- Jorge Gomez
- Araceli Garcia Flores

---

## Objectives
1. Investigate the cross-section (σ) of the ¹²C + ¹²C → ²⁴Mg reaction in the center-of-mass energy range 1–5 MeV.
2. Analyze influence of excited states on the fusion cross-section.
3. Compare experimental data with theoretical predictions or literature values.

---

## Procedure
***
### Elastic Scattering
To study the ¹²C + ¹²C → ²⁴Mg reaction, we used the FRESCO code [1] to first analyze the elastic scattering channel (Fig. 1), without including any excited states. This was done to evaluate whether the São Paulo Potential (SPP) [2] provides an adequate description of the real part of the interaction for this system.

Next, we introduced an internal imaginary Wood-Saxon potential (WSP)[ref] to account for fusion. We used standard parameters:
V = 50 MeV, r = 1.0 fm, and a = 0.20 fm, while retaining the real part of the SPP.

After establishing this baseline, we gradually included excited states for both the projectile and the target, up to the third excited state. Due to the low cross sections observed for inelastic channels within the studied energy range, we did not consider additional couplings to higher-lying states. In this final stage, we kept the internal WSP and added the imaginary part of the SPP to model surface-level reaction mechanisms, such as inelastic scattering.


<img width="1204" height="930" alt="Captura de tela de 2025-07-24 21-20-38" src="https://github.com/user-attachments/assets/45528c01-19ab-4e2f-ad2a-3d3a4bbe5b1c" />

### Fusion Analysis
Initially, we performed a single-channel calculation including only the ground state of both the projectile and the target (Fig. 2, green line). This allowed us to establish a reference fusion cross-section based solely on the absorption produced by the imaginary potential, without the influence of couplings. In this configuration, the real part of the interaction was given by the São Paulo Potential (SPP) [2], and the imaginary part consisted of a surface-type component, intended to simulate long-range absorptive processes. 

Next, we introduced couplings to the first and third excited states of ¹²C (2+ at 4.439 MeV and 3− at 9.641 MeV), for both the projectile and the target (Fig. 2, red line). These states were chosen due to their collective nature and known strong coupling in heavy-ion systems. In this coupled-channel configuration, the same real and imaginary potentials were used. The inclusion of channel couplings led to a significant increase in the fusion cross section, as shown by the red curve in the figure. This model partially reproduces the enhancement observed in the experimental data reported by Jiang et al. (2018) [4], particularly at sub-barrier energies. However, the theoretical calculation is still unable to describe the resonance structures present in the data.


<img width="792" height="612" alt="fusion" src="https://github.com/user-attachments/assets/23f00046-ed76-4ba3-955d-d49f9573d2f3" />
***


## Repository Structure



## References

[1] Thompson, I. J. Coupled reaction channels calculations in nuclear physics. Computer Physics. Reports, v. 7, n. 4, p. 167–212, abr. 1988.

[2] CHAMON, L. C. et al. Toward a global description of the nucleus-nucleus interaction. Phys. Rev. C, v. 66, p. 014610, 2002.

[3] R. D. Woods and D. S. Saxon, Diffuse Surface Optical Model for Nucleon-Nuclei Scattering, Phys. Rev. 95, 577, 1954.

[4] Jiang, C. L. et al. Reaction rate for carbon burning in massive stars. PRC 97, 012801, 2018.

***


***
