### Release Note  
[English](https://github.com/iqiyi/TaskManager/wiki/ReleaseNote-EN)  
[中文](https://github.com/iqiyi/TaskManager/wiki/ReleaseNote-CN)


### Quick Access：
*We are now trying to release to jcenter. Right now you may access from bintray*
```  Java
allprojects {
    repositories {
        maven {
            url 'https://dl.bintray.com/iqiyi-shanghai/aar/'
        }
        google()
        jcenter()
        mavenCentral()
    }
}

dependencies {
    implementation 'com.iqiyi.taskmanager:taskmanager:1.3.5'
}

```



### API

* [TaskManagerConfig](https://github.com/iqiyi/TaskManager/wiki/TaskManagerConfig)
* [Task](https://github.com/iqiyi/TaskManager/wiki/Task)
* [EventTask](https://github.com/iqiyi/TaskManager/wiki/EventTask)
* [TickTask](https://github.com/iqiyi/TaskManager/wiki/TickTask)
* [ParallelTask](https://github.com/iqiyi/TaskManager/wiki/ParallelTask)
* [TM](https://github.com/iqiyi/TaskManager/wiki/TM)
* [RunnableTask](https://github.com/iqiyi/TaskManager/wiki/RunnableTask)