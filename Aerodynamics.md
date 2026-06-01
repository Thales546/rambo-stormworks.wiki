### Air drag with pressure/suction

<img alt="AirDragGraph" src="https://github.com/user-attachments/assets/112cccb1-4f30-474e-a05a-bcd17b90482f" />

Stock air drag is heavily dominated by **high-speed drag**, which is largely independent of vehicle shape.

R.A.M.B.O. makes vehicle shape much more important by increasing **quadratic drag** by 800%. **Linear drag** has been removed, as it is unnecessary. **High-speed drag** has been retained to limit the extreme thrust produced by jet engines, which cannot currently be nerfed. However, its effect has been reduced and shifted toward the transonic speed range.

Although the mod reduces air drag, the values still need to remain considerably higher than their real-world counterparts because propeller and jet thrust efficiency does not decrease with speed. Until the LUA component impulse function is updated to apply forces at the **component's location** rather than the vehicle's center of mass, this limitation cannot be properly addressed. This issue is also one of the reasons gliding performance remains poor.

<img alt="AerodynamicComparison" src="https://github.com/user-attachments/assets/fad14fcd-3029-4d52-986a-3e61dee54840" />

Overall air drag is now lower and aerodynamic shape plays a much greater role in reducing air drag. Beyond 990 km/h (transonic speeds), shape-independent drag begins to take effect, causing the benefits of aerodynamic shaping to diminish slightly. Both the front and rear shapes (thanks to PenguinO for suggesting rear aerodynamics) are important, but the **front** shape has a greater impact on air drag reduction.

The stock aerodynamics model uses **suction** constants as forward forces, effectively acting as negative drag. While their impact is small due to the dominance of high-speed drag, this behavior is not physically realistic. In this mod, the suction constants have been inverted to create drag on rear-facing surfaces rather than producing a propulsive force.