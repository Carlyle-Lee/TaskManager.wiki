### Release Note  
[English](https://github.com/iqiyi/TaskManager/wiki/ReleaseNote-EN)  
[中文](https://github.com/iqiyi/TaskManager/wiki/ReleaseNote-CN)


### Quick Access：
```  Java
dependencies {
    implementation 'com.iqiyi.taskmanager:taskmanager:1.3.5'
}

```

###简单任务提交
```Java
        TM.postAsync(Runnable); // To run on background thread
        TM.postAsyncDelay(Runnable);
        TM.postSerial(Runnable  , String groupName);// Runnable of same group will run in FIFO order.
        TM.postUI(Runnable); // To run on UI thread.
        TM.postUIDelay(Runnable, int delay);// 

//declair a new task to run on background thread.
 new Task(){

            @Override
            public void doTask() {

            }
        }.postAsync();


```


![img](pic/task_class.png)
![img](pic/task_apis.png)
![img](pic/task_management.png)
![img](pic/event_dispatch.png)


### API

* [TaskManagerConfig](https://github.com/iqiyi/TaskManager/wiki/TaskManagerConfig)
* [Task](https://github.com/iqiyi/TaskManager/wiki/Task)
* [EventTask](https://github.com/iqiyi/TaskManager/wiki/EventTask)
* [TickTask](https://github.com/iqiyi/TaskManager/wiki/TickTask)
* [ParallelTask](https://github.com/iqiyi/TaskManager/wiki/ParallelTask)
* [TM](https://github.com/iqiyi/TaskManager/wiki/TM)
* [RunnableTask](https://github.com/iqiyi/TaskManager/wiki/RunnableTask)