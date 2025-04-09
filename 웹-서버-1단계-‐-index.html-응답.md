## Concurrent 패키지

java.util.concurrent 패키지는 멀티스레드 환경에서 안정적이고 효율적으로 작업할 수 있게 해주는 고급 유틸리티 모음이다.

### Concurrent 패키지가 필요할 때

1. 동시에 여러 작업을 처리해야 할 때
- 웹 서버가 여러 클라이언트의 요청을 동시에 처리해야 할 때
  - ExecutorService, ThreadPoolExecutor

2. 작업을 병렬로 처리하되, 결과를 모아야 할 때
- 여러 파일을 동시에 읽고, 다 읽은 후에 하나로 합칠 때
  - Future, Callable, CompletionService

3. 여러 스레드가 공유 자원을 안전하게 사용할 때
- 큐에 동시에 데이터를 넣고 빼야 할 때
  - BlockingQueue, ConcurrentHashMap, ReentrantLock

### Concurrent 패키지를 사용하는 이유

1. 스레드 관리 자동화
- new Thread()로 매번 생성하고 start() 하는 방식보다,
- ExecutorService를 사용해서 스레드 풀을 만들어 두고, submit()으로 호출하는 방식이 더 관리하기 편하다.
- 스레드 풀을 사용하면 스레드를 재사용할 수 있고, shutdown()으로 정리할 수 있다.

2. 동기화
- 동기화란, 여러 스레드가 동시에 하나의 자원에 접근할 때, 충돌을 막는 것이다.
- 기존 방식인 synchronized 는 하나의 스레드만 접근 가능하게 lock 을 거는 방식이다. 
  - 많은 스레드가 대기하게 되었을 때 성능이 저하될 수 있다.
- concurrent 패키지의 동기화
  - ReentrantLock : synchronized 보다 더 세밀하게 제어가 가능하다.
  - BlockingQueue : 내부적으로 동기화 처리가 되어있다. 여러 스레드가 안전하게 데이터를 넣고 뺄 수 있다.
  - ConcurrentHashMap : 여러 스레드가 동시에 읽고 써도 안전하게 작동하도록 구현된 해시맵이다.

3. 성능 최적화
- 자바에서 자원이란, CPU, 메모리, 스레드, I/O 등인데, 이 중에서 "스레드 낭비"가 가장 흔하다.
- 요청마다 new Thread 로 새 스레드를 만들게 되면 CPU 의 context switching, 메모리 등의 스레드 생성 비용이 과도하게 든다.
- concurrent 패키지는 스레드 풀과 작업 큐를 사용해서 자원의 낭비를 줄인다.
  - 스레드 풀 : 스레드를 일정 갯수 만들어두고, 작업이 들어오면 만들어 둔 스레드를 사용한다.
  - 작업 큐 : 스레드가 바쁘면 작업 요청을 큐에 저장해두고, 처리할 수 있을 때 순차적으로 꺼내서 실행한다.
- 스레드를 필요한 만큼 만들어서 재사용하고, 작업 요청은 쌓아뒀다가 순서대로 처리하기 때문에 성능 최적화된 구조를 만들 수 있다.

4. 높은 유연성
- ExecutorService + Future 와 기타 도구들로 작업을 더 유연하게 제어할 수 있다.
- 작업 취소 : 제출한 작업을 도중에 중단할 수 있다.
  - future.cancel(true) 로 스레드에 interrupt() 신호를 보낼 수 있다.
  - 작업 내에서 Thread.interrupted()를 체크해줘야 작업을 취소할 수 있다.
- 타임아웃 : 결과를 기다리는 시간에 제한을 둘 수 있다. 너무 오래 걸리면 중간에 포기한다.
  - 예시) 2초만 기다린 후에 TimeoutException 을 발생시킨다.
```java
Future<String> future = executor.submit(() -> {
    Thread.sleep(5000);  // 5초 후 작업
    return "작업완료";
});

try {
    String result = future.get(2, TimeUnit.SECONDS); // 2초만 기다리기
} catch (TimeoutException e) {
    System.out.println("시간 초과");
}
```

- 병렬 작업 결과 수집 : 여러 작업을 동시에 수행하고 결과를 한꺼번에 수집할 수 있다. 

### Concurrent 패키지 대표 도구

- Executor, ExecutorService
- Executors
- Future
- Callable
- BlockingQueue
- ReentrantLock
- CountDownLatch, Semaphore, CyclicBarrier