## Coarse-grained MARTINI simulation of a seven amino acid chain (KDDAEAL)
## Materials: CORI, PDB (www.rcsb.org)

* Link shows how to do coarse-grained simulations:
http://cgmartini.nl/index.php/tutorials-general-introduction-gmx5/proteins-gmx5

* Removed a 7 amino acid chain from a protein that was downloaded from rcsb.org 

Edit the file “martinize.py” in atom app by adding parenthesis next to print that was in bold  

* python martinize.py -f 7amino.pdb -o single-ubq.top -x 7amino-CG.pdb -p backbone -ff martini22
* Download minimization.mdp from files in link
* Download martini_v2.2.itp from files in link
* mv martini_v2.2.itp martini.itp 
* gmx editconf -f 7amino-CG.pdb -d 1.0 -bt cubic -o 7amino-CG.gro
* gmx grompp -p single-ubq.top -f minimization.mdp -c 7amino-CG.gro -o minimization-vac.tpr
* gmx mdrun -deffnm minimization-vac -v
* Download water.gro
* gmx solvate -cp minimization-vac.gro -cs water.gro -radius 0.21 -o solvated.gro 
* mv maritini.itp martini_v2.2.itp
* Download system.top

in system.top change name Protein_A to Protein

* mv Protein.itp Protein_A.itp
* gmx grompp -p system.top -c solvated.gro -f minimization.mdp -o minimization.tpr

You’re going to get an error but make sure to match the number of coordinates for solvated.gro and system.top and then run this command again

* gmx mdrun -deffnm minimization -v
* Download equilibration.mdp
* gmx grompp -p system.top -c minimization.gro -f equilibration.mdp -o equilibration.tpr
* gmx mdrun -deffnm equilibration -v
* Download dynamic.mdp

Changed nsteps from 3000000 to 30000 to see if it works, if it does, change it back to the bigger number or something else

* gmx grompp -p system.top -c equilibration.gro -f dynamic.mdp -o dynamic.tpr -maxwarn 1
* gmx mdrun -deffnm dynamic -v
* gmx trjconv -f dynamic.xtc -s dynamic.tpr -fit rot+trans -o viz.xtc

Picked 1: Protein

Picked 0: System

* vmd equilibration.gro viz.xtc
* gmx trjconv -f dynamic.xtc -s dynamic.tpr -fit rot+trans -o * * viz.pdb -conect

Picked 1: Protein

Picked 0: System

* vmd viz.pdb

Make sure the VMD settings are:
Style		Color		Selection
VDW		Name		all
VDW		Name		not name W

