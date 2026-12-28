# Tesla-Coil-Resonator
A Documentation of the Resonator build process of the ZVS-DRSSTC project

In this Repo we only consider the build process we have went through to construct the tesla coil resonator , without mentioning the driver circuit.  we discuss how were the four components (Topload,Secondary Coil, Primary Coil, Ground Plane) constructed and assembled ,and how was the resonant frequency measured.

Here are some photos of the final assembly : 
<img width="1444" height="2560" alt="FinalRes_1" src="https://github.com/user-attachments/assets/b7cc8dfe-7a30-48da-975b-7e2d89af9bed" />
<img width="1920" height="2560" alt="FinalRes_2" src="https://github.com/user-attachments/assets/f9a9f253-33db-4a1c-b86d-c65e8f96275e" />


1-Topload:

The topload was made with an 8cm diameter aluminum flex tube , that was shaped into a toroid around a 15cm diameter plastic former.
<img width="960" height="1280" alt="Toroid_1" src="https://github.com/user-attachments/assets/ec38176d-937d-42ee-84bb-3b2921a85bc5" />

This torus is then wrapped in aluminum tape in order to make its surface smoother, then it is  sat atop the secondary coil former (16cm in diameter).
<img width="1280" height="722" alt="Toroid_2" src="https://github.com/user-attachments/assets/ce57ca97-55b4-42e2-8c91-b9bf866c6d0b" />

2-Ground Plane : 
This component is necessary to further reduce the Resonant frequency 

A wooden disk of an approximate diameter of 48cm is cut, then covered by aluminum foil and aluminum tape from one side only as can be seen in the full assembly photo <img width="960" height="1280" alt="GP" src="https://github.com/user-attachments/assets/8c5035d1-46ca-4eec-9902-eb3bb3be266e" />

After twisting four wires together , we connect one side to the groundplane, and the other side to a hot water radiator's exposed pipe.
then the bottom of the secondary connects to the groundplane too.

The purpose of that grounding cable was to ensure that the groundplane's voltage is forced to stay at or near 0V. In once instance, the cable got disconnected from the pipe during operation, causing a small corona discharge to form between the primary coil's terminales and the groundplane (there were in direct contact).

3-Primary Coil:
A 16cm diameter PVC pipe, was cut 21.5cm long, and was used to wind the primary coil with 2.5mm isolated copper wire, however , this turned out to be a poor choice because the isolation melted during operation , the causing its twisted terminal's innter copper cores to contact, which subsequently led to the explosion of the driver mosfets.
<img width="1280" height="722" alt="Pri" src="https://github.com/user-attachments/assets/65fa9085-16a3-444b-88f2-031c99df5107" />

An upgraded version of the coil was constructed with two 2.5mm wires in parallel instead of one : 
<img width="828" height="960" alt="Pri_2" src="https://github.com/user-attachments/assets/3fbfcc4b-126c-4ee8-b8bb-284c387117e0" />


The Primary coil inductance was about 3uH with three turns.


