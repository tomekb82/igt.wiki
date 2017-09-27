### Thread Pool

http://www.nurkiewicz.com/2014/11/executorservice-10-tips-and-tricks.html

```
ExecutorService executorService = Executors.newFixedThreadPool(10);

for(int i=0; i<10;i++){
  executorService.execute(()->{
    // some coputation
  }); 

}
executorService .shutdown();// musimy to zamknac

```


### zapisy atomowe

```
AtomicLong atomicLong = new AtomicLong(123);
long expectedValue = 123;
long newValue = 234;
atomicLong .compareAndSet(expectedValue ,newValue )
```

- przykład wielowatkowej zmiany zmiennej
```
public class AtomicCounter {

    private AtomicLong count = new AtomicLong(0);

    public void inc() {
        boolean updated = false;
        while (!updated) {
            long prevCount = this.count.get();
            updated = this.count.compareAndSet(prevCount, prevCount + 1);
        }

    }

    public long count() {
        return this.count.get();
    }
}

```





