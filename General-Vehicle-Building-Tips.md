In this guide I will try to give general tips about physics or few other things for building vehicles in Stormworks.

### Mass of Sub Bodies and Moving Components
Physical strength of joints depend on the mass of the bodies. A 2000 kg aircraft with 20 kg retractable wheels acting as sub-bodies. These wheels are connected to the main body via pivots or pistons, which may collapse under load (especially at low “physics detail” settings). Increasing the mass of these sub-bodies makes the joints more stable and resistant to collapse.

In cases where there is a chain of sub-bodies, such as one pivot for retraction and another for steering the front landing gear, the intermediate body must be heavier. Simply increasing the mass of the wheel itself is not sufficient.

Similarly strength of moving components is depend on mass too; wheel suspension is stronger if the vehicle mass is higher.

### Buoyancy surface continuity on body
Buoyancy surfaces must be continuous throught the body (or bodies) of the vehicle. If there is a gap which is often caused by stretching blocks via xml-editing or it can occur even without xml-editing. For example Electric Relay block lacks buoyancy surface on its middle voxel.

When a vehicle body has a gap, it produces many problems such as not-working engines, enclosed volumes behaving like not enclosed, no buoyancy, less amount of lift produced by wings or control surfaces...etc. To make sure there is no gap in the body, you can place a liquid meter block on that section of the body and spawn your vehicle on the ground; if you read positive value from the liquid meter, then there is a gap.

### Wheel grip
High grip is usually required for cars but may not be ideal for light airplanes. If the aircraft can't accelerate fast enough for takeoff, consider reducing wheel grip.

### Steering with differential brake
Wheel coaster is often favourite wheel for aircrafts but lack of steering forces players to add another pivot for steering which causes chain of sub-bodies if it is also retractable or has piston suspension. Steering with differential brake can be a better option for steering in some cases such as weak/collapsing sub-body.

### Flywheel
Flywheel is often not required but sometimes necessary for large modular engines to run properly.

### Control Fins vs Control Surfaces
Control Fins and Control Surfaces have same functionality that works on both air and water. But for some reason control fins are significantly more responsive at high speeds (transonic and supersonic). I haven't tested that but it may be because of the control surfaces' default aligment (similar to why piston suspension does not work like suspension because of its alignment). Even if my guess is true, I can't change the alignment of control surfaces because that would break the compatibility feature of this mod. So, prefer control fins for high speed aircraft.

### Keel Components
Keels are quite powerful. If you value realism, you may want to adjust "Keel Force" to fit best for your ship's size. A small sailing ship with powerful keel may not be able to capsize even if the conditions should. Also I noticed that rudder is much more effective on ships which has keel.