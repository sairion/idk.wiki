### Context Management
https://ddanggle.gitbooks.io/interpy-kr/content/ch24-context-manager.html

- `__enter__` `__exit__` 디스크립터를 통해 이뤄진다.
- `__enter__`의 반환값은 `as alias` 의 값이 된다.
- `__exit__`에서는 종료할 때 해야하는 작업 (teardown, etc...)을 서술.



### Multithreading, concurrency, parallelism, etc.
- `threading` 과 `multiprocess`
- `greenlet` `gevent` `asyncio`