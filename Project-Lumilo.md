# In-development detectors

## Conflict resolution (priority structure) across alerts 
i.e., for each student, if multiple alerts are active, show the highest priority one by default ... and if more than the maximum number of students have alerts active at the same time, decide which ones to show based on the priority structure
- Based on teacher policies (self-reported alert preferences): _________________________________________
- Best-guess based on analysis so far: Critical struggle > Idle > System misuse > Struggle > Student doing well
- Always show "invisible hand raises" if student makes a request (these appear next to [i.e., in addition to] the student's main indicator)

## Max. alerts to show at any one time, by default (not including "invisible hand raises")
- 4-5 (but appears best to make this teacher configurable)
____________________________________________________________________________

In general detector output is a comma-delimited string, where the first item is a boolean, and the next item is a string containing extra, potentially useful info for the teacher

## Teacher-requested alerts (Project Lumilo: student indicators)

### ( ❓ ) "Critical" struggle ('unproductive struggle' and/or frustrated student)
- **Examples of teachers' imagined response actions:**
    - Prioritize helping this student above others
    - Assess areas of difficulty to provide more targeted help
    - Help student directly
    - Pair student with a 'peer expert' who is expected to be doing well in the student's area of struggle
    - Pull student aside for a teacher-facilitated activity with one or more peers who are struggling in the same or similar areas
- **Potential operationalizations (composite detectors):**
    - [**critical-struggle**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/Critical_Struggle) := (wheel-spinning [on any skill]) **or** (help model: 'ask teacher for help' condition)
    - **critical-struggle** := (wheel-spinning [on any skill]) **or** (help model: 'ask teacher for help' condition) **or (frustrated-for-a-while [warning: system-specific, student-population-specific]) **or** (confused-for-a-while [warning: system-specific, student-population-specific])

            - Outputs: boolean, elapsed time

- **Potential detector components:**
    - **Wheel-spinning detectors**
        - **Wheel-spinning detector (simple - Beck and Gong, 2013)** 

                - Description:
                - Outputs: boolean

        - **Predictive wheel-spinning detector (Gong & Beck, 2015)** 

                - Description:
                - Outputs: boolean

        - **Predictive stability (Kaser, Klinger, & Gross, 2016)** 

                - Description:
                - Outputs: boolean

    - **Frustration detectors**
        - **Frustration detector** 

                - Description:
                - Outputs: boolean

    - **Confusion detectors**
        - **Frustration detector** 

                - Description:
                - Outputs: boolean

### ( ❔ ) Struggle (but not frustrated and not identifiably 'unproductive' struggle)
-  **Examples of teachers' imagined response actions:**
    - If student has not been in this state for a 'long enough time', infer that this may be beneficial struggle --> perhaps leave student alone.
    - Possibly perform a quick drill-down: assess whether student might benefit from teacher or peer's help (rather than being left to overcome struggle alone); assess areas of difficulty to provide more targeted help
    - Help student directly
    - Pair student with a 'peer expert' who is expected to be doing well in the student's area of struggle
    - Pull student aside for a teacher-facilitated activity with one or more peers who are struggling in the same or similar areas
- **Potential operationalizations (composite detectors):**
    - [**struggle**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/Struggle) := ('high' recent error rate) or ('high' number of errors on current problem)
    - [**struggle**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/Struggle) := ('high' recent error rate) or ('high' number of errors on current problem) or (help model: 'ask teacher for help' condition)

        - Outputs: boolean, elapsed time, boolean <hint avoidance>

- **Potential detector components:**
    - **High recent error rate (sliding window)** 

                - Free parameters: sliding window size, threshold to define a 'high' error rate
                - Outputs: boolean, "lots of errors"

    - **High number of errors on current problem** 

                - Free parameters: threshold to define a 'high' number of errors on a given problem
                - Outputs: boolean, "lots of errors"

    - **Help model has recently suggested: 'ask teacher for help'**

                - Description: [Uses Help Model (Aleven et al., 2006; 2015)]
                - Free parameters: "recency" threshold (e.g,. once in the past 5 attempts)
                - Outputs: boolean

    - **(Elaboration) frequent hint avoidance**  

                - Description: [Uses Help Model (Aleven et al., 2006; 2015)]
                - Free parameters: "frequency" threshold
                - Outputs: boolean


### ( 💤 ) Idle 
-  **Examples of teachers' imagined response actions:** teacher can attempt to diagnose cause of idleness and take action accordingly - e.g., 
    - if student seems to have 'simply gone off task', help direct student's attention back to the task at hand
    - if student seems to be idle due to reaching an impasse, help student overcome the struggle that led to idleness
    - if student is idle because of personal problems, offer emotional support and potentially excuse student from class activities for the day
- **Operationalization:**
    - [**idleness**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/Idle)

                - Free parameters: threshold for initially showing "idleness" alert 
                - Outputs: boolean, elapsed time [where time-elapsed might take on the values: ("> 25 s", "> 45 s", "> 1 min", "> 2 min", "> 5 min")]


### ( ⚠️ )  System "misuse" (formerly: "gaming", "hint misuse", and/or "careless error-making")
-  **Examples of teachers' imagined response actions:** diagnose what student is really doing and take action accordingly - e.g., 
    - tell student to stop misusing the system
    - if "misuse" arises from lack of interface knowledge (e.g., unaware of proper input format or the existence of a 'hint' button), help the student learn how to use the system properly
- **Potential operationalizations:**
    - [**System misuse**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/System_Misuse) := (frequent hint abuse) or (frequent gaming-the-system)
    - [**System misuse**] := (frequent hint abuse) or (frequent gaming-the-system) or (frequent carelessness)
                - Outputs: boolean
- **Potential detector components:**

    - **frequent hint abuse**  

                - Description: [Uses Help Model (Aleven et al., 2006; 2015)]
                - Free parameters: "frequency" threshold
                - Outputs: boolean

    - **frequent gaming-the-system**  

                - Cognitive gaming detector
                    - Description: [Uses Cognitive Gaming Detector (Baker et al., 2008)]
                    - Free parameters: "frequency" threshold
                    - Outputs: boolean

                - Luc's gaming detector
                    - Description: [Uses Luc's Gaming Detector (Paquette et al., 2015)]
                    - Free parameters: "frequency" threshold
                    - Outputs: boolean

        - **frequent carelessness**  

                - Description: [Uses carelessness detector (San Pedro et al., 2011)]
                - Free parameters: "frequency" threshold
                - Outputs: boolean

### ( 😃 )  Student is doing very well! 
-  **Examples of teachers' imagined response actions:** 
    - praise/reward the student
    - judge whether student is 'advanced' and should be moved to more challenging material than this ITS
    - judge whether the student might be 'cheating', and take action accordingly
- **Potential operationalizations (composite detectors or aggregators):**
    - [**moving_average**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/Student_Doing_Well) := proportion of correct attempts within the most recent K attempts is greater than or equal to N

                - Free parameters: size of recent attempt window K, threshold on proportion of correct attempts N in recent window of size K
                - Outputs: boolean

    - **Higher (average skill mastery) than 'most of' the class** 

                - Free parameters: what percentile defines "higher... than 'most of'"    
                - Outputs: boolean

    - **Greater # of skills mastered than 'most of' the class** 

                - Free parameters: what percentile defines "higher... than 'most of'"
                - Outputs: boolean

______________________________________________
## Teacher-requested communication channels

### ( ✋ ) Invisible hand raise
- **Examples of teachers' imagined response actions:**
    - Assess areas of difficulty to provide more targeted help
    - Help student directly
- **Operationalization**
    - [**IsRaisingHand**](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/HTML/Assets/Detectors/Lumilo/Invisible_Hand_Raise) 

            - Description: returns T if a student is raising their invisible hand, returns F otherwise
            - Outputs: boolean

______________________________________________
## Teacher-requested displays

### Student-level 'current problem'
-  **Examples of teachers' imagined response actions:**
    - ...
    - ...
- **Potential display update policies:**
    - ...
    - ...
- **Potential detector components:**
    - **__________________**  [link]
	    - Description:
	    - Outputs:
    - **__________________**  [link]
	    - Description:
	    - Outputs:

### Student-level 'areas of struggle'
-  **Examples of teachers' imagined response actions:**
    - ...
    - ...
- **Potential display update policies:**
    - ...
    - ...
- **Potential detector components:**
    - **__________________**  [link]
	    - Description:
	    - Outputs:
    - **__________________**  [link]
	    - Description:
	    - Outputs:

### Class-level 'low mastery, high practice'
-  **Examples of teachers' imagined response actions:**
    - ...
    - ...
- **Potential display update policies:**
    - ...
    - ...
- **Potential detector components:**
    - **__________________**  [link]
	    - Description:
	    - Outputs:
    - **__________________**  [link]
	    - Description:
	    - Outputs:

### Class-level 'common errors'
-  **Examples of teachers' imagined response actions:**
    - ...
    - ...
- **Potential display update policies:**
    - ...
    - ...
- **Potential detector components:**
    - **__________________**  [link]
	    - Description:
	    - Outputs:
    - **__________________**  [link]
	    - Description:
	    - Outputs:

______________________________________________
# ARCHIVE

## Error categorizers
[Documentation](https://github.com/d19fe8/CTAT-detector-plugins/tree/master/HTML/Assets/Detectors/error_categorizers)

## BKT models
[Documentation](https://github.com/d19fe8/CTAT-detector-plugins/tree/master/HTML/Assets/Detectors/bkt_models)

## Help-seeking models
[Documentation](https://github.com/d19fe8/CTAT-detector-plugins/tree/master/HTML/Assets/Detectors/help_models)

______________________________________________

[**Relevant literature**](https://github.com/d19fe8/CTAT-detector-plugins/wiki/Relevant-literature)
