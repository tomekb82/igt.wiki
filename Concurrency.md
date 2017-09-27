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

