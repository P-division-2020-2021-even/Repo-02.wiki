MOTOR SIZING
Speed:The number of revolutions per minute of the motor.Usually denoted by "N" and measured in rpm(revolution per minute).

Torque:The force with which a motor turns is called Torque.It is measured in N-m(Newton meter).

Relationship between Power,Speed and Torque.

                     P=2*pi*N*T/60
                     
                     T=F*r=F*D/2
                                    Where
                                      T=Torque in N-m
                                      r=Distance between the centre of rotation and force point in m
                                      D=Diameter of pulley in meter
                                      F=Force in N


                                    # VERTICAL FORCE CALCULATION

                  F=W=mg
                      where
                        F=Force of moving direction 
                        m=Total mass of the table and load
                        g=Gravitational acceleration
          
                                    # HORIZONTAL FORCE CALCULATION
                     
                   F=mu*W
                       Where
                         F=Force of moving direction
                         mu=Friction coefficient of the surface

                For our Course Project:
                         Factor of safety(FOS)=1.5
                         Total Torque is:T*FOS
                                                                     # SERVO MOTOR

                    *Mass of the body to hold=0.06Kg
                    *Diameter (D):0.04
                    *Coefficient of Friction=0.05
        
         # FORCE(F)

             F=mg
             F=0.06*9.8=0.588N
       Now considering Friction,
                          F=mg*Coefficient of friction
                   
                               F=0.588*0.05
                                  =0.0294N
         
        # TORQUE

            T=F*(D/2)

               T=0.0294*(0.04/2)
          
                =0.588 Kg/cm
     Considering Factor Of Safety(FOS)=1.5,

        We will Find out the Total Torque
              
               Total Torque=FOS*T

                =1.5*0.588 kg/cm
                =0.882 Kg/cm

SO FROM HERE WE CAN CONCLUDE THAT WE NEED SERVO MOTOR OF RATED REVOLUTION OER MINUTE OF 150
So we need Tower pro MG995 @5V

                                                    # BATTERY SIZING

Arduino UNO R3
Quantity-1
Voltage-5V
Current Drawn-100mA

SERVO MOTOR
Quantity-2
Voltage-5V
Current Drawn-2*700mA
              =1400mA  

So for 5V,
      Current Drawn=C=(1400+100)mA=1500mA
Now considering FOS=1.5
    C'=1.5*1500mA
      =2.25A
 For Time(t)=5hrs
        For 5V,Battery required=2.25*5
                               =11.25


