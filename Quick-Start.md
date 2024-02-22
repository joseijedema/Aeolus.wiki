# Installation

Download the Installer from the Aeolus website

1. Download the Installer from the Aeolus website
https://www.aeolus-aero.com/asp/download/
2. Launch the installer and follow the instructions as shown below. The Installation does not require administrator rights.
![image](https://github.com/joseijedema/testing/assets/159431848/5f2302ea-a8a8-4f8e-8d30-1bd35d682bbe)

3. Find the Aeolus ASP icon on your desktop to start



***

# A first analysis

Let us consider a forward-swept wing inspired from NASA’s General Aviation Program. The objective is to model the wing, analyze and plot the aerodynamic properties. To keep this example simple, we will only model the main wing and neglect all other surfaces.

![image](https://github.com/joseijedema/testing/assets/159431848/94eeb346-4560-47fe-8071-851f2a86e26d)

**1. Launch Aeolus ASP using the Desktop shortcut**

![image](https://github.com/joseijedema/testing/assets/159431848/b2bd76a7-13f7-4599-bc6c-4e974d7c9feb)

**Aeolus' graphical user interface (GUI)**
The graphical user interface (GUI) consists of the following elements:

As you can see, the GUI always starts with a pre-defined simple wing model and a complete set of initial parameters. This simplifies your modelling process as You only need to make changes where necessary.
To start modelling, make sure the Model Tree is selected in the Tree Panel.

![image](https://github.com/joseijedema/testing/assets/159431848/605ed018-c913-45a8-bc32-32d6a095943f)


**Click on Discretization in the Model Tree**
The discretization of the wing surface is controlled by the number of so-called panels and their distribution on the wing surface, both in chord-wise and span-wise direction. From a fidelity point of view, it is preferred to have a high panel density at regions of large pressure gradients. In the same way, less panels can be used in regions of small pressure gradients to save computational time. The Discretization panel helps you setup the surface mesh.


***



# Switching between Aircraft and Propeller mode


