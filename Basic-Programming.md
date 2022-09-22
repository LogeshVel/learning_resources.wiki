# Concurrency


Consider you are given a task of singing and eating at the same time. At a given instance of time either you would sing or you would eat as in both cases your mouth is involved. So in order to do this, you would eat for some time and then sing and repeat this until your food is finished or song is over. So you performed your tasks concurrently.

![image](https://user-images.githubusercontent.com/69865283/191718643-22f811a1-b08a-4cfa-93e5-182a12b26e9e.png)

Concurrency means executing multiple tasks at the same time but not necessarily simultaneously. In a concurrent application, two tasks can start, run, and complete in overlapping time periods i.e Task-2 can start even before Task-1 gets completed.

In the computer science world, the way how concurrency is achieved in various processors is different. In a single core environment (i.e your processor is having a single core), concurrency is achieved via a process called [context-switching](http://www.linfo.org/context_switch.html). If its a multi-core environment, concurrency can be achieved through parallelism.

![image](https://user-images.githubusercontent.com/69865283/191718704-5dd27ab6-b9c5-4374-bd01-313ff1ee43ef.png)

Execution of tasks in a single core environment. Tasks are context switched between one another.