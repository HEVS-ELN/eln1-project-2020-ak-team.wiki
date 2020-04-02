First, an equation for V2/V1 was written from the circuit below.

<p align="center">
  <img width="300" height="150" src="https://i.ibb.co/X8rZKWK/Circuit-Probe.png" alt="Circuit-Probe"><br/>
  <figcaption>Figure 1 : Circuit probe<figcaption>
</p>

### > Find the module and the argument of H

![f1]

![f2]

![f3]

![f4]

### > Find Rpr with Mod(H) and Arg(H)

![f5]

![f6]

### > Find Cpr with Arg(V2), Freq(V2) R1 and Rpr

![f7]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=V_{2}=V_{1}*\frac{R_{pr}||Zcpr}{R_{1}%2BR_{pr}||Zcpr}=V_{1}*\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{1%2Bj\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}}

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=H=\frac{V_{2}}{V_{1}}=\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{1%2Bj\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}}

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=Mod(H)=\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{\sqrt{1%2B\Big(\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}\Big)^2}

[f4]: http://chart.apis.google.com/chart?cht=tx&chl=Arg(H)=-arctan\Big(\omega%20C\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}\Big)}

[f5]: http://chart.apis.google.com/chart?cht=tx&chl=Mod(H)=\frac{R_{pr}}{R_{pr}%2BR_{1}}*\frac{1}{\sqrt{1%2Btan(Arg(H))^2}}\Leftrightarrow%20R_{pr}\Bigg(\frac{1}{\sqrt{1%2Btan(Arg(H))^2}}-Mod(H)\bigg)=Mod(H)*R_{1}

[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\Leftrightarrow%20R_{pr}=\frac{Mod(H)*R_{1}*\sqrt{1%2Btan(Arg(H))^2}}{1-Mod(H)*\sqrt{1%2Btan(Arg(H))^2}}

[f7]: http://chart.apis.google.com/chart?cht=tx&chl=-\omega%20C_{pr}*\frac{R_{1}R_{pr}}{R_{1}%2BR_{pr}}=tan(Arg(H))\Leftrightarrow%20C_{pr}=-\frac{tan(Arg(H))*(R_{1}%2BR_{pr})}{\omega%20R_{pr}R_{1}}=-\frac{tan(Arg(H))*(R_{1}%2BR_{pr})}{2\pi%20f*R_{pr}R_{1}}