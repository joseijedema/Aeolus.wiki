# 5.2 Result Tree

Use the Result Tree to access all results from the analysis, parameter studies, or optimizations. When the analysis is finished the Result Tree gets populated. Again, the tree structure differs between wing mode and propeller mode as shown below for two examples.

|WING RESULT TREE|PROPELLER RESULT TREE|
|---|---|
|![image](https://github.com/joseijedema/Aeolus/assets/159431848/7156a42f-3bbc-4c45-8d65-caa22f8d54a9)|![image](https://github.com/joseijedema/Aeolus/assets/159431848/884f2a8e-469a-4c1b-88c2-265c32c4aabd)|


## Aircraft summary / propeller summary


![image](https://github.com/joseijedema/testing/assets/159431848/2f68032b-9294-415f-ae15-894c56ab1af1)

<sup>*RESULT SUMMARY PANEL*</sup>

This panel provides tabulated data of the major results at the final AOA, referring to the entire model, i.e. including all wings and propulsion thrust vectors.

General information
* Solver version
* Model name
* Time stamp

Flight condition
* Final angle of attack
* Pitch angle
* Flight path angle
* Rate of climb

Aerodynamic loads
* Total force vector
* Total moment vector
* Lift
* Drag
* Coefficients 𝐶𝑙 𝐶𝑑𝑖 𝐶𝑑 𝐶𝑚
* Coefficient references 𝑆𝑟𝑒𝑓,𝐶𝑟𝑒𝑓

Flight physics
* Aerodynamic center
* Center of pressure
* Static margin
* Static stability

Efficiency
* Lift/Drag in the current flight condition
* Max possible Lift/Drag of the configuration

Propulsion
* Required thrust for steady horizontal flight
* Required power for steady horizontal flight

Computation
* Total force
* Design force
* Number of wing panels
* Number of strips
* Analysis time

