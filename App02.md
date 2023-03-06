# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
### UML Class Diagram
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
|01 | Underweight min | cm = 176.5, kg = 0 | BMI = 0 | 0 | Error message |
|02 | Underweight max (cm and kg) | cm = 176.5, kg = 57.6| Underweight | Underweight | ok |
|03 | Healthy min (cm and kg) | cm = 176.5, kg = 57.63 | Healthy | Underweight | ok |
|04 | Healthy max (am and kg) | cm = 176.5, kg = 77.54 | Healthy | Healthy | ok |
|05 | Overweight min (cm and kg) | cm = 176.5, kg = 77.857 | Overweight | Overweight | ok |
|06 | Overweight max (cm and kg) | cm = 176.5, kg =93.11 | Overweight | Overweight | ok |
|07 | Obese min (and cm kg) | cm = 176.5, kg = 93.15 | Obese | Obese | ok |
|08 | Underweight min (cm and lbs)| cm = 176.5, lbs = 0 | BMI = 0 | 0 | Error message |
|09 | Underweight max (cm and lbs) | cm = 176.5, lbs = 126.9863 | Underweight | Underweight | Accurate |
|10 | Healthy min (cm and lbs) | cm = 176.5, lbs = 127.0524 | Healthy | Healthy | ok |
|11 | Healthy max (cm and lbs) | cm = 176.5, lbs = 170.94644 | Healthy| Healthy | ok |
|12 | Overweight min (cm and lbs) | cm = 176.5, lbs = 171.645303 | Overweight | Overweight |  |
|13 | Overweight max (cm and lbs) | cm = 176.5, lbs = 205.27241 | Overweight | Overweight | ok |
|14 | Obese min (cm and lbs) | cm = 176.5, lbs = 205.3606 | Obese | Obese | ok |
|15 | Underweight min (cm and st)| cm = 176.5, st = 0 | BMI = 0 | 0 | Error message |
|16 | Underweight max (cm and st) | cm = 176.5, st = 9.070447| Underweight | Underweight | Accurate |
|17 | Healthy min (cm and st) | cm = 176.5, st = 9.07517155| Healthy | Healthy | ok |
|18 | Healthy max (cm and st) | cm = 176.5, st = 12.2104599| Healthy| Healthy | ok |
|19 | Overweight min (cm and st) | cm = 176.5, st = 12.26037882| Overweight | Overweight | ok |
|20 | Overweight max (cm and st) | cm = 176.5, st =14.6623152| Overweight | Overweight | ok |
|21 | Obese min (cm and st) | cm = 176.5, st = 14.6686141| Obese | Obese | ok |
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement - Combine feet and inches because rarely do people measure themselves seperatly.
2. Limitation - Sizes are limited to the max size of the double data type.
3. Improvement - Make the end more user friendly my seperating irrelivent parts.
4. Extension - Combine with App1
5. Extension - Add an option to select the prefered units (metric or imperial).