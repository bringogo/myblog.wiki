## 并行执行或多个请求项目并最后通知所有执行都已完成

分别在子线程并行通知请求项目可以被执行，并最后在主线程通知所有请求已完成，用mergeArray操作符。

**适用场景举例：**

一个页面需要请求多个接口，等所有接口的数据都返回了再合并处理刷新UI。

**使用mergeArray操作符：**

merge图解（摘自网上）：
![merge](https://github.com/bringogo/myblog/blob/master/pics/rx/rxjava_merge.png)

**代码：**
```
public class Merger {
    private AtomicInteger count;

    /**
     * callback接口，用于通知对项目执行操作与merge的完成
     */
    public interface Callback {
        /**
         * 通知'项目可以被执行操作'，运行在子线程。
         *
         * @param item  通过{@link #merge(List, Callback)}传递进来的item
         * @param lock  锁对象，需要执行操作之后（成功或者失败）都需要执行lock.notify()
         */
        void doWork(Object item, Object lock);

        /**
         * 通知'所有项目都被执行完'，即merge操作完成，运行在主线程
         */
        void onComplete();
    }

    /**
     * 请求merge多个项目并通过callback通知执行操作与完成
     *
     * <p>当回调{@link Callback#doWork(Object, Object)}时，请根据项目实例执行操作，
     * 并在请求成功或者失败时通过Object.notify()。
     *
     * <p>当所有的项目都被执行完成后，{@link Callback#onComplete()}会被回调。
     *
     * @param items 项目列表
     * @param callback merge回调
     */
    @SuppressLint("CheckResult")
    public void merge(@NonNull final List<Object> items, @NonNull final Callback callback) {
        if (items == null || items.size() <= 0 || callback == null) {
            return;
        }

        int size = items.size();
        count = new AtomicInteger(size);
        Observable[] observables = new Observable[size];

        // 遍历项目列表形成Observable数组并指定运行在io线程
        for (int i = 0; i < size; i++) {
            final Object item = items.get(i);
            Observable observable = Observable.create(new ObservableOnSubscribe<Object>() {
                @Override
                public void subscribe(ObservableEmitter<Object> emitter) throws Exception {
                    synchronized (item) {
                        // 通知该项目可以被执行了，复用request作为lock
                        callback.doWork(item, item);
                        // 等待request被执行完毕，并获得notify
                        item.wait();
                    }
                    emitter.onNext(new Object());
                    count.decrementAndGet();
                }
            });
            observables[i] = observable.subscribeOn(Schedulers.io());
        }

        // merge Observable列表并在所有操作执行完毕后通知'完成'
        Observable.mergeArray(observables)
                .observeOn(AndroidSchedulers.mainThread())
                .subscribe(new Consumer<Object>() {
                    @Override
                    public void accept(Object o) throws Exception {
                        if (count.get() == 0) {
                            callback.onComplete();
                        }
                    }
                });
    }
}
```


**上面例子可以这样调用：**
```
public class DataSource {
    private DataA dataA;
    private DataB dataB;

    public void request() {
        Merger merger = new Merger();

        ArrayList<Object> requests = new ArrayList<>();
        final HttpRequest aRequest = new HttpRequest("a_utl", paramsA);
        final HttpRequest bRequest = new HttpRequest("b_utl", paramsB);
        requests.add(aRequest);
        requests.add(bRequest);

        merger.merge(requests, new Merger.Callback() {
            @Override
            public void doWork(final Object item, final Object lock) {
                // NOTE：根据httpRequest分类请求数据，传入lock
                if (item == aRequest) {
                    requestA(aRequest, lock);
                } else if (item == bRequest) {
                    requestB(bRequest, lock);
                }
            }

            @Override
            public void onComplete() {
                mergeData();
            }
        });
    }

    // 对request执行操作，即请求数据
    private void requestA(final HttpRequest httpRequest, final Object lock) {
        HttpUtilNew.doPost(httpRequest, new HttpResponseHandler<DataA>() {
            @Override
            protected void onFailure(Rong360AppException e) {
                // NOTE：必须同步lock并notify()
                synchronized (lock) {
                    // make a toast ?

                    lock.notify();
                }
            }

            @Override
            public void onSuccess(DataA data) throws Exception {
                // NOTE：必须同步lock并notify()
                synchronized (lock) {
                    dataA = data; // 保存数据
                    lock.notify();
                }
            }
        });
    }

    // 对request执行操作，即请求数据
    private void requestB(final HttpRequest httpRequest, final Object lock) {
        HttpUtilNew.doPost(httpRequest, new HttpResponseHandler<DataB>() {
            @Override
            protected void onFailure(Rong360AppException e) {
                // NOTE：必须同步lock并notify()
                synchronized (lock) {
                    // make a toast ?

                    lock.notify();
                }
            }

            @Override
            public void onSuccess(DataB data) throws Exception {
                // NOTE：必须同步lock并notify()
                synchronized (lock) {
                    dataB = data; // 保存数据
                    lock.notify();
                }
            }
        });
    }

    private void mergeData() {
        // marge dataA 与 dataB，并通知view刷新
    }
}
```
