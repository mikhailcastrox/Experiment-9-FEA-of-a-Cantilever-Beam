AIM:

To perform static finite element analysis of a cantilever beam.

PROCEDURE:

Open 3D Parts Creator and model the beam (cantiliver_beam) by sketching the cross-section and padding it to the beam length.

Open the Structural Model Creation app and create a new Finite Element Model from the beam part.

Apply the material Aluminium to the beam.

Create the mesh by selecting the element type (tetrahedral) and the element size, then generate it.

Open the Structural Scenario Creation app and create a new Structural Scenario (static analysis).

Apply a Clamp (fixed) restraint on the face at one end of the beam.

Apply the Force (load) on the free end of the beam, specifying its magnitude and direction.

Click Simulate to run the analysis.

After the solution is complete, open the results and plot the Displacement and von Mises Stress.

Note the maximum values from the plots, then save the simulation.

RESULT:

The given simulation was completed.

IMAGE:

<img width="1600" height="852" alt="WhatsApp Image 2026-12-20 at 1 34 31 PM (1)" src="https://github.com/user-attachments/assets/6c76f2c3-6b36-4779-93c8-f5f2dd9ad1e1" />

FILE:
https://drive.google.com/file/d/1xYEA2uzcIoSLjcZz8g9D8GQgFcao6hxG/view?usp=drivesdk
