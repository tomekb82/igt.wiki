### Stos

o obszar pamięci w przestrzeni adresowej programu wykorzystywany do specyficznych celów.
Stos obsługiwany jest w sposób automatyczny, obsługa ta nie wymaga ingerencji programisty.

- zmienne lokalne
- argumenty wywołania funkcji
- wartosci zwracane przez funkcje
- adres wywolania funkcji

### Sterta 

Sterta (ang. heap)- to obszar pamięci udostępniany przez system operacyjny wszystkim działającym programom (procesom).

Na stercie przechowywane są:
- dynamicznie tworzone struktury danych;
- dynamicznie przydzielane obszary pamięci;

### Thread Pool, ExecutorService 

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

### CompletableFuture

http://www.nurkiewicz.com/2013/05/java-8-definitive-guide-to.html

### Zapisy atomowe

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

### ThreadLocal

- zmienne dostępne tylko dla wątku, dla kazdego watku bedzie on przepisana, kazdy watek bedzie mial sowja wartosc

- należy pamietac aby zmienne ThreadLocal'owe zamykac bo beda wycieki pamieci

```
public class MyRunnable implements Runnable {

    private ThreadLocal<Integer> threadLocal = new InheritableThreadLocal<>();

    @Override
    public void run() {
        threadLocal.set((int) (Math.random()*1000));

        try{
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println(threadLocal.get());
    }
}
```


### Lock - definiowanie sekcji krytycznych

- lepsze niz synchonized()

- pozwala uniknac deadlockow - poprzed podanie timeouto wyjscia z lock'a

```
Lock lock;

public void metoda(){
try{
  lock.tryLock(30, TimeUnit.SECONDS);
  // todo
  lock.unlock();
}finally{
  lock.unlock();
}
```

### Stamped Lock

- zalacane locki

```
private final StampedLock lock = new StampedLock ();

...
lock.writeLock();
lock.unlockWrite();

lock.readLock();
lock.unlockRead();

```

- pozwala optymistycznie sie lockowac - im wiecej odczytów do zapisu to warto uzywac lockingu

```
long stamp = lock.tryOptimisticRead();

if(lock.validate(stamp)){
//do sth
}

```

### CopyOnWriteArrayList

- wiele odczytów efektywnych, mało zapisów - gotowa implementacja do uzycia (bez StampedLockow z optimistic lockiem)

### Adders and accumulators

- bezpieczny wielowatkowy sposob z Java8

```
LongAdder counter = new LongAdder()

```