![CTAT Analytics](https://github.com/d19fe8/CTAT-detector-plugins/blob/master/CTATMeetsLearningAnalytics_GIT.png)
___
**Try building your own real-time dashboard using this guide (live document):**  
[\[link\]](https://docs.google.com/document/d/1irGzgmuuHgFhWENgWAdYaXeMdWN3MnzVe4dy6d3Gkyk/edit?usp=sharing)  

**Check out the official Cognitive Tutor Authoring Tools (CTAT) wiki to learn how to author your own intelligent tutoring systems:**  
https://github.com/CMUCTAT/CTAT/wiki

___
## Upcoming features

- **Integrated detector development and testing tools**

## Recently added features

- **A cure for detector amnesia: Working initialization of detectors from TutorShop**

- **AggHouse: aggregator API**

- **Detector update tutor state --> enable inner loop adaptivity based on detectors** (already implemented, but currently disabled)

## Most stable detectors

In general, detectors in this repository are currently still under development! Detectors that are currently most stable are:

- **current-step error count**
	- Description: keeps a running count of attempts on each step in an interface
	- Outputs: the running count of attempts on **the most recent step the student has worked on** (e.g., if a student has tried 30 times on a particular interface element, the output will be "30")

- **stagnation**
	- Description: outputs alerts in response to fixed, user-specified thresholds on student idle time
	- Outputs: custom message after each specified time-interval (e.g., "idle for more than 30 seconds", "idle for more than 1 minute", "idle for more than 2 minutes")
