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
    /**
     * callback接口，用于通知对项目执行操作与merge的完成
     */
    public interface Callback {
        /**
         * 通知'项目可以被执行操作'，运行在子线程。
         *
         * @param item  通过{@link #merge(List, Callback)}传递进来的List里的item
         * @param doWorkCallback  执行操作之后（例如成功与失败）回调的接口
         */
        void doWork(Object item, DoWorkCallback doWorkCallback);

        /**
         * 通知'所有项目都被执行完'，即merge操作完成，运行在主线程。
         */
        void onComplete();
    }

    /**
     * 单个项目被执行完成后的callback接口
     */
    public interface DoWorkCallback {
        /**
         * 单个项目被执行完成后调用
         */
        void next();
    }

    /**
     * 请求merge多个项目并通过callback通知执行操作与完成
     *
     * <p>当回调{@link Callback#doWork(Object, DoWorkCallback)}时，请根据项目实例执行操作，
     * 并在操作完成后（例如网路请求成功或者失败）回调callback.next()
     *
     * <p>当所有的项目都被执行完成后会执行{@link Callback#onComplete()}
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
        final AtomicInteger count = new AtomicInteger(size);
        Observable[] observables = new Observable[size];

        // 遍历项目列表形成Observable数组并指定运行在io线程
        for (int i = 0; i < size; i++) {
            final Object item = items.get(i);
            Observable observable = Observable.create(new ObservableOnSubscribe<Integer>() {
                @Override
                public void subscribe(final ObservableEmitter<Integer> emitter) throws Exception {
                    callback.doWork(item, new DoWorkCallback() {
                        @Override
                        public void next() {
                            emitter.onNext(count.decrementAndGet());
                        }
                    });
                }
            });
            observables[i] = observable.subscribeOn(Schedulers.io());
        }

        // 合并Observable列表并在所有操作执行完毕后通知'完成'
        Observable.mergeArray(observables)
                .observeOn(AndroidSchedulers.mainThread())
                .subscribe(new Consumer<Integer>() {
                    @Override
                    public void accept(Integer count) throws Exception {
                        if (count == 0) {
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
            public void doWork(final Object item, final Merger.DoWorkCallback doWorkCallback) {
                // NOTE：根据httpRequest分类请求数据
                if (item == aRequest) {
                    requestA(aRequest, doWorkCallback);
                } else if (item == bRequest) {
                    requestB(bRequest, doWorkCallback);
                }
            }

            @Override
            public void onComplete() {
                // marge dataA 与 dataB，并通知view刷新
            }
        });
    }

    // 对request执行操作，即请求数据
    private void requestA(final HttpRequest httpRequest, final Merger.DoWorkCallback doWorkCallback) {
        HttpUtil.doPost(httpRequest, new HttpResponseHandler<DataA>() {
            @Override
            protected void onFailure(Rong360AppException e) {
                // make a toast ?
                doWorkCallback.next();
            }

            @Override
            public void onSuccess(DataA data) throws Exception {
                dataA = data; // 保存数据
                doWorkCallback.next();
            }
        });
    }

    // 对request执行操作，即请求数据
    private void requestB(final HttpRequest httpRequest, final Merger.DoWorkCallback doWorkCallbackk) {
        HttpUtil.doPost(httpRequest, new HttpResponseHandler<DataB>() {
            @Override
            protected void onFailure(Rong360AppException e) {
                // make a toast ?
                doWorkCallback.next();
            }

            @Override
            public void onSuccess(DataB data) throws Exception {
                dataB = data; // 保存数据
                doWorkCallback.next();
            }
        });
    }
}
```
