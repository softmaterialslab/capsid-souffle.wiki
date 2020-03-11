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
![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/s6.png)  |  ![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/edges.png)  |  ![](https://github.com/softmaterialslab/capsid-souffle/blob/master/images/faces.png) 

Lennarnd-jones attraction pattern:
<img src="https://github.com/softmaterialslab/capsid-souffle/blob/master/images/lj_pattern.png" width="100">


## Expected Output
Default solution parameters with attractive LJ well depth of 1.8 kB T. Simulations run for 15 million steps, or about 1 microsecond.

Assembly diagram for these conditions:
<img src="https://github.com/softmaterialslab/capsid-souffle/blob/master/images/phase_diagram.png">