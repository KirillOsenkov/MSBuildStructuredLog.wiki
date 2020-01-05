The log viewer has several features to display the timing data to aid with build performance investigations.

Append `$time` to the search query for tasks, targets or projects to sort the results by duration descending:

![image](https://user-images.githubusercontent.com/679326/71756960-7349e600-2e47-11ea-890f-ba738355f13b.png)

The log displays the top 10 most expensive tasks (total duration):

![image](https://user-images.githubusercontent.com/679326/71756980-8fe61e00-2e47-11ea-8da9-277a915af87c.png)

Hovering over each task duration also shows the start time and end time:

![image](https://user-images.githubusercontent.com/679326/71757006-a2f8ee00-2e47-11ea-8c5e-c388e87343bf.png)

The timeline view provides a birds-eye overview of most expensive targets and tasks. For multicore builds it displays each build node in a separate column.

![image](https://user-images.githubusercontent.com/679326/71757038-d0459c00-2e47-11ea-8a97-95ece5ee3242.png)

Press SPACE or double-click on the Detailed Summary node to get the full text output of the MSBuild Detailed Summary log:
![image](https://user-images.githubusercontent.com/679326/71773563-ee78ce00-2f13-11ea-888d-03f6c0b200bf.png)