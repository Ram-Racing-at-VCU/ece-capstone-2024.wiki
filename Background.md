Insert information about the motivation for the project (FSAE, EVs, etc) and why our project matters to anyone reading it.

# Background
Today's demand for high-performance Electric Vehicles (EVs) has created a need for motor drive systems 
that can efficiently handle dynamic situations and decrease energy waste. Current motor control systems use 
relatively low switching frequencies, leading to higher Total Harmonic Distortion (THD), resulting in losses 
such as audible noise and higher temperatures. Furthermore, commonly used sub-optimal control methods, 
such as Proportional-Integral-Derivative (PID), lead to poor dynamic handling and inefficient control.

This project was inspired by the Formula SAE EV collegiate design series. Formula SAE is a student design competition organized by SAE International (previously known as the Society of Automotive Engineers, SAE). Virginia Commonwealth University (VCU) has participated in the Formula SAE competition since its inception in 2010. In the past decade the team has built two cars and competed in 2017 and 2019 and in 2023 rebranded to Ram Racing, to emphasize a shift beyond traditional gas powered FSAE cars. With the global market moving to environmental solutions for transportation, there is a recent push to move towards electric vehicles. The team's goal is to redefine the formula vehicle and create our future iteration to be an all-electric vehicle. (THIS SHOULD BE THE INTRO PARAGRAPH @CABLE)

<br><br>
<figure>
<img src="https://github.com/Ram-Racing-at-VCU/ece-capstone-2024/assets/24575722/44fe4556-ae13-480f-9536-9e8d63104337" width="600" height="360" />
<figcaption>FSAE Car in Action</figcaption>
</figure>


## The EV Dilemma
INSERT INFORMATION ABOUT WHY EV's ARE NOT EFFICIENT AND WE ARE MAKING THEM BETTER

Electric vehicles have become increasingly popular as a means of addressing environmental concerns associated with modern transportation. However, there is growing apprehension regarding the cost and efficiency of these vehicles, given that they are still in the early stages of development and manufacturing. While electric vehicles are considered environmentally friendly, significant technological advancements are needed in the automotive industry to make them a viable option for consumers. One particular area of concern is energy, encompassing both consumption and storage. Additionally, electric vehicles employ PID (Proportional Integral Derivative) control, a controller design that has been widely used in the automotive industry since the 1930s.

Current automotive control systems rely on a variation of parameters, where parameters are finely tuned until acceptable performance is achieved. PID control has become the standard in industry due to its ability to control non-chaotic systems without a deep understanding of the internal dynamics of said systems. This approach worked well for internal combustion (IC) vehicles due to the complex dynamics of their motors. However, with the emergence of electric vehicles (EVs), one benefit of electric motors is that the dynamics of electric motors are fairly well known. While they are indeed non-linear systems, most controllers assume a linear point in the initial conditions and implement PID control at that particular point. While this does the task well, it is not considered optimal. Recent innovations in control theory have proven that energy consumption can be reduced without sacrificing performance, with optimal control architectures. Based on these findings, the team concludes that if a hypothetical, optimal, motor controller can produce similar results, carbon emissions may be reduced by nearly 50%, or 2.06 million metric tons per million cars in a year.

## The thing