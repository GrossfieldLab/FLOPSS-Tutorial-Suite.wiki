# Initial regular Molecular Dynamics for seeding

## Production

We use a SLURM cycler script to efficiently schedule our production runs. This cycler
is an adaptation of Leslie's NAMD version found in the directory
`Templates/Cycler/cycle`. Go through the `README` file for Cycler carefully before using it.
An example scenario to test this cycler can be found `Templates/Cycler_Example/`. 


Also, note that the cycler demands renaming of certain files (`.cpt` and `.gro` files from the last equilibration step (6.6), and `.mdp` file) in a specific way. 


`.mdp` file for production run should be modified such that it is compatible with the cycler. Also, here we need separate `.mdp` files for 
298K, 323K, 423K, and 450K. Sample `.mdp` files can be found
`Templates/MDP_templates/`.

Separating pre- and post-production files
into different folders is highly recommended. 
A  script can be used to
automate this task to be executed from
`/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/`. Given below is a script that can do
it for you. This is convenient if you have multiple replicates and systems. 
<b>CAUTION!</b> This is a suggested template and your file tree might be different and therefore might do irreversible things.

Go through this script and understand what it does to your files before executing 
it. Note that the given script here is for the DIPC system and has to be replaced
accordingly for the DIPC system.

<details>
<summary><span style="color:red"><b>copy_script.sh </b></span></summary>

```python3
    #############################################
    #  Usage:                                   #
    #       bash copy_script.sh #REPLICANUMBER# #
    #############################################

    mkdir -p EM_Equilibration
    mv * EM_Equilibration/
    cd EM_Equilibration
    mkdir -p ../Production/{298K,323K,450K}

    cp /scratch/aporutho/LipidPhase/Simulation/Templates/Production/298K/step7_production.mdp ../Production/298K/
    cp /scratch/aporutho/LipidPhase/Simulation/Templates/Production/323K/step7_production.mdp ../Production/323K/
    cp /scratch/aporutho/LipidPhase/Simulation/Templates/Production/450K/step7_production.mdp ../Production/450K/
    cp step7_production.cpt ../Production/298K/
    cp step7_production.cpt ../Production/323K/
    cp step7_production.cpt ../Production/450K/
    cp step7_production.gro ../Production/298K/
    cp step7_production.gro ../Production/323K/
    cp step7_production.gro ../Production/450K/
    cp system.top ../Production/450K/
    cp system.top ../Production/323K/
    cp system.top ../Production/298K/
    cp index.ndx ../Production/298K/
    cp index.ndx ../Production/323K/
    cp index.ndx ../Production/450K/
    cp -r toppar/ ../Production/450K/
    cp -r toppar/ ../Production/323K/
    cp -r toppar/ ../Production/298K/
    cp ref_system_centered.pdb ../Production/450K/
    cp ref_system_centered.pdb ../Production/323K/
    cp ref_system_centered.pdb ../Production/298K/

    cd ../Production/298K/
    mv step7_production.cpt $1"DIPC_0.cpt"
    mv step7_production.mdp $1"DIPC.mdp"
    mv step7_production.gro $1"DIPC.gro"

    cp /scratch/aporutho/LipidPhase/Simulation/Templates/Cycler/cycle* .

    cd ../323K/
    mv step7_production.cpt $1"DIPC_0.cpt"
    mv step7_production.mdp $1"DIPC.mdp"
    mv step7_production.gro $1"DIPC.gro"

    cp /scratch/aporutho/LipidPhase/Simulation/Templates/Cycler/cycle* .

    cd ../450K/
    mv step7_production.cpt $1"DIPC_0.cpt"
    mv step7_production.mdp $1"DIPC.mdp"
    mv step7_production.gro $1"DIPC.gro"

```

</details>

<br>

Example usage for replica 1 : (To be executed from your simulation dir for
replica 1)

```bash
bash copy_script.sh 1
```

This would result in 2 new dir named EM_Equilibration and Production in your
sim dir. All the files necessary for starting the production run for each Temperature are ready inside `Production/` dir. In order to run the cycler and
therefore to start the production NPT run, `cd` into the respective
temperature dir inside the `Production/` dir and execute the following:

```bash
./cycle 1DIPC-1

```