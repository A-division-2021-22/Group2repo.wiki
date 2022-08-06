# PARTS OF THE GOVENER
1.TOP PART(TP)*2

2.ARMS(A)*4

3.FLY BALLS(FB)*2

4.SLEEVE 1(S1)
 
5.Rods 2(S2)

6.BASE PART(BP)

7.BELL CRANK LEVER(BCL)

## VOLUME=V
## MASS=M
## TOTAL LOAD=L
## DENSITY OF ACRYLIC(D1)=1.19*10^-3

## DENSITY OF ALUMINIUM(D2)=2.7*10^-3

## DENSITY OF WOOD(D3)=1.5*10^-3
 
# CALCULATION:
volume of top part = L* B* H

       =7.8*0.3*5

       =11.7

Volume of fly balls = Pi* R^2

      =Pi*2.5^2

      =19.63Cm^3

Volume of arms = L* B* H

     =8*0.3*1.9

     =4.56Cm^3

Volume of sleeve 1 = Pi* R^2* H

       =PI*18*2^2

       =226.19Cm^3

Volume of sleeve 2 = Pi* R^2* H

       =PI*1^2*20

       =62.83Cm^3

Volume of base part = L* B* H

       =7.8*0.3*5

       =11.7Cm^3

Volume of base part = Pi* R^2* H

        =Pi*2^2*5

        =62.83Cm^3

### MASS=DENSITY*VOLUME

Mass(Top part)=Density of acrylic*Volume(Top part)

    =80*1.19*10^-3

    =95.2*10^-3

Mass(Fly balls)=Density of acrylic*Volume(fly balls)

     =2.7*1.19*10^-3

     =3.21*10^-3

Mass(Arms)=Density of acrylic*Volume(Arms)

    =19.63*1.19*10^-3

    =23.35*10^-3

Mass(Sleeve1)=Density of wood*Volume(sleeve1)

      =226.19*2.7*10^-3

      =610.71*10^-3

Mass(sleev2)=Density of acrylic*Volume(Sleeve2)

     =62.83*1.19*10^-3

     =74.76*10^-3

Mass(Bell crank lever)=Density of acrylic*Volume(Bell crank lever)

      =62.83*1.19*10^-3

      =74.76*10^-3

TL =2*Mass(Top part)+4*Mass(Arms)+2*Mass(Fly balls)+M(Sleeve1)+Mass(Sleeve2)+Mass(Base part)+3*Mass(Bell crank lever)

  =2*95.2*10^-3+4*3.21*10^-3+2*23.35*10^-3+610.71*10^-3+74.76*10^-3

  =0.1904+0.0128+0.0467+0.6107+0.0747
  =0.9353Kg

Force=LOAD*COEFFICIENT OF FRICTION

 =0.9353*0.5

 =0.46765Kg/cm^2

 
TORQUE=Force*Radius

      =0.46765*5
consider a factor of safety 1.5
      =2.338*1.5 
      =2.3382Kg/Cm^2
      =3.5073Kg/cm^2
from the standard chart we have consider 3.5
      =60RPM
# power calculation

# 5V

aurdino*1

=200mA*1

LED*1

=20mA

200+20

=220mA

factor of safety=1.5

               =220mA*1.5

               =330mA at 5v

               =1A @ 5V
# 12V
DC motor=60rpm*1

        300mA*1=300mA

        300*1.5=450mA

       =450mA at 12v

       =1A  at 12 v

     




 







