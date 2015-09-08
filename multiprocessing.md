* 동시성
  * 저수준 : atomic operation 을 명시적으로 사용, 인터프리터 구현에만 쓰고 언어 기능으로는 제공하지 않음
  * 중간 수준 : 명시적인 lock 사용, `threading.Semaphore`, `threading.Lock`, `multiprocessing.Lock`
  * 고수준 : `concurrent.futures`, `queue.Queue`, `multiprocessing 큐 컬렉션 클래스`