# Analyzing Design Practicality with Physics

Category: Design Skils

Before committing to the syringe idea, I <u>**assessed its practicality by calculating the vacuum strength**</u>. The object would be **<u>picked up by a pressure difference over the contact area</u>**, so I used <u>**Boyle’s law**</u> and the relationship between force and pressure **($F = PA$)** in my calculation. My result suggested that a <u>**5 mL syringe could easily pick up a 500 g object**</u>—>3x the weight of the objects

The calculations <u>**assume an ideal syringe with no leaks**</u>. However, a 3D printed syringe couldn’t guarantee this as seen in the model below. Hence, its <u>**important to consider practicality not just theory**</u>

$$
\begin{gathered}
F=\Delta P\cdot A=mg\\
\textbf{Given:}\\
m=0.500\text{ kg},\ A=10^{-4}\text{ m}^2,
\\
\textbf\ V_i=2\times10^{-6}\text{ m}^3,\ P_i=101325\text{ Pa}\\
\Delta P=P_i-P_f,\\
\textbf\qquad P_iV_i=P_fV_f\\
P_i\left(1-\frac{V_i}{V_f}\right)A=mg\\
V_f=\frac{V_i}{1-\frac{mg}{P_iA}}\\
V_f=\frac{2\times10^{-6}}{1-\frac{(0.500)(9.81)}{(101325)(10^{-4})}}
=3.8766\times10^{-6}\text{ m}^3\\
\boxed{V_f\approx3.88\text{ mL}}
\end{gathered}
$$

![Image of syringe, The fit between the plunger and tube isn’t the best. The circular print structure caused many gaps between the print layers](Analyzing%20Design%20Practicality%20with%20Physics/image.png)

Image of syringe, The fit between the plunger and tube isn’t the best. The circular print structure caused many gaps between the print layers