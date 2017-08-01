As a case study for the uses of Python provenance, I tested the provenance translation tool on a Python script written by a fellow REU student. His script analyzes data collected by sensors in real time. Due to lack of time, I applied my program to his script, rather than teaching him how to use the tool.

Script: sap_flow in eep-usecases/noWorkflow/scripts

Open /python_prov/sap_flow.json in DDG Explorer
https://youtu.be/Poq1S4nYpYY

[![Tutorial](https://img.youtube.com/vi/Poq1S4nYpYY/0.jpg)](https://www.youtube.com/watch?v=Poq1S4nYpYY "sensors DDG")

Here are a few observations:

1. Because his program collects and analyzes data as it is being collected, he uses a “while True” loop as an action listener. This was very different from the anticipated use case for python provenance. Provenance is usually collected from a script that analyzes a static dataset. When a new dataset is obtained, the script stops and is reapplied to the next instance. 

The provenance translation tool relies on noWorkflow finishing the execution of a script. When “now list” is run, the start and end times both need to exist. Therefore, I needed to alter the structure of his code so that I could use the provenance translation tool. I switched the while loop to check the status of a variable, and switched that variable to False after a single loop.

If provenance is to be collected from programs that are constantly updating, a better method is needed. I think information is lost when only a single iteration is executed. I did not have sufficient knowledge of how his script works to manipulate it any more. It would be interesting to write my own continuous script and consider how to collect provenance from it while it was running. 

2. Still, even with a single iteration (and condensed for loops and functions) there were too many process nodes for the provenance to be very useful. Therefore, granularity options for Python would be an area for future research.

3. We developed the tools for the systems that we were using. He uses Windows, I use a Mac. Both tools need to be made more flexible to work on both systems. I had to make many changes so that the relative file paths he wrote would work on Mac. Then, I had put his script into a scripts directory in the project folder, so that his script would work with the provenance tool.

Similarly, the relative filepaths for the provenance tool also need to be more flexible, to allow for different directory layouts. I tested my program using the standard data-scripts-results design, but this is not regularly used. I think the program should be more flexible to allow for variations from this design. 