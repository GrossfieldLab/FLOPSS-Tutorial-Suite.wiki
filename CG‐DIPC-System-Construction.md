# System Construction

The FLOPSS pipeline starts with constructing the system in which you are studying the phase separation.

## 1. Model Selection

For the Coarse-Grained tutorial, we will be constructing a ternary lipid bilayer that we investigate, consisting of dipalmitoylphosphatidylcholine (DPPC), dilinoleylphosphatidylcholine (DIPC), and cholesterol (CHOL), at a molar ratio of 0.42:0.28:0.3.

Feel free to check out [[the previous studies on DPPC-DIPC-CHOL system|Previous-studies-on-DPPC‐DIPC‐CHOL-system]].

Here's a visual reference for the lipids being used in the test systems:

Atomistic and Coarse-Grained representation of lipids used here

![](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/LipidAACGviz.png)

|   |Original Work $\dagger$  | Our system $\ddagger$  |
|---|---|---|
|DPPC          |828 (0.42)   |828 (0.42)  | 
|DIPC          |540 (0.28)   |540 (0.28)  |
|CHOL          |576 (0.3)    |576 (0.3)   |
|Water         |12600 CG beads ($\approx$ 26 real water per lipid)   | Need 30 real water per lipid. Since there are 1944 lipids $\rightarrow$ 58320 real water $\rightarrow$ 14580 CG beads $\parallel$ |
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

Based on the large length scale and time scale of the phase separation event, Coarse-Grained Molecular Dynamics (CG MD) was preferred over All-Atom Molecular Dynamics (AA MD).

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

This step assumes that you know how many water beads are required per lipid.
Here I took 30 real water per lipid. Since you should already know the 
total number of lipids in your system by now, multiply it by 30 and divide it 
by 4 to convert it to number of CG water beads. Here, in the case of
DPPC-DAPC-CHOL system, I had 1200 lipids. To have 30 water
per lipids, I need 36000 real water. This implies 9000 CG water beads. Okay!
Now we have the number of CG water beads but how do we convert it into water
thickness? I used a trial and error method. Plugged in a random thickness and
proceeded till the end where I got how many water molecules it accounted for.
Came back here and plugged in a sensible thickness with new info. Two things to
remember : First, even if you overshot the required CG bead number by a little, it is
a no big deal, you can later remove them. Being said that, please don't plan
to delete 100s of Water beads afterwards. But you should NEVER go below the 
required number of water beads since adding water beads is a pain.
Second, this trial and error method can be a little tidious. Do not thy abandon hope.


</span>


Choose <b> Numbers of lipid components</b> for the basis for length of XY.
This by default set XY Dimension Ratio to <b>1</b>


![CHARMM GUI Image 2](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI2.PNG)


Fill in the # of Lipid on Upper leaflet and Lower leaflet ( by halving the
total number of lipids that you estimated for your system). Once you do that,
Click on <b> Show the system info</b>. Verify this info $\rightarrow$ Choose
<b>Next Step: Determine the System Size</b>.
    

![CHARMM GUI Image 3](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI3.PNG)


In the step 3 window that pops out, double check the <b>Determined System
Size</b> to make sure you are making the system you intended. In System
Building Options, Choose <b> Replacement method</b> and tick <b> check the lipid
ring</b>. In Component Building Options, choose as your system demands. Click
<b>Next Step: Build Components</b>.


<span style="color:green">

For both of DPPC-DIPC-CHOL and DPPC-DAPC-CHOL systems NO ions were included.

</span>


![CHARMM GUI Image 4](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI4.PNG)


In Step 4.1, Check for the <b>Lipid ring penertration</b>. If No, Proceed to
Next step. If yes, start over (This is highly unlikely). In Step 4.2, There's
nothing to be done, just proceed forward.


In Step 5, Once again double check the <b>Determined System Size</b>. <b>Note
that # of water and Ions. If # of Water is less than what you wanted, you have
to start over.</b> <span style="color:blue">As seen here, expected CG water was 9000
and the obtained CG water is 8433. Thus one has to start over with slightly
increased water thickness.</span> If # of water beads are slighlty over the
expected water, we can always remove them at later stage.

<a name="step5">

If this is the case,
set the required temperature and proceed to the next step. Also, note down
number of water molecules you have in this system. This info becomes handy when
you want to remove excess water at a later stage.

</a>


![CHARMM GUI Image 5](https://github.com/GrossfieldLab/FLOPSS-Tutorial-Suite/wiki/Images/CG_DIPC/CHRMGUI5.PNG)


In step 6, you can download the zipped file to continue to next step. This
zipped file consists of all the `.mdp` files required for energy minimization,
equilibration and production runs. Make sure to copy this into seperate
folders corresponding to system replica. Start
over to construct a new replica or a new system. Also, make sure that the numerals
accompanying the `charmm-gui-` title of the unzipped folders are different for
different replicas. This is the random seed that's used for placing lipids and the one
which will be used to generate velocities in the energy minimization steps.
Hence random seed should be different for different replicas. It is recommended
to check the structure of assembled pdb at this step for each replica to make
sure that our system(s) looks good at least qualitatively.




