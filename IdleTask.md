### IdleTask
@Unsafe need more test.  Modified in 1.3.6 to support new feature.

Task will be running when idle. If IdleTask is declared to run on UI thread, this task will be running when UI thread is idle.  If this task is to run on background threads, this task will be running when TM thread pool is not so busy.  
若把任务提交到主线程，任务将在主线程闲时执行。若把任务提交到子线程，任务将在TM线程池相对空闲的时候执行。

``` Java
// post task to UI thread
new IdleTask(){
            @Override
            public void doTask() {

            }
        }.postUI();


// post task to non-UI thread
new IdleTask(){
            @Override
            public void doTask() {

            }
        }.postAsync();

```


