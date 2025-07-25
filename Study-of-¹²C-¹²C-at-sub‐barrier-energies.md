## Table of Contents
- [Team Members](#team-members)
- [Objectives](#objectives)
- [Procedure and Results](#procedure-and-results)
- [References](#References)
- [Conclusions](#Conclusions)
---

## Argentina-México-Brasil Astrophysics Research (AMBAR) members:
- Jessica Chaves
- Jorge Gomez
- Araceli Garcia

---

## Objectives
1. Investigate the cross-section (σ) of the ¹²C + ¹²C → ²⁴Mg reaction in the center-of-mass energy range 2–5 MeV.
2. Analyze influence of excited states on the fusion cross-section.
3. Compare the experimental data with theoretical predictions or literature values.

---
## Introduction

The fusion of two nuclei forming a compound nucleus is of paramount importance to the stellar nucleosynthesis and evolution of massive stars. In particular, the 12C+12C reaction, taking place at low energies (∼ 1–3 MeV), has a determining role during the stellar carbon burning phase [1,2].

When a massive star has exhausted its supply of hydrogen and helium, it contracts under gravitational pressure, leading to an increase in temperature. At these elevated temperatures, the ashes of helium burning (i.e., 12C) can ignite and initiate the so-called carbon burning phase. The 12C + 12C fusion reaction is an important route for the production of elements with mass A $\ge$ 20, and it also influences the subsequent nucleosynthesis processes via slow and rapid neutron-capture reactions[3]

For quiescent carbon burning in massive stars, the Gamow window is so low that no experimental data exist in this energy regime. Phenomenological extrapolations or model calculations are, therefore, needed in order to obtain the astrophysical reaction rate of the $^{12}C + ^{12}C$ reaction. 

The $^{12}C + ^{12}C$ system is a symmetric heavy-ion reaction between two spin-zero nuclei, each with six protons and six neutrons. The Coulomb barrier for this system in the center-of-mass frame is approximately 5.8 MeV, which is well above the energies of astrophysical interest. As a result, measurements in the Gamow window are extremely challenging, and theoretical models are essential to extrapolate the reaction rates. The ¹²C nucleus has many excited states, but due to the low kinetic energy available in astrophysical processes, the calculations in this work only consider excitations up to the third excited state.
<div align="center">
  <img src="https://github.com/user-attachments/assets/87d67d23-4de1-4a47-9669-6d0068bd6771" width="300"/>
  <br>
  <sub>Figure 1: Excited states of <sup>12</sup>C used in the calculation.</sub>
</div>

---

## Procedure and Results

### Elastic Scattering
To study the ¹²C + ¹²C → ²⁴Mg reaction, the FRESCO code was implemented [4]. Starting the analysis for the elastic scattering channel (Fig. 1), without including any excited states. This was done to evaluate whether the São Paulo Potential (SPP) [5] provides an adequate description of the real part of the interaction for this system. The real part of the interaction was constructed using the SPP with normalization factors N<sub>r</sub> = 1.0 and N<sub>i</sub> = 0.78 for the imaginary part. These values have been shown to systematically describe several heavy-ion systems across a wide energy range.

After establishing this baseline, we gradually included excited states for both the projectile and the target that as shown in the Figure 1, up to the third excited state. Additional couplings to higher-lying states were not considered due to the low kinetic energy available in the studied energy range.


<div align="center">
  <img width="572" height="459" alt="elastic" src="https://github.com/user-attachments/assets/c085d990-c775-4f3b-8431-2678996a9861" />
  <br>
  <sub>Figure 2: Calculated angular distribution compared with the experimental data from Hamada et al. (2012). The black line corresponds to calculations including only the ground state, while the dashed blue line includes couplings to the excited states shown in Figure 1. Error bars were not available in the EXFOR database.</sub>
</div>

### Fusion Analysis
Initially, a single-channel calculation were performed, including the ground state of both the projectile and the target (Figure 3, dashed green line). This allowed us to establish as a reference of fusion cross-section based solely on the absorption produced by the imaginary potential, without the influence of couplings. In this configuration, the real part of the interaction was given by the São Paulo Potential (SPP) [2], and the imaginary part we by an internal imaginary Wood-Saxon potential (WSP) to account for fusion. We used standard parameters:
V = 50 MeV, r = 1.0 fm, and a = 0.20 fm

Next, we introduced couplings to the first and third excited states of ¹²C (2+ at 4.439 MeV, 0+ at 7.654 and 3− at 9.641 MeV), for both the projectile and the target (Fig. 3, red line). These states were chosen due to their collective nature and known strong coupling in heavy-ion systems. In this coupled-channel configuration, the same real and imaginary potentials were used. The inclusion of channel couplings led to a significant increase in the fusion cross section, as shown by the red curve in the figure. This model partially reproduces the enhancement observed in the experimental data reported by Jiang et al. (2018) [6], particularly at sub-barrier energies. However, the theoretical calculation is still unable to describe the resonance structures present in the data.


<div align="center">
  <img width="792" height="612" alt="fusion" src="https://github.com/user-attachments/assets/8e6805a4-83b3-4d3e-8496-beb64326ae87" />
  <br>
  <sub>Figure 3: Calculated fusion cross section compared with experimental data from Jiang et al. (2018). The dashed green line represents calculations considering only the ground state, while the solid red line includes couplings to the excited states shown in Figure 1 </sub>
</div>



---
## Conclusions
---
Figure 2 shows that the São Paulo Potential (SPP) provides a good description of the shape of the angular distribution. The coupled channel calculations shown a good agreement with the experimental data. Including couplings to excited states does not appear to significantly improve the agreement with the experimental data. Further calculations varying the normalization parameters N<sub>r</sub> and N<sub>i</sub> could lead to a better description of the elastic channel.

The fusion cross section calculated in Figure 3 shows that the inclusion of excited states contributes to the total integrated fusion cross section. Other reaction mechanisms possibly contribute to the total cross section. However, the theoretical calculation is still unable to reproduce the resonance structures observed in the experimental data. Further parameter adjustments and the inclusion of more sophisticated reaction mechanisms may lead to a better description of the data.


## References
[1] C.A. Barnes, S. Trentalange, S.C. Wu, Treatise on Heavy-Ion Science, vol. 6 (Plenum, New York, 1985), p. 3, Nuclear Astrophysics(edited by D. A. Bromley)

[2] M.E. Bennett et al., Mon. Not. R. Astron. Soc. 420, 3047 (2012)

[3] M. E. Bennett et al., in Nuclear Physics in Astrophysics IV,special issue of J. Phys.: Conf. Ser. 202, 012023 (2010).

[4] Thompson, I. J. Coupled reaction channels calculations in nuclear physics. Computer Physics. Reports, v. 7, n. 4, p. 167–212, 1988.

[5] Chamon, L. C. et al. Toward a global description of the nucleus-nucleus interaction. Phys. Rev. C, v. 66, p. 014610, 2002.

[6] Jiang, C. L. et al. Reaction rate for carbon burning in massive stars. PRC 97, 012801, 2018.

[7] R. D. Woods and D. S. Saxon, Diffuse Surface Optical Model for Nucleon-Nuclei Scattering, Phys. Rev. 95, 577, 1954.



***


***
