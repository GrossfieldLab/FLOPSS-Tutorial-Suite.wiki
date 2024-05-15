# System Construction

The FLOPSS pipeline starts with constructing the system in which you are studying the phase separation.

This section assumes that you have installed packages such as [LOOS](https://github.com/GrossfieldLab/loos/blob/main/INSTALL.md), [VMD](https://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=VMD) and are familiar with the Molecular Dynamics engine [GROMACS](https://www.gromacs.org/). If not, please feel free to do so.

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


Make sure to copy this into the appropriate folder corresponding to the system replica, say `System-Construction/01/`. 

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
create a `.gro` file using gmx `editconf` module, the residue number not parsed right, can create fatal errors in the subsequent steps.<b> Hence for bigger systems, go with
`.pdb`.</b> This is due to the vmd/hex convention, residue numbers greater than 9999 become problematic.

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
(The job script is the same for every system. Hence do remember to
change `JOB_ID` once you copy them across the replica folders). 

    ```{Warning}
    In the bash SLURM job script given above, We have renamed the default `.pdb` name
    to `system.pdb` and therefore will be different from the `README` version that you
    get from CHARMM-GUI. This renaming was done to keep the original `.pdb`
    as a backup.
    ```

5. <b>Optional</b> : In both `.mdp` files corresponding to energy
minimization, increase the number of steps for minimization since system won't
go below 10 KJ mol<sup>-1</sup> nm<sup>-1</sup> within 5000 steps. Here, I went
with 20000 steps. If there's still no improvement, let the equilibration takes care of of it. 


    <br>


6. <b>Action Required</b>: Go to
`/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/toppar/`. Change the `itp` files: Sincewe need the most recent particle definition (found
[here](http://cgmartini.nl/index.php/force-field-parameters/particle-definitions)) 
and lipid force field parameters (found
[here](http://cgmartini.nl/index.php/force-field-parameters/lipids)),
download the most recent versions of these `.itp` files into this folder. 
We need to download `.itp` files for DPPC, DIPC, and CHOL and place them
appropriately in `\toppar` folders of each test replica system.
Remove any conflicting versions of force field files that are given by CHARMM
GUI after step 7. Now, go back to `/PATH/TO/YOUR/UNZIPPED/FOLDER/gromacs/` and change the
relevant header lines in `.top` file to include the necessary `.itp` files and remove the unnecessary header lines.


    ```{Warning}
    In our case, the following files were replaced with recent versions in
    `/toppar`;

    martini_v2.2P.itp  $\rightarrow$  martini_v2.3P.itp

    martini_v2.0_lipids_all_201506.itp $\rightarrow$  martini_v2.0_CHOL_02.itp,
    martini_v2.0_DPPC_01.itp, martini_v2.0_DIPC_01.itp, martini_v2.0_DIPC_02.itp

    Similarly, the corresponding lines in `.top` file was updated
    ```

7. <b>Action Required</b>: Note that the .mdp files created by
CHARMM-GUI from steps 6.0 to 6.6 will likely have some constraint
   definitions in their very first line. Take note of these definitions and
   find out what they mean from the official GROMMACS manual. If some `define` option
   is present in `.mdp` files except the default ones such as `-DFLEXIBLE` or
   `-DPOSRES`, look for them in the `.itp` files that CHARMM-GUI gives you by
   default and in the ones you replaced in the last step, It's highly likely that you won't find some of the definitions to be in the current
   version. Now, `diff` the old and current `.itp` files to see relevant changes
   between them. If the changes are none or subtle, add the definitions from
   old `.itp` files to new `.itp` files to avoid potential errors. The key part here
   is that <b> you have to know what these definitions are doing and how it's
   implemented in the .itp files.</b>


    <br>


    In our case, there is no difference between the CHARMM-GUI lipid `.itp`
    files and the current versions of the lipid files that we replaced. Therefore
    we simply copied the definition, `BILAYER_LIPIDHEAD_FC` into the
    current version of lipid `.itp` files, that we plan to use, from the old CHARMM-GUI
    default `.itp` files;


    <br>


    The definition will look like this as given below. To understand what this
    syntax means and to implement it without errors, please refer [here](http://www.gromacs.org/Documentation_of_outdated_versions/How-tos/Position_Restraints). Most important takeaway is
    that "position restraint sections must be
    physically located in the `[ moleculetype ]` that is to be restrained in
    each lipid `.itp`file ( or within their corresponding sections in the `.top` file). You
    cannot have a global position restraints section in your `.top` file". This
    makes sense as it allows us to position and restrain each type separately.

    ```
    #ifdef BILAYER_LIPIDHEAD_FC
        [ position_restraints ]
        ;to fix Z postion of head grop in bilayer simulation
          1     1.0      0.0      0.0     BILAYER_LIPIDHEAD_FC
    #endif

    ```


    <br>


    A few more comments on this :

    1. You might notice that the atomic index column (the first one) corresponds to
       1 in CHOL and 2 in PCs. This implies the position restrain is applied to
         the very first bead for CHOL as described under `[ molecular type ]`
         while for the second bead for PCs.

    2. Please read more about the reference file and -r flag in the
       `grompp` module and know how it works. The most important takeaway is that when you restrain a bead corresponding to the atomic index you gave
       in the definition, GROMACS looks for the reference file and positions restrain to those coordinates. Say, if you want to position restrain to
       the z plane as we have done here, GROMACS looks at the z coordinate of the
       first bead of CHOL in the -r file and restrains the first bead to that point.
       Thus, if you want a bilayer where the first bead of the CHOL is aligned in the z=0 plane. You have to replace the z coordinate of the
       first bead of CHOL with 0 in the reference file. Thus the reference file
       can be really unphysical and this is the non-trivial part.

       In our case, here we want the lipids to be restrained to the x-y plane with
       respect to z coordinates in the starting structure. This way we make
       sure that we have an intact bilayer that does not undulate during
equilibration but is free to move within the bilayer.

    3. You might have noticed that the field corresponding to the force constant component in the z direction (fcz or k<sub>z</sub>) is not numerical but
       some variable `BILAYER_LIPIDHEAD_FC`. This is for slowly relaxing the
       restrain over equilibration steps 6.2 to 6.6. You can notice this if you
       have looked at the first line of each equilibration `.mdp` files


    <br>


8. <b>No Action Required</b>  : You don't have to make sure that you have made
the velocity generation, in `.mdp` files, random by plugging in -1.
CHARMM GUI does the random seed anyway.
That's why when you unzip the CHARMM GUI zip file, you have a different folder name for
different replica systems. The random seed used for v generation is the same as this
number in the folder name.


    <br>


9. <b>Action Required</b>: You might need to add the following extra lines to the `.mdp` files for the  equilibration and production stages (6.2..6.6, 7) :

    ```
    ; OPTIONS FOR BONDS
    ; Highest order in the expansion of the constraint coupling matrix
    lincs-order              = 8
    ```

    This is based on the recommendation from this
    [article](https://arxiv.org/abs/2009.07767). Here they discuss how you get
artificial phase separation if you don't use proper `mdp` settings. Thus,
    we become conservative with short time steps (20 fs), and higher accuracy lincs.

    Here's a tip, once you did this change for a set of `.mdp` files for one
    replica, you can simply copy-paste them to other replicas. Since every equilibration `.mdp` is similar to its respective counterparts across replicas, if you make one set of `step6.{2..6}* files`,
    then you can copy them easily. This means only EM .mdps are different: This is because the random seeds are not similar.

        
    <br>


10. <b>Action Required</b>: We need to update the `step7_production.mdp` file a bit further. We need to make the reporting time step to be 1 ns and the total simulation time to be 100 ns.
    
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


If you do not want to have full precision trajectory files with position, velocity
and force info, then I would highly recommend having `nstxout`, `nstvout`, `nstfout` be zero. This prevents the `.trr` file from being created and saves a lot of space.
This is evident when you move to the production stage of the simulation. In most cases,
we need only `.xtc` file, which is the compressed version.

Also, make sure that you have the right temperature set inside `.mdp` files from steps 6.0 to 7. In our case, it is 400K. You don't have to worry about it if you
mentioned the right temperature at the last stage in CHARMM-GUI bilayer
preparation in the [last section](#step5), since this is automatically set up by
CHARMM-GUI for you.

Once these measures are taken, we can execute the job script. Thus, after energy
minimization, and initial system equilibration, the system is made to run for 100 ns.  To mix
the lipids thoroughly this is done at 400K. Later, at the production stage, we plan to fork each replica into two systems that run at 298K, 323K, 423K and 450K respectively.
Thus we will have 2 replicas each running at 4 different temperatures. 

Note that we still have not entered the production stage yet. We need to
visually verify that the bilayer system looks good at this stage. What we are
looking for is undulations (bilayer wiggling a lot inside the box like a wave)
since this is not good for our analysis where you need to define sensible reference
points. You can use the following script to visualize the system.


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
```

#### Membrane Restraining Protocol

```{Warning}
You may skip this session if you did not find any membrane undulation and the
bilayer seemed to be intact since the system was small.
```

A typical undulated system would look as follows:

![Undulation Image 1](./Images/CG_DIPC/undulatedMembrane.png)

This is a known behavior in large lipid bilayer systems with large box vectors. Some examples are
given below and a breif discussion about how they dampen it:

![Lin, X. and Gorfe,A. A. (2019)](./Images/CG_DIPC/DAPCundulation.png) ![Ingolfsson H.I et
  al(2014)](./Images/CG_DIPC/PMundulation.png)

<i><center> Figure (a) Lin, X. and Gorfe,A. A. (2019), (b) Ingolfsson H.I et
  al(2014) </center></i>


```{Note}
   
"One glycerol bead ofeach lipid was position-restrained in the z direction
with a weak (300 kJ mol-1 nm-2) quadratic potential. This strategy, also
successfully applied to more complex membranes (Ingólfsson et al., 2014),
allows the use of a box size of smaller height without the risk of direct
interaction between peptides and lipids ofadjacent periodic images in z. In
a reference simulation, we used as an alternative a flat-bottomed potential
restraint of 1000 kJ mol−1 nm−2, confining glycerol moieties to a xy slab of
defined (4 nm) vertical thickness. This potential, available since GROMACS
version 5.0, is harmonic at the slab edges but zero throughout. It therefore
only acts on particles leaving the slab region, allowing the headgroups to
move freely toward the bilayer core and even flip-flop"

$\rightarrow$ Su, J. et al. (2020) ‘Localization Preference of Antimicrobial Peptides on
Liquid-Disordered Membrane Domains’, 8(May), pp. 1–11

"We prevented membrane undulation by adding a small position restraint
(k = 2 kJ mol−1 nm−1) along the z-axis on one glycerol bead of each DPPC
and DAPC molecule in one leaflet; this restraint has little effect on
other membrane properties, as shown by Ingólfsson et al."

$\rightarrow$ Lin, X. and Gorfe, A. A. (2019) ‘Understanding Membrane Domain-Partitioning
Thermodynamics of Transmembrane Domains with Potential of Mean Force
Calculations’, Journal of Physical Chemistry B, 123(5), pp. 1009–1016.

"In all simulations large-scale bilayer undulations were limited using weak
Z-direction position restraint on some of the lipids in the outer leaflet,
mimicking the effect of a cytoskeleton network underpinning real plasma
membranes. We verified that these constraints did not influence our
results"

$\rightarrow$ Ingólfsson, H. I. et al. (2014) ‘Lipid organization of the plasma membrane’,
Journal of the American Chemical Society, 136(41), pp. 14554–14559
```

Now we have two options to restrain the membrane:

+ Position restrain a certain bead of each lipid
+ Apply a flat bottom restrain on the membrane

To get a detailed explanation of how each gets implemented in the GROMACS engine,
refer
[here](http://manual.gromacs.org/documentation/current/reference-manual/functions/restraints.html)

Since our overall objective of this tutorial is to estimate the free energy of the phase separation, we want the least invasive restraint mentioned here. As
position restraining will be directly constraining lipids in the z direction and
there will be z displacements upon phase separation, constraining z coordinate absolutely could affect whether the phase separation happens and how favorable
it is. Thus we plan to use a flat bottom restraint, where the bilayer is free to
move in an x-y slab of a defined z thickness. Quoting Su, J et al (2020)
<i>"This potential, available since GROMACS version 5.0, is harmonic at the slab
edges but zero throughout. It therefore acts on particles leaving the slab region,
allowing the headgroups to move freely toward the bilayer core and even flip-flop"</i>

Note that, the restrain is implemented based on the coordinate(s), in the reference file, of the particular bead defined by the atomic index in the
`DEFINITION` in `.itp` or `.top` file. 

11. <b>Action Required</b>: Modify the last 100 ns NPT run by adding the following line to the top of `step7_production.mdp` file,

    ```bash
    define                   = -DF23POSRES_1000
    ```


    <br>


    This tells GROMACS that, there's a particular definition to be invoked for this
    run and have to look in either `.top` or `.itp` files for this definition.
    This definition will be the one that implements flat-bottom restraint.


    <br>


12. <b>Action Required</b>: Modify the `.itp` files to add the parameters for
    the flat bottom restrain potential well. We are restraining only DPPC &
    DIPC/DAPC and not CHOL. We are confining PO4 beads to a xy slab of a
    defined vertical thickness, with force constant = 1000 KJ
    mol<sup>-1</sup> nm<sup>-2</sup>.


    <br>

    For the DPPC-DIPC-CHOL system, we add the following lines to both DPPC and DIPC
    `.itp` files inside `toppar` dir. In our case, `toppar/martini_v2.0_DPPC_01.itp` and 
    `toppar/martini_v2.0_DIPC_01.itp`.

    ```bash
    #ifdef F23POSRES_1000
        [position_restraints]
        ; i funct g r(nm) k (kJ/mol/nm)
        2 2 5 2.3125 1000
    #endif
    ```


    <br>

    Like what we did in 7<sup>th</sup> step, position restraint sections must be
    physically located in the `[ moleculetype ]` that is to be restrained in
    each lipid `.itp`file ( or within their corresponding sections in the `.top` file).
    You cannot have a global position restraints section in your `.top` file.


    <br>


    If you are wondering what these extra lines even mean, here's a short
    description of the parameters mentioned above,

    ```
    i (atomic index)            = 2 (PO4, second bead inside the  ordered list of beads under [moleculetype]
    func (function type)        = 2 ( 2 means flat bottom restrain, 1 means regular position restrain)
    g (FB potential geometry)   = 5 (The particle is confined in a layer, whose normal is parallel to z-axis.
    r (radius of FB well)       = 2.3125 (Should be in nm. Also note that 2r = thickness of the xy slab) 
    k (force constant)          = 1000 (Force constant determines the steepness of FB well. Should be in KJ/mol/nm)
    ```


    <br>

   If you are wondering how we chose these parameters, please refer to the supplementary section of [our original FLOPSS article](https://doi.org/10.1016/j.bpj.2023.09.012). 


    <br>


13. <b>Action Required</b>: Modify the reference file if required. It should be
    noted that when we define FB restraints such that it creates an xy slab,
    the radius of FB well ( r ) has its center at the z coordinate of the bead with
    given atomic index. But this z coordinate is taken from the reference file
    which is given as an input file into gmx module `grompp` under the flag
    `-r`. If you have a small system that does not undulate much so that lipids do not deviate much from the starting configuration, you can use the starting
    structure as the reference file. This is the reason we first run an unrestrained membrane simulation - to get a feel of the undulation we are
    dealing with. If this is the case, you can use the job script that
    we used earlier in Action #3.


    <br>


    If this is not the case, you have a large system that wiggles too much and
    worst case scenario you have reimaging issues as well while visualizing it.
    The solution is to make use of LOOS and recenter the system to the membrane center, so that we can make the reference z coodinate = z coordinate of the centroid of the new system (which is ~ 0 because you just recentered it). Now
    we know where the membrane center is and that's where we ideally want FB
    well center.


    <br>


    One key thing : Recall that, in the lines we added to `.itp`
    files, there's only a single row of parameters to implement FB potential that acts on an atomic index (2 = PO4). This does not
    mean that it only acts on a single (PO4) bead. FB
    potential acts on every bead with a given atomic index (i.e., all the PO4
    beads in our case, not just one PO4). Thus, if you want to make PO4 beads
    of all the lipids to be confined in a xy planar slab centered at 0, you have to make
    the z coordinate of all the PO4 in the reference file to be zero.
    `refmaker.py` given below does that
    for you. This is hardcoded for xy slabs. If you want a different geometry,
    you can modify this script. All you have to do is to run the modified
version of the earlier job script given below and make sure that the job script
    and the `refmaker.py` are in the same dir as the `.mdp` files.


    <br>


    <details>
    <summary><span style="color:red"><b>EM_EQnvt_EQnpt.sh</b></span></summary>

    ```bash
    #! /bin/bash
    #SBATCH -p gpu --gres=gpu:1 
    #SBATCH -t 48:00:00
    #SBATCH -N 1
    #SBATCH -c 8
    #SBATCH -J 1_0_DIPC
    #SBATCH -o 1_0_DIPC.out
    #SBATCH -e 1_0_DIPC.err

    source ~/.login_init.sh
    source activate loos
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

    ############################################################
    #                 RESTRAINING THE BILAYER                  #
    ############################################################


    ## Creating a psf and pdb file for loos to work with : EQ.pdb, EQ.psf
    gmx dump -s  step6.6_equilibration.tpr | gmxdump2pdb.pl --constraints --vsites EQ

    ## Centering the system to center of bilayer 
    subsetter -C 'resname =~ "PC" || resname == "CHOL"' --reimage=zealous system_centered EQ.psf step6.6_equilibration.xtc

    ## Creating reference pdb from the centered pdb
    python3 refmaker.py system_centered.pdb "PO4" ref_system_centered.pdb

    #############################################################

    # Production
    gmx grompp -f step7_production.mdp -o step7_production.tpr -c step6.6_equilibration.gro -r ref_system_centered.pdb -p system.top -n index.ndx
    gmx mdrun -nt 8 -deffnm step7_production -cpt 60
    ```
    </details>

    <details>
    <summary><span style="color:red"><b>refmaker.py</b></span></summary>

    ```python
    #!/usr/bin/env python3
    """
    15/10/2020
    refmaker.py

    Description:
        Replaces the coordinates of the bead selection with the centroid of input pdb. The new pdb can be used as the
        reference file (-r flag in gmx grompp module) for flat bottom restraint implementation.

    Usage:
        python3 refmaker.py <.pdb file> <str-name of the bead corresponding to i in .itp definition> output

    Example:
        python3 refmaker.py system_centered.pdb "PO4" ref_system_centered.pdb
    """

    import sys
    import loos

    # Creating a LOOS AtomicGroup with pdb
    model = loos.createSystem(sys.argv[1])

    # Find the centroid of the system
    ref = model.centroid()

    # Replace only the z coord of bead with centroid z 
    for i in range(len(model)):
        if model[i].name() == str(sys.argv[2]):
            update = model[i].coords()
            update.set(update[0],update[1],ref[2])
            model[i].coords(update)

    pdbFile = loos.PDB.fromAtomicGroup(model)
    outFile = open(str(sys.argv[3]),"w")
    outFile.write(str(pdbFile))
    outFile.close()
    ```

    </details>


#### Production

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
<b>CAUTION!</b> This is suggested template and your file tree might be different and therefore might do things that are irreversible.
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
</p>