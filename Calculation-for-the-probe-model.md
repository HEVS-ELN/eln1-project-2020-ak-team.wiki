# Abstract

First, an equation for V2/V1 was written from the circuit below.

<p align="center">
  <img width="300" height="150" src="https://i.ibb.co/X8rZKWK/Circuit-Probe.png" alt="Circuit-Probe"><br/>
  <figcaption>Figure 1 : Circuit probe<figcaption>
</p>

Then this expression was split into an amplitude and phase part.

Using these expressions, Rpr could be calculated as a function of the phase of H, the amplitude of H and R1.

***
### 1. Find the module and the argument of H
***

                             ![f1]

                             ![f2]

***
### 2. Find Mod(H) and Arg(H)
***

![f3]

![f4]

***
### 3. Find Rpr with Mod(V2), Arg(V2) and R1
***
Module and argument for V2 are the same than H (V2/V1)

![f5]

![f6]

***
### 4. Find Cpr with Arg(V2), Freq(V2), R1 and Rpr
***
Now that Rpr is known, it can be used to find Cpr

This can be done by using Arg(H) from part **2.**

![f7]

***
### 5. Plot Rpr and Cpr on Matlab as a function of the frequency
***

After inserting those previous values, the plot is the following :

<p align="center">
  <img height="400" width="400" src="https://i.ibb.co/pZyRzrF/PlotProb.png" alt="PlotProb"><br/>
  <figcaption>Figure 2 : Plot for Rpr and Cpr<figcaption>
</p>

The analysis of this graph will be done in part **7.**

***
### 6. Adjustment for Rscope and Cscope
***

<p align="center">
  <img src="https://i.ibb.co/Cn2nss6/Probe-Model-With-Scope.jpg" alt="Probe-Model-With-Scope"><br/>
  <figcaption>Figure 3 : Circuit probe with scope part<figcaption>
</p>

To complete this task, adjustments on Rpr and Cpr had to be made because in a first step, Rscope and Cscope had been ignored.

![f8]

![f9]

As you can see, Rpr and Cpr doesn't influence final value since the scope resistance is big and capacitor is small.
So Rscope and Cscope can be ignored for the probe circuit.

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
  <img height="150" width="400" src="https://i.ibb.co/B6knpt0/Values-Rpr-Cpr-Excel.png" alt="Values-Rpr-Cpr-Excel" ><br/>
  <figcaption>Figure 5 : Values for Rpr and Cpr at 2kHz<figcaption>
</p>

The schema has been set up in order to be able to try different values of R1 and analyze how circuit reacts.

<p align="center">
  <img height="200" width="400" src="https://i.ibb.co/zFYWQns/Circuit-LTSpice.png" alt="Circuit-LTSpice" ><br/>
  <figcaption>Figure 6 : LTspice schma and commands<figcaption>
</p>

***
### 10. Choice of R1
***

Many simulation where made in LTspice

***
### 10. Square wave simulation
***

<p align="center">
  <img height="400" width="250" src="https://i.ibb.co/52d6HsD/LTspice-Simulation.png" alt="LTspice-Simulation"" alt="Circuit-Probe"><br/>
  <figcaption>Figure 2 : Plot for Rpr and Cpr<figcaption>
</p>





[f1]: http://chart.apis.google.com/chart?cht=tx&chl=V_{2}=V_{1}*\frac{R_{pr}||Zcpr}{R_{1}%2BR_{pr}||Zcpr}=V_{1}*\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{1%2Bj\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}}

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=H=\frac{V_{2}}{V_{1}}=\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{1%2Bj\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}}

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=Mod(H)=\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{\sqrt{1%2B\Big(\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}\Big)^2}

[f4]: http://chart.apis.google.com/chart?cht=tx&chl=Arg(H)=-arctan\Big(\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}\Big)}

[f5]: http://chart.apis.google.com/chart?cht=tx&chl=Mod(H)=\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{\sqrt{1%2Btan(Arg(H))^2}}\Leftrightarrow%20R_{pr}\Bigg(\frac{1}{\sqrt{1%2Btan(Arg(H))^2}}-Mod(H)\bigg)=Mod(H)*R_{1}

[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\Leftrightarrow%20R_{pr}=\frac{Mod(H)*R_{1}*\sqrt{1%2Btan(Arg(H))^2}}{1-Mod(H)*\sqrt{1%2Btan(Arg(H))^2}}

[f7]: http://chart.apis.google.com/chart?cht=tx&chl=-\omega%20C_{pr}*\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}=tan(Arg(H))\Leftrightarrow%20C_{pr}=-\frac{tan(Arg(H))*(R_{1}%2BR_{pr})}{\omega%20R_{pr}R_{1}}=-\frac{tan(Arg(H))*(R_{1}%2BR_{pr})}{2\pi%20f*R_{pr}R_{1}}

[f8]: http://chart.apis.google.com/chart?cht=tx&chl=Real_{R_{pr}}=\frac{1}{\frac{1}{R_{pr}}-\frac{1}{R_{scope}}}

[f9]: http://chart.apis.google.com/chart?cht=tx&chl=Real_{C_{pr}}=C_{pr}-C_{scope}