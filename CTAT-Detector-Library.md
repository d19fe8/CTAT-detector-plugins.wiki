## Example detectors 

The detectors below can be found [here](https://github.com/d19fe8/CTAT-detector-plugins/tree/master/HTML/Assets/Detectors/Adaptivity).

Note: more pre-existing detectors may be available upon request, so if you're interested in a particular detector that you do not find here, please ask!

- **current-step error count**

        - Description: keeps a running count of attempts on each step in a tutor interface
        - Outputs: the running count of attempts on **the most recent step the student has worked on** 
            - (e.g., if a student has tried 30 times on a particular interface element, the output will be "30")

- **Help model** (variant: prefer that student attempts step first, before asking for a hint)

         - Description: [A variant of the Help Model from Vincent Aleven, Bruce McLaren, Ido Roll, et al., (e.g., see Aleven et al., 2006; 2015)]
         - Free parameters: note that this demo version currently has some free parameters that **have not been tuned carefully according to log data or theory (e.g., thresholds on the duration that must elapse between attempts in the tutor in order for an attempt to be flagged as "deliberate")
         - Outputs: strings representing assessments of students' help-seeking behavior (e.g., hint avoidance, non-deliberate attempts, hint abuse, as well as 'acceptable' and 'preferred' hint-use according to a normative model of hint use)

- **idle**

        - Description: outputs alerts in response to fixed, user-specified thresholds on student idle time
        - Outputs: custom message after each specified time-interval 
                - the current format is a comma-delimited string, where the first element is a boolean stating whether the student is over some author-specified idle-time threshold, and the second is one of a set of author-specified milestone times that the student has exceeded 
                    - (e.g., "0, > 0 s" indicates that the student is not considered idle for long enough to trigger an event/alert, and "1, > 1 min" indicates that the student has been idle for long enough... specifically: the student has been idle for more than 1 minute)