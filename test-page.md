# 5.2 Result Tree

Use the Result Tree to access all results from the analysis, parameter studies, or optimizations. When the analysis is finished the Result Tree gets populated. Again, the tree structure differs between wing mode and propeller mode as shown below for two examples.

|WING RESULT TREE|PROPELLER RESULT TREE|
|---|---|
|![image](https://github.com/joseijedema/testing/assets/159431848/42241ad7-b9e2-4be9-b733-1058c38cfb67)|![image](https://github.com/joseijedema/testing/assets/159431848/3e4a00f8-8d05-4c78-8452-002f6d101a41)|


## AIRCRAFT SUMMARY / PROPELLER SUMMARY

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

