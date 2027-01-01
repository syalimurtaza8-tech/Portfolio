# Robotic End Effector System P1 ENGINEER 1P13

<aside>

## Table of Contents

---

</aside>

## Skills Developed

[(Click each for more info)](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/(Click%20each%20for%20more%20info)%2093aac515601b83feaaf30196f16653fb.csv)

[Project Timeline (Click each task for a brief overview)](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/Project%20Timeline%20(Click%20each%20task%20for%20a%20brief%20over%20441ac515601b80e68a60e9b22345809d.csv)

# Project Narrative

---

## Project Summary

### Objective

- Create a Q-arm end effector to move six fixed-position objects into the drop-off parcel (Figure 2)
- Program user-interface of sign-up, login, pick up objects after barcode-based product selection, individual order and overall customer summaries.

### My Role

- Research and model designs in Autodesk Inventor and complete the engineering drawings and exploded view diagram
- Design flowcharts for the main and pickup functions and create the customer summary function
- Write the project report and help keep group members on track

### Outcome

- <u>**Applied and honed designing, 3D-modeling, programming and collaborative skills when completing the project**</u>
- **The design (Figure 1) picked up the sponge, rook and D12 in the demonstration while the bottle and ramen bowl were picked up only in our testing time . Our design could not pick up the hat.**
- <u>In the future, we’d make the design more compatible with the Q-arm’s functionality.</u>

## Personal Contributions  and Project’s Flow

<aside>
💡

Open the headings below for details about each step of the project; click the items in the timeline at the top to have a brief overview; click on the skills at the top to see what this project taught me

</aside>

### Problem Conceptualization and Planning

We began by learning to operate the Q-arm and examining the requirements for the system The objects had a wide range of unique properties that make them harder to pick up (figure 3). <u>**That range made it important to think about how one end effector could interact with more than one type of object.**</u>

- **Design constraints:** The mechanism should be <u>**light and work with the weak motor**</u>. Therefore, we had to <u>**consider the arm’s capabilities and its ability to grasp an object.**</u>
- **My contribution:** I researched possible end-effector approaches and began <u>**developing concepts in Autodesk Inventor**</u> to give the team concrete options to discuss.
- **Team decision:** After reading week, I presented my syringe idea. We went forward with my syringe-inspired idea before later reconsidering its feasibility.
- **What I learned:** This stage showed me that <u>**defining requirements and limitations early gives a design discussion focus**</u>. A mechanism may look promising in CAD, but it also needs to suit the objects, the robot and the available fabrication process.

![*Figure 3, close up picture of objects.* ](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/IMG_2945.jpeg.png)

*Figure 3, close up picture of objects.* 

### Reading Week Break

During reading week, I used the break to investigate possible end-effector mechanisms and translate ideas into initial CAD concepts. This work gave the team a starting point for discussing how the Q-arm might handle the required objects.

- **Research:** I looked into possible approaches for an end effector, and <u>**I designed a syringe system that picks objects via a vacuum because it was unique and used by real robot arms in warehouses.  I did calculations and a 5ml syringe could pick up all the objects**</u> <u>(In depth calculations under ‘Analyzing Design Practicality with Physics’ under skills)</u>
- **Concept development:** <u>**I created initial models in Autodesk Inventor (figure 3).**</u> At the beginning, I didn’t know how to design parts and create assemblies, but <u>**completing this task encouraged me to learn the skills in depth.**</u>
- **Contribution to the team:** Bringing concepts back to the group helped us move from identifying the problem toward choosing an initial design direction. We initially pursued was my syringe-inspired mechanism.
- **What I learned:** Developing early models helped me see the value of making an idea tangible before committing to it. It also prepared me to explain my reasoning and consider feedback from the team.

![*Figure 4, initial CAD model of syringe design. Syringe is in grey. Blue is the gear attached to the motor. Red is the syringe plunger with teeth that mesh with the gear. Orange is a brace which ensures alignment during operation.*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/0585fd45-e0c7-4864-8c9d-e0b8bac18a9e.png)

*Figure 4, initial CAD model of syringe design. Syringe is in grey. Blue is the gear attached to the motor. Red is the syringe plunger with teeth that mesh with the gear. Orange is a brace which ensures alignment during operation.*

### Design Fabrication and Iterations

- **Initial concept and Issues:** The printed syringe had <u>crevices where air could escape and</u> also <u>demanded considerable precision</u> from the printer  to print and Q-arm. Hence, with our equipment, the <u>**concept wouldn’t work despite theoretical promise.**</u>
- **Second design:** <u>**We moved to a simpler chopstick-like end effector that I designed in Autodesk Inventor**</u>. It relied on friction to grip some objects, and we chose to add a rough surface at the contact points to improve grip.
- **Fabrication and iteration:** I was in charge of getting the parts printed. Our design was <u>**iterated to deal with issues discovered**</u> when testing: adding a sponge for better grip, changing the sticks angle to be parallel to the ground among more (Figure 5).
- **My contribution:** I gave ideas for the iterations, developed and refined both CAD models, completed engineering drawings for the parts, and created an exploded view diagram. I also helped guide the design work.
- **What I learned:** This process taught me to <u>evaluate idealized calculations against real manufacturing limitations, and to treat prototyping as a way to expose problems that may not be obvious in a model.</u>

![*Figure 5, Front view of fixed part. We created a slanted edge on the left to match the slant of the hat. We added a rough edge of sponge to create friction. Side part sticking out is a rail just in case and object bounces left or right when picking up. Bottom is a suction cup to help pick up the bowl*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/image.png)

*Figure 5, Front view of fixed part. We created a slanted edge on the left to match the slant of the hat. We added a rough edge of sponge to create friction. Side part sticking out is a rail just in case and object bounces left or right when picking up. Bottom is a suction cup to help pick up the bowl*

![*Figure 6, Exploded view of final design mounted on the provided Q-arm platform with parts list.*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/image%201.png)

*Figure 6, Exploded view of final design mounted on the provided Q-arm platform with parts list.*

### Developing the Software

The team divided the user-interface functions for a program that supported sign-up, login, barcode-based product selection, order collection and summaries.

- **My contribution:** I developed the customer-summary function which turns a customer’s previous orders into a readable summary. I also <u>designed flowcharts</u> for the main program (Figure 7) and the object-pickup functions, helping outline how those parts of the system would be organized.
- **My customer summary function:** The function first <u>extracts the necessary info by searching `orders.csv`</u> — more info in ‘Extracting Information from CSV’ under skills. It then <u>**presents the results as a formatted receipt (Figure 8)**</u>, giving the customer a summary rather than requiring them to interpret individual records in the CSV file.
- **What I learned:** This task helped me practice <u>extracting relevant records from a CSV file</u>, <u>organizing data</u> in a two-dimensional list and <u>using that data to calculate a meaningful result</u>. I also learned the <u>importance of abstraction</u> when planning a program

![*Figure 7, Flow chart of main function I made*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/image%202.png)

*Figure 7, Flow chart of main function I made*

![*Figure 8, Example output of my customer summary function*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/57EA38B5-A2EF-4924-8AF0-58BF3C9702FC.png)

*Figure 8, Example output of my customer summary function*

### Programming the Q-arm

- **My contribution:** I primarily outlined the Q-arm motion programs and chose a <u>**modular structure by planning individual functions for repeated tasks**</u>.
- **Why modularity mattered:** Testing proved to be arduous because of Q-arm imperfections, leading to constant editing of position values. <u>**Separating the tasks into smaller functions made it easier and faster to tweak the individual portion’s numbers without reworking the entire program.</u>** Testing time was limited, so this efficient process was crucial.
- **Demonstration:** On December 7, we picked up the sponge, rook and D12 live. We also had videos of successful bottle and ramen-bowl pickups, but the live demonstration did not show all required objects being picked up. Some videos are at the side bar
- **What I learned:** Hardware behavior can introduce uncertainty that software alone cannot eliminate. Planning code in smaller sections helped us adapt to that uncertainty and reinforced the value of testing the physical mechanism and motion program together.

*Caption: The Q-arm picking up an object during testing or the final demonstration.*

![*Figure 1, image of our final prototype design mounted on to the Q-arm. The motor rotates the black gear which rotates the white gear, rotating the gray stick towards/away from the screwed-on white stick*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/image%203.png)

*Figure 1, image of our final prototype design mounted on to the Q-arm. The motor rotates the black gear which rotates the white gear, rotating the gray stick towards/away from the screwed-on white stick*

![*Figure 2, image of the Q-arm and object set up*](Robotic%20End%20Effector%20System%20P1%20ENGINEER%201P13/image%204.png)

*Figure 2, image of the Q-arm and object set up*

[https://app.notion.com](https://app.notion.com)

---

# Reflection

<aside>

I initially focused on developing a mechanism that could solve the problem in principle, but the syringe concept challenged my assumption that a promising idea would also be practical to manufacture and operate. The precision required from the printed parts and the Q-arm mattered as much as the concept itself. <u>**Moving to a simpler design taught me to consider fabrication and equipment limitations early, rather than treating them as details to resolve after choosing a design. Regardless, preemptively printing the syringe was a good idea because the problem was caught earlier.**</u>

The Q-arm’s overheating, imprecision and unexpected power-offs also showed me the value of designing software for change. Breaking motions into functions made individual sections easier to adjust when testing exposed problems. **<u>In future projects, I would continue using modular code and test important assumptions early, especially when hardware behavior is uncertain.</u>**

Our final demonstration was a <u>**partial success**</u>: we picked up three objects live and had videos of two others. This result reminded me that a design’s performance in earlier testing is not the same as demonstrating a complete, reliable system. <u>**Next time, I would leave more time to test the integrated design and prepare for the conditions of the final demonstration.**</u>

I am proud that I <u>**contributed across research, CAD, engineering drawings, programming, flowcharts and the report**</u>, but I also recognize that the project <u>**depended heavily on my input**</u>. I helped keep the team on track and supported members with deliverables, yet I <u>**should’ve engaged everyone**</u> earlier and <u>**invite more input**</u> before settling on a direction because they deferred to me. A broader range of ideas could lead to a stronger design and a smoother process.

</aside>