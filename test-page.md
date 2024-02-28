### GEOMETRY PANEL

![image](https://github.com/joseijedema/testing/assets/159431848/96458b74-bc78-4482-8a88-11e43cabaa21)

|Position| |
|-------|--|
|Origin|Location of the wing’s local coordinate system with respect to the global coordinate system|
|Reference chord|Controls the location of the wing root with respect to the local coordinate system and the reference line as shown in Figure 7|

![image](https://github.com/joseijedema/testing/assets/159431848/7bfec5cb-7ef1-4ca8-87f0-827abde0c945)

<sup>*FIGURE 7: DEFINITION OF THE GLOBAL COORDINATE SYSTEM*</sup>

|||
|-|-|
|𝛼∞|angle of attack|
|𝛼𝑤𝑡1|wing twist angle of the 1st section|
|𝜖𝑟𝑒𝑓|chord-wise origin|
|𝑙1|chord of the 1st section|
|𝑉∞|freestream velocity|
|x,y,z|wing’s local coordinate system|

<br><br>


|Position| |
|-------|--|
|Characteristic parameters|For information only, shows the most important parameters of the wing.|
|Settings|Different chord length definitions exist in the literature. Therefore, the user may choose between the two definitions shown in this figure.|

![image](https://github.com/joseijedema/testing/assets/159431848/4f4b8be7-6d08-468f-939a-63e5bf7006e0)

<sup>*TWO TYPICAL DEFINITIONS OF THE CHORD LENGTH*</sup>

<br>

|Position| |
|-------|--|
|Wing sections|Discrete Sections define the wing shape. A linear interpolation between two neighboring sections creates the wing surface as indicated in the figure below|

![image](https://github.com/joseijedema/testing/assets/159431848/44baa50d-9e84-4c47-b7e7-2bd0379773cd)

<sup>*DISCRETE SECTIONS ALONG THE REFERENCE LINE DEFINE THE WING PLANFORM*</sup>

Each line in the table corresponds to a section. A section is constructed from the following parameters: 

<details>

<summary>View parameters</summary>

|Parameter|Explanation|
|-----|---------------|
|Airfoil name|assigns an airfoil from the airfoil-catalogue to a section. The drop-down list also contains airfoils from imports. For additional settings, click on the respective node in the Model Tree’s branch Airfoils to review the airfoil shape and or refine the panel distribution if necessary.|
|spanwise position (s-Pos)|is the span-wise position of a section. The distance is measured from the global origin and along the so-called Reference Line (see
Figure 9).|
|Chord length 𝒍|is the nominal chord length of an airfoil. The final chord length of a section also depends on the sweep angle, as shown in
Figure 9.|
|Twist angle 𝜶𝒘𝒕|rotates an airfoil around the y-axis. In degrees.|
|Sweep angle 𝝓|rotates an airfoil and the reference line around the –z -axis. That is, positive values yield a swept-back wing. The sweep angle of a section 𝑖 applies to the wing portion between section 𝑖 and 𝑖+1. That is, each wing segment may have a different sweep angle. No sweep angle is required for the last section. Unit: degree|
|Dihedral angle 𝜹|rotates an airfoil and the reference line around the –x –axis. This parameter is similar to the sweep angle as each portion of a wing between two sections may have a different sweep angle. As shown in Figure 10, this feature also enables modelling of winglets or highly non-planar configurations including C-wings, and Boxwings. In degrees.|
||![image](https://github.com/joseijedema/testing/assets/159431848/e8ce7790-80eb-42fd-a0da-9b83423268f0)|
|Insert new/ Remove|You may add or remove sections by clicking *insert new* (adds a new section after this one), or *remove* (removes this section). The minimum number of sections is 2. There is no limitation on the maximum number.|



</details>

