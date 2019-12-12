# Design Model Language -- Tutorial



## A Cantilever Beam

### Description

A cantilever beam is a classic topology optimization example. The name refers to a beam and its applied forces: a beam with an anchor on one end and a hanging load on the other end. The crudest form of this design looks like solid rectangular prism. We will use the DML (Design Model Language) IDE to model and optimize a cantilever beam made out of nylon.

This tutorial assumes you have already built and installed [DML-IDE](https://github.com/swyetzner/dml-ide). You should be able to run the executable and get a user interface.




### Step 1:  Creating an initial volume

For creating 3D models that the IDE will use as input, you can use any 3D modeling application. 

- [OpenSCAD](http://www.openscad.org/) is an excellent option that is available on Linux, MacOS, and Windows. *DML-IDE currently only supports the [STL](https://en.wikipedia.org/wiki/STL_(file_format)) file type, so be sure to export your models as STL files (both ASCII and binary subtypes are supported).*



The IDE takes 3D models as input volumes -- these will be your non-optimized initial designs. A simple rectangular beam can be our starting design for the volume that we intend to optimize.


![Rectangular prism beam 3D model](https://github.com/swyetzner/dml-ide/wiki/tutorial1.png)


1. Create a model with the following parameters:
  * rectangular
  * *width* = 10.0 m, *height* = 1.0 m , *depth* = 1.0 m
  * centered at (0, 0, 0)
2. Save the model as **beam.stl**.





### Step 2:  Basic DML

Let's add the volume to a new dml file **beam.dml**. Create a new directory for both the STL file and the `.dml` file.

````xml
<dml version="1.0" units="MKS"> <!-- version tag -->

  <!-- our new volume goes below -->
  <volume id="volume_beam" 
          primitive="stl" 
          url="beam.stl" 
          units="meters"
          color="0.5 0.5 0.5"/>
  <!-- end -->
</dml>
````

* `id` — identifier tag
* `primitive` — shows that we're loading from an `stl` format
* `url` — path to the 3D model file
* `units` — m, cm, or mm
* `color` — RGB values in the range [0.0, 1.0]

Load the DML file into the IDE: run

````bash
$ ./DMLIDE
````

Now choose `Open -> beam.dml`. The model should load into the DML view.





### Step 3:  Add a load case

We also need a representation for both the loads on the beam. The beam has an anchored  section and a section that has a hanging load attached. DML uses overlapping  volumes to describes both anchors and external forces. Portions of the main volume contained within the anchor volume or the external force volume will be subject to their effects.

We will be creating:

* A volume surrounding the anchored portion of the beam
* A volume surrounding the loaded portion of the beam


![Load case 3D models](https://github.com/swyetzner/dml-ide/wiki/tutorial2.png)


Some dimensions as a starting point:

1. **Anchor** *width* = 0.5 m, *height* = 1.5 m , *depth* = 1.5 m, centered at (-5.0, 0, 0)
2. **Force**  *width* = 0.5 m, *height* = 0.5 m , *depth* = 0.5 m, centered at (5.0, 0, 0)

Name these `anchor_beam.stl` and `force_beam.stl`.



Now we'll attach these volumes to our initial DML file via a load case:

````xml
<dml version="1.0" units="MKS"> <!-- version tag -->

	<!-- main volume -->
	<volume id="volume_beam" primitive="stl" url="beam.stl" units="meters" color="0.5 0.5 0.5"/>

	<!-- anchor volume -->
	<volume id="anchor_beam" primitive="stl" url="anchor_beam.stl" units="meters" color="1.0 0 0" alpha="0.5"/>

	<!-- force volume -->
	<volume id="force_beam" primitive="stl" url="force_beam.stl" units="meters" color="0 1.0 0" alpha="0.5"/>

	<!-- load case -->
	<loadcase id="hanging_load">
		<anchor volume="anchor_beam" />
		<force volume="force_beam" magnitude="0, -100, 0" />
	</loadcase>
</dml>
````

Feel free to load these into the IDE. You should see the new volumes overlapping the original beam. 


![All volumes: DML View](https://github.com/swyetzner/dml-ide/wiki/tutorial3.png)



### Step 4:  Create a simulation

A simulation will require two more DML elements:

1. `material`
2. `simulation`



#### Material

DML enables the simulation of any material. A material is defined by these parameters:

* `elasticity` — Elasticity modulus (GPa or MPa)
* `yield` — Yield (GPa or MPa)
* `density` — Density (gcc)

Let's add nylon as our material for this simulation like so

```xml
<material id="nylon" 
          name="Nylon 12" 
          elasticity="4.56 GPa" 
          yield="44.2 MPa" 
          density="1.38 gcc"/>
```



#### Simulation

Now on to loading a simulation itself. A basic simulation may contain the following elements:

* Lattice: decribes the lattice which we will use to approximate our volume
* Load: points to the load case `id` which we want to simulation

*Note: there are many other `simulation` attributes available. See __Appendix A__ for a comprehensive list*

```xml
<simulation id="beam" volume="volume_beam">
	<lattice fill="space" 
           unit="0.15,0.15,0.15" 
           bardiam="0.02,0.02,0.02" 
           material="nylon"/>
        <global acceleration="0.0,-9.8067,0.0"/>
	<load id="hanging_load"/>
</simulation>
```
Now when you run the IDE on your DML file, you can choose the "Simulation Mode" option in the toolbar. This will load the full simulation.

You should see that the IDE has converted the volume into a mass-spring system. The springs make up a randomized lattice with masses at their intersections. The anchored masses displayed with dark gray points, and the masses under load have arrows pointing to them in the direction of the load.



![Full view of an IDE simulation](https://github.com/swyetzner/dml-ide/wiki/tutorial4.png)



The **Simulation Settings** panel on the right will control the simulation. Try running the simulation with the "Start" button. If the simulation crashes, "Stop" will reload it. Notice that there is field entitled "Spring constant". This field displays a random spring constant of one of the springs simulation for reference. The spring constant is generated from length and diameter of the springs along with the material elasticity. The "Mass value" is generated from the material density and the lattice density.

*Note: if the simulation continues to crash instead of running, you may need to use a smaller time step. Decrease the "GPU timestep" in the settings panel and try again. Adjusting the "Render update" to be larger will help offset the slowdown in simulation speed.*



### Step 5:  Optimize

We want to optimize the topology of our beam -- that is we want to modify our lattice to achieve the greatest strength under load while minimizing material use. One strategy for doing this is will spring removal. The optimizer will remove a portion of the springs that have experienced the least max stress in their lifetime. The following snippet adds this form of optimizer to the simulation.

````xml
<optimization simulation="beam">
    <rule method="remove_low_stress" threshold="10%" frequency="1000"/>
    <stop metric="weight" threshold="40%"/>
</optimization>
````

The fields above mean:

* `rule` -- contains an optimization rule
  * `method` -- optimization method: `remove_low_stress` is the only method currently available. It will remove springs with low maximum stress.
  * `threshold` -- what percentage of the simulation will be affected by the optimization, in this case it's 10% per optimization iteration springs that will be removed
  * `frequency` -- how often to optimize in terms of simulation iterations. Note that iterations will be larger or smaller based on timestep
* `stop` -- contains an optimization stop condition
  * `metric` -- here `weight` indicates total weight of the simulation
  * `threshold` -- what percentage of its original value the `metric` must reach before stopping



You will see that the text on the graphics window has changed to reflect the optimization method and metrics. As the optimization progresses you will see this text change to reflect the current state of the optimization.


![Animation of an optimization working on the beam](https://github.com/swyetzner/dml-ide/wiki/tutorial_op5.gif)



### Step 6: Next Steps (Optional)

* Try adding another material (you can use this [listing](http://www.matweb.com/search/datasheet.aspx?matguid=9b5f50255e744d5d95e1f76a52485d53) for stainless steel or choose something else that's sufficiently different from nylon) . Now test the same simulation and optimization on both materials. How does this affect the final design? *Tip: you may find that a higher spring constant for less elastic structures requires a smaller simulation time step to run correctly.*
* Change the load case on the beam such that force is parallel to the length of beam. How do the resulting micro-structures differ?
* Use the same properties but different input volumes. Some simple cases to think about: a table (static force pushing down on a structure), a column (cylindrical body with large downward force on its top).





------

### Appendix A:  An Overview of DML

DML uses an xml-like schema to describe model, simulations, and design optimizations. Let's look at a sample DML snippet below:



```xml
<!-- Example of a nylon cube with a small force applied to its corner -->
<dml version="1.0" units="MKS">

    <!-- Volumes -->
	<volume id="volume_cube" 
            primitive="stl" 
            url="cube.stl" 
            color="0.2 0.2 0.2"/>
	<volume id="spin_force" 
            primitive="stl" 
            url="spin_force.stl" 
            color="0 1 0" 
            alpha="0.5"/>
    
    <!-- Materials -->
	<material id="nylon" 
              name="Nylon 12" 
              elasticity="4.56 GPa" 
              yield="44.2 MPa" 
              density="1.38 gcc"/>
    
    <!-- Loadcases -->
	<loadcase id="spin">
		<force volume="spin_force" 
               magnitude="-10, -0, 0" 
               duration="0.5"/>
	</loadcase>
    
    <!-- Simulation -->
	<simulation id="cube" volume="volume_cube">
        <!-- Lattice -->
		<lattice fill="space" 
                 unit="0.01,0.01,0.01" 
                 bardiam="0.001,0.001,0.001" 
                 material="nylon"/>
        
        <!-- Damping -->
		<damping velocity="0"/>

        <!-- Gravity -->
                <global acceleration="0.0,-9.8067,0.0"/>        

        <!-- Repeat -->
		<repeat after="1.0 s" rotation="random"/>
        
        <!-- Plane -->
		<plane normal="0.0,1.0,0.0" offset="0.015"/>
        
        <!-- Load -->
		<load id="spin"/>
	</simulation>
    
    <!-- Optimization-->
	<optimization simulation="cube">
		<rule method="remove_low_stress" threshold="10%" frequency="5000"/>
		<stop metric="weight" threshold="40%"/>
	</optimization>

   <!-- Output -->
       <output id="model" simulation="cube">
		<include volume="spin_force"/>
	</output>
</dml>
```





##### `Volume`

A 3D model that will describe a structure in simulation space.

* **`id`**: Identifier for a volume that can be referenced in other elements.
* **`primitive`**: Primitive type (`stl` is only supported currently).
* **`url`**: Path to the 3D model file.
* **`color`**: *[Optional]* Controls the pre-simulation display color. RGB float values in `%f %f %f` format. 
* **`alpha`**: *[Optional]* Controls the pre-simulation display opacity. RGB float value.



##### `Material`

Material properties that can be used to simulate real materials.

- **`id`**: Identifier for a material that can be referenced in other elements.
- **`name`**: Human-readable material name.
- **`elasticity`**: Elasticity modulus of the material. Acceptable units are `MPa` and `GPa`.
- **`yield`**: Yield of the material. Acceptable units are `MPa` and `GPa`.
- **`density`**: Density of the material. Acceptable unit is `gcc`.



##### `Loadcase`

Overlays volumes on a primary volume and assigns specified external forces to their intersections.

* **`id`**: Identifier for a volume that can be referenced in other elements.



###### **`Anchor`** 

*[Optional]* Fixes the position of underlying masses.

- **`volume`**: ID of the volume overlay that defines the anchor.



###### **`Force`** 

*[Optional]* Applies external force with an optional duration to underlying masses.

- **`volume`**:  Reference to the ID of the volume overlay that defines the external force.
- **`duration`**: *[Optional]* Time limit on the force in seconds. The force will disappear in the simulation once (T > duration). 



##### `Simulation`

Configures a mass-spring simulation of a primary volume.

- **`id`**: Identifier for a simulation that can be referenced in other elements.



###### **`Lattice`**

Defines a lattice to arrange the mass-spring simulation. Defining multiple lattices with their own volumes creates a lattice of variable density.

- **`fill`**: The type of lattice fill. The options are `cubic` for a traditional grid and `space` for a randomized space lattice.
- **`unit`**: The minimum unit distance between masses in meters. Currently only the X field is accessed during lattice creation. Uses the format `%f %f %f`.
- **`bardiam`**: The bar diameter of springs. Affects simulation spring constant and 3D model export.
- **`material`**: Reference to the ID of material that the lattice will simulate.
- **`hull`**: Boolean to include hull vertices with a `space` lattice. Defaults to `true`.
- **`volume`**: *[Optional]* The volume that the lattice will fill. If unspecified, defaults to the whole simulation volume.



###### **`Damping`**

*[Optional]* Adds velocity damping to the simulation.

- **`velocity`**: Multiplier for damped velocity; e.g. a value of 0.01 will damp the velocity by 1%.



###### **`Global`**

*[Optional]* Adds global acceleration to the simulation. This will usually be gravity.

- **`acceleration`**: Vector for acceleration value.



###### **`Repeat`**

*[Optional*] Resets the simulation back to original positions every time period. Stress metrics and time is retained.

- **`after`**: Interval of the simulation to repeat at in seconds. Or use string "optimize" as the value to repeat load cases after optimization.
- **`rotation`**: Rotation to apply every repeat. Options are `%f %f %f` for a defined direction or `random` for a random direction.



###### **`Plane`**

*[Optional]* Adds a contact plane to the simulation. The plane will apply force on a structure when they come into contact.

- **`normal`**: Normal vector for the plane. A normal vector of `0, 1, 0` will oppose gravity.
- **`offset`**: Offset of the plane from origin in meters.



###### **`Load`**

Attaches a load case or set of load cases to the simulation.

- **`id`**: Reference to the ID of the load case that the simulation will apply.
- **`queue`**: Lineup of load cases to run sequentially. The run time of each load case is determined by its maximum force `duration`. List of load case IDs separated by ',' in `load1, load2, load3` format.

  



##### `Optimization`

Configures an optimization method and parameters for a simulation.

* **`simulation`**: Reference to the ID of the simulation that will be optimized.



###### **`Rule`**

Defines an optimization rule.

- **`method`**: Method of optimization. The only option currently is `remove_low_stress` which removes a percentage (defined by `threshold`) of springs with the lowest stress.
- **`threshold`**: Threshold at which to optimize. For instance a value of 10% will optimize 10% of the structure.
- **`frequency`**: How often to optimize the simulation. Measured in simulation time step iterations.



###### **`Stop`**

Defines an optimization stop condition.

- **`metric`**: The metric to monitor for the stop condition. `weight` will monitor total weight of the structure.

- **`threshold`**: Threshold at which to stop the optimization. For instance a value of 10% will stop the optimization when the `metric` has reached 10% of its start value.





##### `Output`

Configures an output model.

- **`id`**: Identifier for an output that can be referenced in other elements.
* **`simulation`**: Reference to the ID of the simulation that will be optimized.



###### **`Include`**

Includes an input volume in the output model. Equivalent to a boolean algebra union between the simulation output and the volume.

- **`volume`**: Reference to the ID of the volume to include.



###### **`Exclude`**

Excludes an input volume from the output model. Equivalent to a boolean algebra difference (UNION(x,NOT(Y)) between the simulation output and the volume.

- **`volume`**: Reference to the ID of the volume to exclude.
  