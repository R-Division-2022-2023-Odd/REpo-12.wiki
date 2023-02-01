******MOTOR SELECTION**

Total mass= Upper cuboid + mechanism + rings

1. **Upper cuboid**(Consisting of the mechanism)
   [Made up of Foam sheet]
   
Volume(1)= l x b x h
         =25 x 20 x 30 cm^3
         =15000 cm^3
 
  Thickness of the cuboid= 0.5 cm

   Volume(2)= l x b x h
            =24x19x30 cm^3
            =13680 cm^3

  Volume of solid cuboid= 15000-13680 cm^3
                        =1320 cm^3

  Density of the Foam = 0.96 g/cm^3

  Mass of the upper cuboid= density x volume of solid cuboid
                          =0.96 g/cm^3 x 1320cm^3
                          =1267g
                          =1.27kg

2. **Mechanism**(Includes Piston, Connecting rod, Crank, Stepper motor)

 **Cylindrical piston**(Made up of PVC):
 
 Volume(1)=pie x r^2 x h
          =3.14 x3.5^2 x 10 cm^3
          =384.9 cm^3
 Volume(2)=pie x r^2 x h
          =3.14 x 3^2 x 10 cm^3
          =282.8 cm^3
Volume of solid piston=volume(1)-Volume(2)
                      =384.9-282.8 cm^3
                      =102.1 cm^3

Density of PVC =1.38 g/cm^3

Mass of the cylindrical piston= volume x density
                              =102.1 cm^3 x 1.38 g/cm^3
                              =150 g
                              =0.15 kg

**Connecting rod**(Made up of Acrylic sheet):

Volume= 3 cm^3

Density of Acrylic sheet= 1.18 g/cm^3

Mass of the connecting rod= density x volume
                          =1.18g/cm^3 x 3cm^3
                          =3.54g
                          =0.003kg

**Crank**(Made up of Acrylic sheet)

Volume= 628 cm^3

Density of Acrylic sheet= 1.18 g/cm^3

Mass of the crank= density x volume
                 =1.18g/cm^3 x 628cm^3
                 =741 g
                 =0.7kg

**Stepper Motor**: 
Standard mass=0.25kg

**3. Globe**
   
*NEGLIGIBLE MASS*

  Rings(7)
  [Made up of thin metal]
  
  APPROX Mass= 0.1kg


 TOTAL MASS= 1.27+0.15+0.003+0.7+0.25+0.1
           =2.47 kg
           =2.5kg


 **FORCE**= Total mass x g    (here g=9.8 m/s^2)
      =2.5kg x 9.8m/s^2
      =24.5 N

**TORQUE**=FORCE x PERPENDICULAR DISTANCE
      =24.5N x 0.01m
      =0.245 Nm
      =0.245 x 100/9.8 kg-cm
      =2.5 kg-cm

 TORQUE x SAFETY FACTOR(S.F)= 2.5kg-cm x 1.5= 3.75 kg-cm


 ACCORDING TO TORQUE calculated the suitable DC motor to be used is **60 rpm**


 **POWER**= 2pie x N x TORQUE/60
      =2 x 3.14 x 60 x 3.75/60
      =6.28 x 3.75 W
      =23.55 W

**BATTERY SIZING**

STEPPER MOTOR used here has a Load Current of 500 milliamp
DC MOTOR used here has a Load Current of 300 milliamp



Total Load Current= DC load current + stepper load current = (500+300)mA = 800mA

Multiply it with a safety factor(which is 1.2 for our case)

Therefore, Total current = 960mA
           Total current = 0.96mA

Therefore, we will be using DC adapter of 2A,12V Configuration. 


