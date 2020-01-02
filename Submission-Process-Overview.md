![image](https://user-images.githubusercontent.com/28552312/71681121-bb321580-2d40-11ea-8c0d-a1d810268ea7.png)

[Source](https://mermaidjs.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbkEoKFVzZXIgU3VibWlzc2lvbikpXG5Ce3tDb2RhbGFiIEZyb250IEVuZH19XG5DKENsaWVudHNpZGUgSmF2YXNjcmlwdClcbkRbQ29kYWxhYiBBUEldXG5FW0NvZGFsYWIgQmFjayBFbmRdXG5Ge3tDb21wdXRlIFdvcmtlcn19XG5cbkEtLT5CXG5CLS0-Q1xuQy0tPkJcbkMtLT5EXG5ELS0-Q1xuRC0tPkVcbkUtLT5EXG5FLS0-fFJhYmJpdE1RfEZcbkYtLT58V2ViIFNvY2tldHMgJiBSZXN1bHRzfEUiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9fQ):
```
graph TD
A((User Submission))
B{{Codalab Front End}}
C(Clientside Javascript)
D[Codalab API]
E[Codalab Back End]
F{{Compute Worker}}

A-->B
B-->C
C-->B
C-->D
D-->C
D-->E
E-->D
E-->|RabbitMQ|F
F-->|Web Sockets & Results|E
```


# Overview:
- When making a submission to Codalab what is happening is through HTML you interact with client-side javascript and send a submission file along with proper details to an API point for submissions. 
- Once the API receives the new submission object, through the main Codalab back-end we fire off a Celery task through RabbitMQ. 
- This task is picked up by a Codalab v2 Compute Worker listening in on the associated RabbitMQ broker the submission was sent to and processing begins. 
- The compute worker begins execution by creating the container the submission will run in using the organizer specified docker image for the container, or the codalab v2 default. 
- Once the container is created, the scoring program and other necessary organizer and user supplied binaries are executed to produce results. While the submission is processing, communication back to the Codalab instance is possible through web-sockets. 
- Once the submission is done processing, it moves the output to the proper folders, and the compute worker posts these scores (if found) to the Codalab API. 
- From here, the submission is done processing and is marked as failed/finished. If at any part of the processing step (Scoring/Ingestion step of the submission) an exception is raised, the compute worker will halt and send all current output.


