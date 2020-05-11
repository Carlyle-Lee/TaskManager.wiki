***public ParallelTask setTimeOut(int timeOut)***  
Set how much time current thread is going to wait for other thread to join;

***public ParallelTask addSubTask(Runnable run)***  
Add a sub task to run;

***public ParallelTask addSubTask(Task task)***  
Add a sub task to run;

***public void execute()***  
Start parallel task running. Current thread will wait all child tasks to finish with some time out by setting. (<=0 , will wait until all tasks finished.)


``` Java

new ParalleTask()
        .addSubTask(new Runnable() {
            @Override
 public void run() {
                appendEventBusIndexStub0();
            }
        })
        .addSubTask(new Runnable() {
            @Override
 public void run() {
                appendEventBusIndexStub1();
            }
        })
        .addSubTask(new Runnable() {
            @Override
 public void run() {
                appendEventBusIndexStub2();
            }
        })
        .addSubTask(new Runnable() {
            @Override
 public void run() {
                appendEventBusIndexStub3();
            }
        })
        .execute();
```  
