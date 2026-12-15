1. MD setup

Each system contains a SatP hexamer and one acetate(ACO).

  MD setup/liposome/    DOPC and DOPG
  MD setup/native/      POPE, POPG and PVCL2

Both directories contain the same types of files.

  step5_input.gro                 Solvated system coordinates
  step6.0_minimization.mdp        Parameters for minimization
  step6.[1-6]_equilibration.mdp   Parameters for six equilibration stages
  step6.6_equilibration.gro       Equilibrated coordinates
  step7_production.mdp            Parameters for MD run
  topol.top                       System topology
  index.ndx                       Atom groups for the corresponding system
  toppar/                         Molecular topologies
  posre_ACO.itp                   Acetate position restraints

2. Umbrella sampling

  Umbrella sampling/Parameters                      
  Umbrella sampling/Liposome_window_starts/         
  Umbrella sampling/Native_membrane_window_starts/  

For each system, the same 70 structures serve all five voltage conditions.
This gives 700 umbrella runs in total. Both systems use the files in
Umbrella sampling/Parameters/. Each voltage folder contains npt_pull.mdp
for 500 ps of equilibration and prd_pull.mdp for umbrella production.

3. Structures

Structures/figure1/

  Fig1C.pdb                     Crystal of SatP subunit A
  Fig1D.pdb                     SatP subunit A in liposome
  Fig1E.pdb                     SatP subunit A in native membrane

Structures/figure3/

  L1.pdb                        Liposome state L1
  N1.pdb, N2.pdb, N3.pdb        Native membrane states N1, N2 and N3

