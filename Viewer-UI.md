# Grayed out targets

A grayed out target means that:
 * a target has no children or all children are messages (no other targets or tasks)
 * a condition on the target evaluated to false, so the target didn't execute
 * a target execution was skipped because all the inputs were up-to-date
 * all children elements (such as other targets and tasks) are grayed out

If a target is skipped there will usually be a grayed out message underneath:
![Target skipped message](https://user-images.githubusercontent.com/679326/79506019-2818a500-7fea-11ea-834b-ad0d29680309.png)