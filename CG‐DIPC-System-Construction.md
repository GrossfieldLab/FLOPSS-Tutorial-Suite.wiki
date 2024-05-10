# System Construction

The FLOPSS pipeline starts with constructing the system in which you are studying the phase separation.

## 1. Model Selection

For the Coarse-Grained tutorial, we will be constructing a ternary lipid bilayer that we investigate, consisting of dipalmitoylphosphatidylcholine (DPPC), dilinoleylphosphatidylcholine (DIPC), and cholesterol (CHOL), at a molar ratio of 0.42:0.28:0.3.

Feel free to check out [[the previous studies on DPPC-DIPC-CHOL system|Previous-studies-on-DPPC‐DIPC‐CHOL-system]].

Here's a visual reference for the lipids being used in the test systems:

<center>

![](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/LipidAACGviz.png)

</center>

|   |Original Work $\dagger$  | Our system $\ddagger$  |
|---|---|---|
|DPPC          |828 (0.42)   |138 (0.42)  | 
|DIPC          |540 (0.28)   |90 (0.28)  |
|CHOL          |576 (0.3)    |96 (0.3)   |
|Water         |12600 CG beads ($\approx$ 26 real water per lipid)   | Need 30 real water per lipid. Since there are 324 lipids $\rightarrow$ 9720 real water $\rightarrow$ 2430 CG beads $\parallel$ |
|Temperature   |Initial 400K (NPT?) for 100 ns with increased coupling. Production at 295K. Berendsen, seperate coupling, $\tau$ = 0.1 ps| Initial NVT-NPT equilibration @ 400 K,  with Berendsen for 100 ns. Production at 298K and 323K with v-rescale, $\tau$ = 1.0 ps|
|Ion           | Nil  | Nil  |
|Time step     | 30 fs. Scaling by a factor of 4| 20 fs   |
|vdW           | Present  | Potential-shift-verlet. Cutoff = 1.1 nm.   |
|Coloumb       | Present  | Reaction field. Cutoff = 1.1 nm  |
|Rel.dielectric constant| 15 (default for normal water)  | 2.5 (Since we are using polarizable water)   |
|Pressure      | Berendsen - Weak coupling @ 1 bar, $\tau$ = 0.5 ps. Semi isotropic scheme ( xy plane and z seperately). Compressibility = 3 $\times$ 10<sup>-4</sup>   | Parrinello-Rahman @ 1 bar. Semi isotropic. $\tau$ = 12. Compressibility = 3 $\times$ 10<sup>-4</sup>  |


$\dagger$ Risselada, H. J. and Marrink, S. J. (2008) ‘The molecular face of lipid
rafts in model membranes’


$\ddagger$ The system parameters were obtained from the `.mdp` file for the production stage which is given by CHARMM GUI after building the system.
These parameters indeed agree with the [MARTINI recommended parameters](http://cgmartini.nl/images/parameters/exampleMDP/martini_v2P.x_new-rf-md.mdp)
for a CG lipid system that uses polarizable water in it. The choice for each
parameter is justified
[here](http://cgmartini.nl/images/parameters/exampleMDP/martini_v2P.x_new-rf-md.mdp).


$\parallel$ 14580 CG water beads correspond to a water layer thickness of
$\approx$ 18.1 A in CHARMM GUI MARTINI Maker.

Note: All parameters being discussed here can be searched in [the GROMACS manual for
`.mdp` parameters](http://manual.gromacs.org/documentation/2018/user-guide/mdp-options.html#mdp).

## 2. Bilayer Construction

Based on the large length scale and time scale of the phase separation event, Coarse-Grained Molecular Dynamics (CG MD) was preferred over All-Atom Molecular Dynamics (AA MD) for this tutorial.

GROMACS MD Engine was chosen due to its historical compatibility with the MARTINI CG Force field, which in turn was originally developed for MD simulation of lipids.

We will be creating a small bilayer patch with 324 total lipids hydrated with water (with a lipid: real water ratio of 1:30).

Here we plan to build the initial symmetric bilayers. The following steps will walk you through how to construct a lipid bilayer patch from scratch using [CHARMMGUI Martini Maker](https://www.charmm-gui.org/?doc=input/martini.bilayer) Tool.

Go to [CHARMM GUI MARTINI Bilayer Maker
site](http://www.charmm-gui.org/?doc=input/martini.bilayer) $\rightarrow$
Choose <b>Membrane Only System</b> $\rightarrow$ Select Martini Models
:<b> martini22p </b> $\rightarrow$ Choose <b>Next Step: Select Lipids</b>. 


![CHARMM GUI Image 1](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI1.PNG)


Choose <b> Heterogeneous Lipid</b> $\rightarrow$ Box type : <b> Rectangular
</b> $\rightarrow$ Fill in the option <b> Length of Z based on: Water
Thickness</b>.


<span style="color:blue"> 

This step assumes that you know how many water beads are required per lipid. Since you should already know the 
total number of lipids in your system by now, multiply it by 30 and divide it by 4 to convert it to the number of CG water beads.

Here, in the example case of DPPC-DIPC-CHOL system, we have 324 lipids. To have 30 water per lipid, We need 9720 real water. This implies 2430 CG water beads.

Now we have the number of CG water beads but how do we convert it into water thickness? Unfortunately at the time of this tutorial writeup, there's no direct way of doing it.

Thus we can use a trial and error approach. Plug in a random thickness (In this case, 18.1 $\AA$) and proceed till the end where we see how many water molecules it accounted for to reach that thickness.
Came back here and input a sensible thickness with new info.

Two things to remember: First, even if you overshot the required CG bead number by a little, it is no big deal as you can later remove them. Having said that, please don't plan to delete 100s of Water beads afterward. But you should NEVER go below the required number of water beads since adding water beads is relatively hard.
Second, this trial-and-error method can be a little tedious. 


</span>


Choose <b> Numbers of lipid components</b> for the basis for length of XY.
Set the default XY Dimension Ratio to <b>1</b>


![CHARMM GUI Image 2](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI2.PNG)


Fill in the # of Lipid on Upper leaflet and Lower leaflet ( by halving the
total number of lipids that you estimated for your system). 

Once you do that,
Click on <b> Show the system info</b>. Verify this info $\rightarrow$ Choose
<b>Next Step: Determine the System Size</b>.
    

![CHARMM GUI Image 3](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI3.PNG)


In the step 3 window that pops out, double-check the Determined System
Size</b> to make sure you are making the system you intended. In System
Building Options, Choose <b> Replacement method</b> and tick <b> check the lipid
ring</b>. In Component Building Options, choose as your system demands. Click
<b>Next Step: Build Components</b>.


<span style="color:green">

For the scope of this tutorial DPPC-DIPC-CHOL system, NO ions were included in this tutorial.

However, [Adding ions is highly encouraged for membrane systems especially if you have asymmetry](https://www.biorxiv.org/content/10.1101/2022.10.18.512672v1.abstract). 

</span>


![CHARMM GUI Image 4](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI4.PNG)


In Step 4.1, Check for the <b>Lipid ring penetration</b>. If No, Proceed to the Next step. If yes, start over (This is highly unlikely). In Step 4.2, There's nothing to be done, just proceed forward.


In Step 5, Once again double check the <b>Determined System Size</b>. <b>Note
that # of water and Ions. If # of Water is less than what you wanted, you have
to start over.</b> <span style="color:blue">As seen here, the expected CG water was 2430
and the obtained CG water was 2441. The # of water beads is slightly over the
expected water, we can always remove them at a later stage.



If this is the case, set the required temperature and proceed to the next step. Also, note down the number of water molecules you have in this system. This info becomes handy when
you want to remove excess water at a later stage.




![CHARMM GUI Image 5](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI5.PNG)


In step 6, you can download the zipped file to continue to the next step. 

To unzip it, execute the following in your command line

```
tar -xvf charmm-gui.tar
```

This zipped file consists of all the `.mdp` files required for energy minimization,
equilibration and production runs. This constitutes our first replica system.


Make sure to copy this into appropriate folder corresponding to the system replica, say `System-Construction/01/`. 

Start over to construct a new replica. For this tutorial, we will be using two replicates. Hence you might need to repeat this process at least twice.

Also, make sure that the numerals accompanying the `charmm-gui-` prefix of the unzipped folder names are different for
different replicas. This is the random seed that's used for placing lipids and the one that will be used to generate velocities in the energy minimization steps.
Hence random seed should be different for different replicas. It is recommended
to check the structure of assembled pdb at this step for each replica to make
sure that our system(s) looks good at least qualitatively.

## Energy Minimization and Equilibration

We will be using GROMACS to run the MD part of the tutorial. Please make sure you have a working GROMACS in your environment. If you are running this in a shared cluster, contact your admin to see if GROMACS is already available or to install GROMACS for you.

`cd` into the replica directory,

First of all, to run in `GROMACS` engine, you need to use the files that you can
find inside,

`/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/`

The files and folders inside `/PATH/TO/YOUR/UNZIPPED/FOLDER/` except `/gromacs` are
meant for NAMD. Assuming you are inside `/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/`, let's
proceed:


0. <b>Action Required</b>: Make sure your replicas are different by `diff`ing their
respective `.top` files.

    <br>

1.  <b>No Action Required</b> : If the system size is relatively large, and if you
create a `.gro` file using gmx `editconf` module, the residue number will be screwed
up creating fatal errors in the subsequent steps.<b> Hence for bigger systems, go with
`.pdb`.</b> This is due to vmd/hex convention, residue numbers greater than 9999 becomes problematic.

    <br>


2. <b>Action Required</b>: Remember that we have extra water molecules than
what we need to meet our criteria of 30 real water per lipid.
To remove water, remove the last n number of water from `.pdb` and make the last
line of topology (`.top`) file in agreement with the updated
number of water. We need to modify the index (`.ndx`) file as well - Remove the
last n (water) atom numbers that were already removed in `.pdb` files.


    <br>


3. <b>Action Required</b> : You can find a `README` file that contains a csh script to
execute energy minimization, equilibration and production (CHARMM GUI provides files for all these steps).
If you are running in a bash SLURM environment and not a csh one we need to convert
this into bash. This has been done and can be found below converted to  SLURM job script.

    <details>
    <summary><span style="color:red"><b>SLURM Job script</b></span></summary>

    ```bash

    #! /bin/bash
    #SBATCH -p gpu --gres=gpu:1 
    #SBATCH -t 48:00:00
    #SBATCH -N 1
    #SBATCH -c 8
    #SBATCH -J 1_0_DIPC
    #SBATCH -o 1_0_DIPC.out
    #SBATCH -e 1_0_DIPC.err

    # Load gromacs in the slurm
    # If you are running locally, export the gromacs
    module load gromacs/2020.3/b2

    # Minimization
    export $GMX_MAXCONSTRWARN=-1
    # step6.0 - soft-core minimization
    gmx grompp -f step6.0_minimization.mdp -o step6.0_minimization.tpr -c system.pdb -r system.pdb -p system.top -n index.ndx
    gmx mdrun -nt 8 -deffnm step6.0_minimization

    # step6.1
    gmx grompp -f step6.1_minimization.mdp -o step6.1_minimization.tpr -c step6.0_minimization.gro -r system.pdb -p system.top -n index.ndx
    gmx mdrun -nt 8 -deffnm step6.1_minimization

    unset GMX_MAXCONSTRWARN

    # Equilibration
    cnt=2
    cntmax=6

    while ((${cnt} <= ${cntmax}))
    do
        pcnt=$((cnt-1))
        if (($cnt == 2))
        then
            gmx grompp -f step6.${cnt}_equilibration.mdp -o step6.${cnt}_equilibration.tpr -c step6.${pcnt}_minimization.gro -r system.pdb -p system.top -n index.ndx
        else
            gmx grompp -f step6.${cnt}_equilibration.mdp -o step6.${cnt}_equilibration.tpr -c step6.${pcnt}_equilibration.gro -r system.pdb -p system.top -n index.ndx
        fi
        gmx mdrun -nt 8 -deffnm step6.${cnt}_equilibration
        cnt=$((cnt+1))
    done

    # Production
    gmx grompp -f step7_production.mdp -o step7_production.tpr -c step6.6_equilibration.gro -r system.pdb -p system.top -n index.ndx
    gmx mdrun -nt 8 -deffnm step7_production -cpt 60

    ```

    </details>


    <br>


4. <b>Optional</b>  : If you renamed any files, make sure you edit them in the job script
(job script is basically same for every systems. Hence do remember to
change `JOB_ID` once you copy them across the replca folders). 

    ```{Warning}
    In the bash SLURM job script given above, I have renamed the default `.pdb` name
    to `system.pdb` and therefore will be different from the `README` version that you
    get from CHARMM-GUI. This renaming was done to not screw up the original `.pdb`
    by mistake while editing it.
    ```

5. <b>Optional</b> : In the both `.mdp` files corresponding to energy
minimization, increase the number of steps for minimization since system won't
go below 10 KJ mol<sup>-1</sup> nm<sup>-1</sup> within 5000 steps. Here, I went
with 20000 steps. If there's still no improvement, let the equilibration takes care of of it. 


    <br>


6. <b>Action Required</b>: Go to
`/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/toppar/`. Change the `itp` files: Since
we need most recent particle definition (found
[here](http://cgmartini.nl/index.php/force-field-parameters/particle-definitions)) 
and lipid force field parameters (found
[here](http://cgmartini.nl/index.php/force-field-parameters/lipids)),
download the most recent versions of these `.itp` files into this folder. 
We need to download `.itp` files for DPPC, DIPC, DAPC, and CHOL and place them
appropriately in `\toppar` folders of each test replica  systems.
Remove any conflicting versions of force filed files that's given by CHARMM
GUI after step 7. Now, go back to `/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/` and change the
relevant header lines in `.top` file to include the necessary `.itp` files and 
remove the unncessary header lines.


    ```{Warning}
    In our case, the following files were replaced with recent versions in
    `/toppar`;

    martini_v2.2P.itp  <b>$\rightarrow$</b>  martini_v2.3P.itp

    martini_v2.0_lipids_all_201506.itp <b>$\rightarrow$</b>  martini_v2.0_CHOL_02.itp,
    martini_v2.0_DPPC_01.itp, martini_v2.0_DIPC_01.itp, martini_v2.0_DAPC_02.itp

    Similarly, the corresponding lines in `.top` file was updated
    ```

7. <b>Action Required</b>: Note that the .mdp files created by
   CHARMM-GUI from step 6.0 to 6.6 will likely to have some constraint
   definitions in their very first line. Take a note of these definitions and
   find out what it means from offcial GROMMACS manual. If some `define` option
   is present in `.mdp` files except the  default ones such as `-DFLEXIBLE` or
   `-DPOSRES`, look for them in the `.itp` files that CHARMM-GUI gives you by
   default and in the ones you replaced in the last step, It's higly likely
   that you won't find some of the definitions to be in the current
   version. Now, `diff` the old and current `.itp` files to see relevant changes
   between them. If the changes are none or subtle, add the definitions from
   old `.itp` files to new `.itp` files to avoid potential error. The key part here
   is that <b> you have to know what these definitions are doing and how it's
   implemented in the .itp files.</b>


    <br>


    In our case, there is no difference between the CHARMM-GUI lipid `.itp`
    files and  the current versions of lipid files that we replaced. Therefore
    I copied the definition, `BILAYER_LIPIDHEAD_FC` into the
    current version of lipid `.itp` files, that we plan to use, from the old CHARMM-GUI
    default `.itp` files;


    <br>


    The definition will look like as given below. In order to understand what this
    syntax means and to implement it without errors, please refer [here](http://www.gromacs.org/Documentation_of_outdated_versions/How-tos/Position_Restraints). Most important takeaway is
    that "position restraint sections must be
    physically located in the `[ moleculetype ]` that is to be restrained in
    each lipid `.itp`file ( or within their corresponding sections in the `.top` file). You
    cannot have a global position restraints section in your `.top` file". This
    makes sense as it allows us to position restrain each type seperately.

    ```
    #ifdef BILAYER_LIPIDHEAD_FC
        [ position_restraints ]
        ;to fix Z postion of head grop in bilayer simulation
          1     1.0      0.0      0.0     BILAYER_LIPIDHEAD_FC
    #endif

    ```


    <br>


    A few more comments on this :

    1. You might notice that atomic index column (the first one) corresponds to
       1 in CHOL and 2 in PCs. This implies the position restrain is applied to
         the very first bead for CHOL as described under `[ molecular type ]`
         while for the second bead for PCs.

    2. At this point, you should start worry about how the hell GROMACS know
       about where to do the for position restraining. If you are calm, this
       is because you already know about reference file and -r flag in the
       `grompp` module and know how it works, If not read a bit about them as
       this is a non trivial thing to understand. Most imortant take away is
       that when you restrain a bead corresponding to the atomic index you gave
       in the definition, GROMACS look for the reference file and position
       restrain to those coordinates. Say, if you want to position restrain to
       the z plane as we have done it here, GROMACS looks at the z coordinate of the
       first bead of CHOL in the -r file and restrain first bead to that point.
       Thus, if you want a bilayer where the first bead of the CHOL to be
       aligned in the z=0 plane. You have to replace the z coordinate of the
       first bead of CHOL to 0 in the refernce file. Thus the reference file
       can be really unphysical and this is the non trivial part. If you are
       still confused, I will discuss about a toy system that I created to
       understand how flat bottom restraint works later at some point where
       I did a lot of unphysical restraining.

       In our case, here we want the lipids to be restrained to x-y plane with
       respect to z coordinates in the starting structure. This way we make
       sure that we have a intact bilayer that does not undulate during
       equilibration but are free to move with in the bilayer.

    3. You might have noticed that the field corresponding to force constant
       component in z direction (fcz or k<sub>z</sub>) is not numerical but
       some variable `BILAYER_LIPIDHEAD_FC`. This is for slowly relaxing the
       restrain over equilibration steps 6.2 to 6.6. You can notice this if you
       have looked at the first line of each equilibration `.mdp` files


    <br>


8. <b>No Action Required</b>  : You don't have to make sure that you have made
the velocity generation, in `.mdp` files, random by pulgging in -1.
Since CHARMM GUI do the random seed anyways.
That's why when you unzip CHARMM GUI zip file, you have a different folder name for
different replica systems. Random seed used for v generation is same as this
number in folder name.


    <br>


9. <b>Action Required</b>: You might need to add following extra lines to the `.mdp` files for the  equilibration and production stages (6.2..6.6, 7) :

    ```
    ; OPTIONS FOR BONDS
    ; Highest order in the expansion of the constraint coupling matrix
    lincs-order              = 8
    ```

    This is based on the recommendation from this
    [article](https://arxiv.org/abs/2009.07767). Here they discuss how you get
    artificial phase seperation if you don't use proper `mdp` settings. Thus,
    we become conservative with short time step (20 fs), higher accuracy
    lincs.

    Here's a tip, once you did this change for a set of `.mdp` files for one
    replica, you can simply copy-paste them to other replicas. Since every equilibration `.mdp` are
    similar to their respective counterpart across replicas and two test
    systems, if you make one set of `step6.{2..6}* files`,
    then you can copy them easily. This means only EM .mdps are different : This is becasue 
    the random seeds are not similar(duh!)

        
    <br>


10. <b>Action Required</b>: We need to update the `step7_production.mdp` file a bit further. We need to make reporting time step to be 1 ns and total simulation time to be 100 ns.
    
    ```bash
    integrator               = md
    tinit                    = 0.0
    dt                       = 0.020
    nsteps                   = 5000000

    nstxout                  = 50000
    nstvout                  = 50000
    nstfout                  = 50000
    nstlog                   = 50000
    nstenergy                = 50000
    nstxout-compressed       = 50000
    ```

        
    <br>


If you do not want to have full precision traj files with position, velocity
and force info, then I would highly recommend to have `nstxout`, `nstvout`, `nstfout`
to be zero. This prevents the `.trr` file from being created and saves a lot of space.
This is evident when you move to production stage of simulation. In most cases,
we need only `.xtc` file, which is the compressed version.

Also make sure that you have the right temperature set inside `.mdp` files from
step 6.0 to 7. In our case, it is 400K. You don't have to worry about it if you
mentioned the right temperature at the last stage in CHARMM-GUI bilayer
preparation in the [last section](#step5), since this is automatically set up by
CHARMM-GUI for you.

Once these measures are taken, we can execute the job script. Thus, after energy
minimization, and initial system equilibration, the system is made to run for 100 ns.  To mix
the lipids thouroughly this is done at 400K. Later, at production stage we plan
to  fork each replica into two sytems that run at 298K, 323K, 423K and 450K respectively.
Thus we will have 4 replicas each running at 4 different temperature, each for
2 lipid systems (DIPC/DAPC). Thus we have 4 x 4 x 2 = 32 systems running. 

Note that we still have not entered the production stage yet. We need to
visually verify that the bilayer system looks good at this stage. What we are
looking for is undulations (bilayer wiggling a lot inside the box like a wave)
since this is not good for our analysis where you need to define sensible reference
points. You can use the follwing script to visualize the system.


<br>


<details>
<summary><span style="color:red"><b>visual.sh</b></span></summary>

```bash

##########################################################################
#                                                                        #
#  Usage                                                                 # 
#  -----                                                                 # 
#  bash visual.sh <filename>.tpr outputfilename <filename>.xtc           #
#                                                                        # 
##########################################################################

# Activate the LOOS conda env
conda activate loos

# Create a .psf file so that subsetter can use it as model
gmx dump -s $1 | gmxdump2pdb.pl --constraints --vsites $2

# Center the system w.r.t membrane and reimage the system
subsetter -C 'resname =~ "PC" || resname == "CHOL"' --reimage=extreme fixed_$2 $2.psf $3 
```

</details>


<br>


```bash
# To create .psf model file  and post processed  .dcd traj file 
bash visual.sh step7_production.tpr S7 step7_production.xtc

# To view in VMD console
vmd S7.psf fixed_S7.dcd






