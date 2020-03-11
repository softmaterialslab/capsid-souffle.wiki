## Capsomere Design

### Hepatits B Virus
Hepatitis B Virus (HBV) readily dimerizes in solution. The atomic-structure of the virus is a truncated prism with a large electronegative spike. 

All-atom cartoon           |  Surface charge density
:-------------------------:|:-------------------------:
![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/dimer3j2v.png)  |  ![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/dimer3j2v_2.png)

HBV is a dimorphic virus which assembles into T=3 and T=4 (90 and 120-unit) icosahedral capsids from this single subunit.

### Rhombic Dodecahedron
On pathway to simulating HBV virus, we modify the angles of the bonding faces to promote smaller capsid assembly. We promote 12-unit rhombic dodecahedron assembly. We use the size and mass of HBV subunits coarse-grained to 41 beads with charge and lennard-jones patterning.

Beads                      |  Edges                    |   Faces                                   
:-------------------------:|:-------------------------:|:-------------------------:
![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/CGT1_1.png)  |  ![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/edges.png)  |  ![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/faces.png) 

Lennarnd-jones attraction pattern:

<img src="https://github.com/softmaterialslab/capsid-souffle/blob/master/images/lj_pattern.png" width="100">


## Expected Output
Default solution parameters with attractive LJ well depth of 1.8 kB T. Simulations run for 15 million steps, or about 1 microsecond.

A phase diagram was generated with over 300 separate simulations. The non-assembly domain consists of monomers and small transient oligomers. Partial-assembly includes monomers, small oligomers, and a small number of capsids (<25% of subunits are in capsids). The assembly domain has a large fraction of capsids (>25%). Some simulations have as many as 56% of subunits in capsids. The malformed domain generally contains capsids (<25%) as well as open and closed structures of incorrect mass and/or geometry. The disordered domain is region of large open structures and malformed structures in a kinetically trapped state.

<img src="https://github.com/softmaterialslab/capsid-souffle/blob/master/images/phase_diagram.png">

Weighted mass-fraction plots between non-assembly, assembly and disordered domains show significant differences between them. Non-assembly has a single sharp peak at 1 cluster size representing monomer. Assembly has several peaks, the largest of which is at a cluster size of 12 representing capsids. Notably it has leading tail at 11. It has been shown that in simulations it is often energetically less-favorable for the final subunit in an assembly to bind. Given the elasticity of this model, it is likely sterically difficult for this final subunit to bind in this system, so assembly is frequently frustrated. Other peaks are either partial-assemblies, capsids with monomer bound to the exterior or malformed structures. In the disordered mass fraction, one large peak at 210 shows a large kinetically trapped structure, in addition to other small peaks representing malformed structures and smaller kinetically trapped structures.

<img src="https://github.com/softmaterialslab/capsid-souffle/blob/master/images/ms.png">

 Pair-correlation functions between the center-of-masses of the subunits tell a similar story. For non-assembly the g(r) quickly goes to 1 without any structural peaks, confirming the liquid-like state of pure monomer. Assembly has peaks at 4, 6.5, and 9.5 denoting capsid structure, and two larger peaks at 12 and 14 that are associated with larger mutant structures. The pair-correlation function for kinetic trapping is similar to that of assembly but with smaller structure peaks and a larger tail. This is indicative of less uniform and larger structures.

<img src="https://github.com/softmaterialslab/capsid-souffle/blob/master/images/cgt1_pcf_2%20(1).png">

