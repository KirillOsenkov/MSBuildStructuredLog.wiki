The log viewer has several features to display the timing data to aid with build performance investigations.

Append `$time` to the search query for tasks, targets or projects to sort the results by duration descending:

![image](https://user-images.githubusercontent.com/679326/71756960-7349e600-2e47-11ea-890f-ba738355f13b.png)

You can also append `$start` and/or `$end` to show start or end times of results:
![image](https://user-images.githubusercontent.com/679326/179848088-adfa3b3e-75fd-4479-8acf-eaf507f7c695.png)

The log displays the top 10 most expensive tasks (total duration):

![image](https://user-images.githubusercontent.com/679326/71756980-8fe61e00-2e47-11ea-8da9-277a915af87c.png)

Hovering over each target or task duration also shows the start time and end time:

![image](https://user-images.githubusercontent.com/679326/71757006-a2f8ee00-2e47-11ea-8c5e-c388e87343bf.png)

You can also right-click on a project, target or task and choose "Show time and duration":
![image](https://user-images.githubusercontent.com/679326/179847593-a47ecd9a-cbdf-418e-b27c-c978558c0c15.png)

The timeline view provides a birds-eye overview of most expensive targets and tasks. For multicore builds it displays each build node in a separate column. In the timeline view the time flows from top to bottom and each column is an MSBuild worker node process.

![image](https://user-images.githubusercontent.com/679326/71757038-d0459c00-2e47-11ea-8a97-95ece5ee3242.png)

There's also a Tracing tab where time flows from left to right:
![image](https://user-images.githubusercontent.com/679326/179847788-a1a153c1-e7ec-45c1-b0be-ddd6762d1b20.png)

Press SPACE or double-click on the Detailed Summary node to get the full text output of the MSBuild Detailed Summary log:
![image](https://user-images.githubusercontent.com/679326/71773563-ee78ce00-2f13-11ea-888d-03f6c0b200bf.png)

You can specify `start<"2023-11-23 11:30:54.579"`, you can use `start` or `end` to filter for projects, targets and tasks that start or end before (`<`) or after (`>`) the given timestamp. The timestamp needs to be in quotes. You can get the timestamp by right-clicking a project, target or task and choosing "Show time and duration" from the context menu.