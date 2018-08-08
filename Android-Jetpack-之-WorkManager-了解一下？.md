# Android Jetpack 之 WorkManager 了解一下？

google在2018年的I/O大会上发布了Jetpack，这是一个一些列组件的集合，它的出现非常有指导意义，包括4大方面的内容：
![jetpack](https://github.com/bringogo/myblog/blob/master/pics/jetpack/jetpack.png)
> * Foundation
> * Architecture
> * UI
> * Behavior

每一项都包括几个库，先来了解下Architecture里的WorkManager库，目前最新版本是1.0.0-alpha06。

## WorkManager介绍
from [developer.android](https://developer.android.com/topic/libraries/architecture/workmanager):
> The WorkManager API makes it easy to specify deferrable, asynchronous tasks and when they should
run. These APIs let you create a task and hand it off to WorkManager to run immediately or at an
appropriate time. For example, an app might need to download new resources from the network from
time to time. Using these classes, you can set up a task, choose appropriate circumstances for it
to run (like "only while device is charging and online"), and hand it off to WorkManager to run
when the conditions are met. The task is still guaranteed to run, even if your app is force-quit
or the device is rebooted.

就是说可以让 异步task在指定的合适时间里在后台线程以指定的模式执行，task可以组合，并且保证一定会被执行，即使app被退出或设备被重启。
听起来是不是很牛掰~

想想一些case：
* 上传log、图片、视频数据
* 周期性同步数据
* 后台处理数据

都是需要在后台在合适条件下默默处理。

其实在Android6.0开始就有JobScheduler，在低版本也有firebase及alarm service可以做类似的事，但是因为android开源、版本不同
及各种情况，还有新android版本里持续增加对电池开销的控制，开发者需要综合考虑这些情况，想做好其实不简单。
google终于意识到了复杂性，提出了WorkManager来整合这些。

### 一些重要类及概念
1. Worker：一个抽象类，继承它做task的真正工作，只需要实现doWork()
2. WorkRequest：一个抽象类，代表一个单独的task，在WorkRequest实例里指定用哪一个Worker类执行task，并且可以指定在
什么情况下执行（Constraints），有2个线程的子类：OneTimeWorkRequest（一次性的请求） 和 PeriodicWorkRequest（重复性的请求）。
3. WorkManager：一个抽象类，请求并管理WorkRequest。实现类是WorkManagerImpl。
4. WorkStatus：包含一个task的一些信息，WorkManager给每个WorkRequest绑定了一个LiveData，LiveData里包含WorkStatus，
可以observe LiveData类观察task执行情况。
5. WorkContinuation：一个抽象类，可以链式组合OneTimeWorkRequest。

类图：
![classes](https://github.com/bringogo/myblog/blob/master/pics/workmanager/WorkManager_Classes.png)

### 典型的用法 略 see[developer.android](https://developer.android.com/topic/libraries/architecture/workmanager)
google sample里有用OneTimeWorkRequest做的[demo](https://github.com/googlesamples/android-architecture-components/tree/master/WorkManagerSample)

### 一个用PeriodicWorkRequest的demo
做一个周期性task，打印 "PeriodicWorker  doWork  thread"
```
public class PeriodicRequestActivity extends AppCompatActivity {

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Log.i("lbtest", "PeriodicRequestActivity  onCreate");
        scheduleWork();
    }

    private void scheduleWork() {
        PeriodicWorkRequest.Builder photoCheckBuilder =
                new PeriodicWorkRequest.Builder(PeriodicWorker.class,
                        MIN_PERIODIC_INTERVAL_MILLIS, TimeUnit.MINUTES);
        
        Constraints constraints = new Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build();
        
        PeriodicWorkRequest work = photoCheckBuilder
                .setConstraints(constraints)
                .setBackoffCriteria(BackoffPolicy.LINEAR, 1, TimeUnit.MINUTES)
                .build();
        
        Log.i("lbtest", "PeriodicRequestActivity  to enqueue thread:"+Thread.currentThread().toString());
        WorkManager.getInstance().enqueue(work);
    }
}
```

```
public class PeriodicWorker extends Worker {
    @NonNull
    @Override
    public Result doWork() {
        Log.i("lbtest", "PeriodicWorker  doWork  thread:"+Thread.currentThread().toString());
        return Result.RETRY;
    }
}
```

在小米MI 5X Android7.1.2运行结果：
```
08-08 14:52:30.271 12615-12615/com.example.background I/lbtest: PeriodicRequestActivity  onCreate
08-08 14:52:30.273 12615-12615/com.example.background I/lbtest: PeriodicRequestActivity  to enqueue thread:Thread[main,5,main]
08-08 14:52:35.364 12615-12660/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
连按back键退出app
08-08 14:54:16.875 12615-12709/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-2,5,main]
等了好久也米有log
点击桌面app icon激活app，不进该activity
08-08 15:19:28.664 12615-12991/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-3,5,main]
08-08 15:23:19.380 12615-13041/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-4,5,main]
08-08 16:48:40.401 12615-12660/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
杀死app
再米有没有log了
```
似乎没有按预期的周期性执行，写错了吗？ github上也有抱怨这个[bug](https://github.com/googlecodelabs/android-workmanager/issues)
但是几乎都没有回复。

**总结：**
>* 小米手机能在back键退出app后执行一次任务
>* 重新激活app能使任务继续执行，但是执行的间隔不是如逾期那样
>* 杀死进程，任务不执行了


在模拟器Pixel Android8.1（Google play）上运行结果：
```
08-08 05:33:52.076 26168-26168/com.example.background I/lbtest: PeriodicRequestActivity  onCreate
08-08 05:33:52.175 26168-26168/com.example.background I/lbtest: PeriodicRequestActivity  to enqueue thread:Thread[main,5,main]
08-08 05:33:53.291 26168-26299/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
08-08 05:35:01.861 26168-27142/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-2,5,main]
back键退出app
08-08 05:37:01.937 26168-28611/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-3,5,main]
08-08 05:40:02.005 26168-26299/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
在任务列表里杀死app
08-08 05:46:39.144 751-771/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
08-08 05:54:39.174 751-7652/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-2,5,main]
08-08 06:03:48.444 751-14725/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-3,5,main]
在settings里 force stop
点击app icon启动app，不进该activity
08-08 06:30:58.150 19083-19107/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
08-08 06:32:08.710 19083-19998/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-2,5,main]
08-08 06:34:48.477 19083-21944/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-3,5,main]
08-08 06:37:55.825 19083-19107/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-1,5,main]
08-08 06:41:55.906 19083-19998/com.example.background I/lbtest: PeriodicWorker  doWork  thread:Thread[pool-1-thread-2,5,main]
```

**总结：**
>* 比小米真机效果好~~
>* 用back键退出app，任务能继续执行（进程没被杀死）
>* 在任务列表里杀死app，任务能继续执行（进程没被杀死）
>* 在settings里 force stop 进程，任务不执行了（进程被杀）
>* 启动进程，任务继续执行，即使没有重新schedule


## 原理简要分析
上面的类图：
![classes](https://github.com/bringogo/myblog/blob/master/pics/workmanager/WorkManager_Classes.png)

### WorkManager初始化
WorkManager是abstract类，实现类是WorkManagerImpl，通过WorkManager.getInstance()就是调用了
WorkManagerImpl.getInstance()：
```
    @RestrictTo(RestrictTo.Scope.LIBRARY_GROUP)
    public static @Nullable WorkManagerImpl getInstance() {
        synchronized (sLock) {
            if (sDelegatedInstance != null) {
                return sDelegatedInstance;
            }

            return sDefaultInstance;
        }
    }
```
这里sDelegatedInstance应该是null，而sDefaultInstance也是null，sDefaultInstance只能被initialize()初始化，
看源码只有WorkManager.initialize()调用，如果外部不手动调用这个initialize，那么库里有个继承自ContentProvider的
WorkManagerInitializer在onCreate()时会调用。

这个WorkManagerInitializer是怎么被启动的呢，可以下载[aar包](https://mvnrepository.com/artifact/android.arch.work/work-runtime/1.0.0-alpha06)
看看，用AS打开发现在Manifest.xml里定义了：
```
<provider
    android:name="androidx.work.impl.WorkManagerInitializer"
    android:authorities="${applicationId}.workmanager-init"
    android:exported="false"
    android:multiprocess="true" />
```
在build apk时被合并到app 的manifest里。
在app启动时，会解析AndroidManifest.xml，通过PackageParser.parseProvider()解析出WorkManagerInitializer这个
ContentProvider的配置信息，并调用ContentProvider.attachInfo()，从而调ContentProvider.this.onCreate()，这样
WorkManagerInitializer被初始化，从而初始化了WorkManager。

**借鉴：
考虑用ContentProvider来初始化组件；
借鉴WorkManager、WorkManagerImpl、WorkManagerInitializer的工作方式。**

### WorkContinuation
实现类WorkContinuationImpl，看下属性列表能了解大概能力：
```
    private final WorkManagerImpl mWorkManagerImpl;
    private final String mName;
    private final ExistingWorkPolicy mExistingWorkPolicy;
    private final List<? extends WorkRequest> mWork;
    private final List<String> mIds;  // WorkRequest的id列表
    private final List<String> mAllIds;  // 包括父WorkRequest列表的id列表
    private final List<WorkContinuationImpl> mParents;  // 父WorkRequest列表关联的WorkContinuationImpl列表
```
通过then()方式造链，new 一个新的WorkContinuationImpl，并把自己作为parent：
```
    @Override
    public @NonNull WorkContinuation then(List<OneTimeWorkRequest> work) {
        // TODO (rahulrav@) We need to decide if we want to allow chaining of continuations after
        // an initial call to enqueue()
        return new WorkContinuationImpl(mWorkManagerImpl,
                mName,
                ExistingWorkPolicy.KEEP,
                work,
                Collections.singletonList(this));
    }
```
通过enqueue()将当前WorkContinuation放到WorkManager创建的BackgroundThread里：
```
    @Override
    public void enqueue() {
        // Only enqueue if not already enqueued.
        if (!mEnqueued) {
            // The runnable walks the hierarchy of the continuations
            // and marks them enqueued using the markEnqueued() method, parent first.
            mWorkManagerImpl.getTaskExecutor()
                    .executeOnBackgroundThread(new EnqueueRunnable(this));
        } else {
            Log.w(TAG, String.format("Already enqueued work ids (%s)", TextUtils.join(", ", mIds)));
        }
    }
```

### Schedulers
当EnqueueRunnable被run起来就会调用Schedulers.schedule()，这里会有WorkDatabase操作，继而调用
scheduler.schedule(eligibleWorkSpecsArray)。这里的scheduler其实是WorkManagerImpl.getSchedulers()里
调用Schedulers.createBestAvailableBackgroundScheduler()生成的。
```
createBestAvailableBackgroundScheduler()片段：

    static @NonNull Scheduler createBestAvailableBackgroundScheduler(
            @NonNull Context context,
            @NonNull WorkManagerImpl workManager) {

        if (Build.VERSION.SDK_INT >= WorkManagerImpl.MIN_JOB_SCHEDULER_API_LEVEL) {
            scheduler = new SystemJobScheduler(context, workManager);
            setComponentEnabled(context, SystemJobService.class, true);
            Log.d(TAG, "Created SystemJobScheduler and enabled SystemJobService");
        } else {
            try {
                scheduler = tryCreateFirebaseJobScheduler(context);
                enableFirebaseJobService = true;
                Log.d(TAG, "Created FirebaseJobScheduler");
            } catch (Exception e) {
                // Also catches the exception thrown if Play Services was not found on the device.
                scheduler = new SystemAlarmScheduler(context);
                enableSystemAlarmService = true;
                Log.d(TAG, "Created SystemAlarmScheduler");
            }
        }

        try {
            Class firebaseJobServiceClass = Class.forName(FIREBASE_JOB_SERVICE_CLASSNAME);
            setComponentEnabled(context, firebaseJobServiceClass, enableFirebaseJobService);
        } catch (ClassNotFoundException e) {
            // Do nothing.
        }

        return scheduler;
    }
```
**这里根据sdk版本和scheduler服务存在与否启动了合适的job scheduler，有代表JobScheduler的SystemJobScheduler、
基于google service套件的FirebaseJobScheduler、基于alarm service的SystemAlarmScheduler。**


### WorkManager.enqueue(WorkRequest)
其实就是创建一个WorkContinuationImpl实例，并enqueue()

### 如何通过scheduler安排task执行的
对于SystemJobScheduler如何安排task执行，需要单独拉出来一篇，TBD。

对于SystemAlarmScheduler如何安排task执行，在以上类图里已经标注了大概路径：
通过 CommandHandler、SystemAlarmService、DelayMetCommandHandler、ConstraintsCommandHandler、
SystemAlarmDispatcher、Processor、WorkerWrapper、Worker来复杂调用执行的。

### 如何observe WorkStatus
通过WorkManager.getStatusById()、getStatusByTag()等一些接口都可以，返回LiveData<WorkStatus>，注意是一个LiveData哦 ：)
```
    @Override
    public @NonNull LiveData<WorkStatus> getStatusById(@NonNull UUID id) {
        WorkSpecDao dao = mWorkDatabase.workSpecDao();
        LiveData<List<WorkSpec.WorkStatusPojo>> inputLiveData =
                dao.getWorkStatusPojoLiveDataForIds(Collections.singletonList(id.toString()));
        return LiveDataUtils.dedupedMappedLiveDataFor(inputLiveData,
                new Function<List<WorkSpec.WorkStatusPojo>, WorkStatus>() {
                    @Override
                    public WorkStatus apply(List<WorkSpec.WorkStatusPojo> input) {
                        WorkStatus workStatus = null;
                        if (input != null && input.size() > 0) {
                            workStatus = input.get(0).toWorkStatus();
                        }
                        return workStatus;
                    }
                });
    }
```
这里借助WorkDatabase（Room database）持久化了work的信息，所以这些task才有如google所说的顽强生命力。
其中LiveDataUtils.dedupedMappedLiveDataFor()就是
>Creates a new {@link LiveData} object that maps the values of {@code inputLiveData} using
{@code mappingMethod} on a background thread, but only triggers its observers when the mapped
values actually change.

## 借鉴 & 适用场景
**借鉴：**
* 考虑用ContentProvider来初始化组件
* 借鉴WorkManager、WorkManagerImpl、WorkManagerInitializer的工作方式
* WorkContinuation的链式实现方式
* 架构设计

**WorkManager适用场景：**
上面的测试结果表明，在实际设备上，workmanager对于周期性任务的支持不是那么理想，也许跟设备、系统版本、库的实现有关。
需要持续观察库的更新看是否有改善。
但是WorkManager还是非常强大的，可以做很多有意思的事：
* 后台上传log、图片、视频数据
* 周期性同步数据
* 需要考虑在某些条件下才能做任务，如电池电量多少、是否充电、是否联网等
* 后台处理数据
* 替代service

