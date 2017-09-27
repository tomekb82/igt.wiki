### Thread Pool

{code}
ExecutorService executorService = Executors.newFixedThreadPool(10);

for(int i=0; i<10;i++){
  executorService.execute(()->{
    // some coputation
  }); 

}
executorService .shutdown();// musimy to zamknac

{code}