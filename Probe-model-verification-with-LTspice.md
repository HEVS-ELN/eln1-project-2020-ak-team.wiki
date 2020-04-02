<div style="text-align: center">

***
### 7. Set working frequency 
***

<p align="center">
  <img height="400" width="400" src="https://i.ibb.co/gb0hD1G/Plot-Prob2k-Hz.png" alt="Plot-Prob2k-Hz"><br/>
  <figcaption>Figure 4 : Plot for Rpr and Cpr at 2kHz<figcaption>
</p>

The optimal frquency is when there's a great difference between each level of humidity.
2kHz seems to be the best option. It offers a lot of space between each impedance et capacitance values !

***
### 8. Probe impedance with Rpr and Cpr
***

Values each level of humidity for Rpr and Cpr are extracted from the Matlab plot at 2kHz.

<p align="center">
  <img height="130" width="300" src="https://i.ibb.co/B6knpt0/Values-Rpr-Cpr-Excel.png" alt="Values-Rpr-Cpr-Excel" ><br/>
  <figcaption>Figure 5 : Values for Rpr and Cpr at 2kHz<figcaption>
</p>

The schema has been set up in order to be able to try different values of R1 and analyze how circuit reacts.

<p align="center">
  <img height="200" width="400" src="https://i.ibb.co/zFYWQns/Circuit-LTSpice.png" alt="Circuit-LTSpice" ><br/>
  <figcaption>Figure 6 : LTspice schema and commands<figcaption>
</p>

***
### 9. Choice of R1
***

Some simulations where made in LTspice with differents value for R1 and the best option is with a 10kOhms for R1. The result simulated in LTspice can be found on part **10.**

***
### 10. Square wave simulation
***

The following simulation corresponds to the circuit outpout. The capacitor charges and discharges, which explains the pattern of the five signals. 

<p align="center">
  <img height="400" width="250" src="https://i.ibb.co/52d6HsD/LTspice-Simulation.png" alt="LTspice-Simulation"" alt="Circuit-Probe"><br/>
  <figcaption>Figure 7 : Plot for Rpr and Cpr<figcaption>
</p>

Those signals looks good. Each of them has a quite large amplitude.

***
### 11. Model measurements and comparison with values
***

This part is done by the teacher because we don't have the necessary material

***
### 12. Exporting LTspice data to Matlab
***

<p align="center">
  <img height="350" width="400" src="https://i.ibb.co/WxzXXJB/Imported-Data-LTSpice-To-Matlab.png" alt="Imported-Data-LTSpice-To-Matlab"><br/>
  <figcaption>Figure 8 : Imported datas from LTspice to Matlab<figcaption>
</p>

</div>