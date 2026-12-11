> **이 레포는 [nrx](https://github.com/pjuny0301/nrx)로 옮겨졌고, 더 이상 갱신하지 않습니다 (보관됨).**  
> 지금 위치: `libs/timer` — nrx::timer::stopwatch, 그리고 새 once/every 타이머  
> 이 레포의 커밋 기록도 nrx에 그대로 들어 있습니다(`git log -- libs/timer`). nrx는 비공개 레포입니다.

# simple_timer  
## 기능  
간단한 타이머입니다.  

## 사용법  
```cpp
nrx::timer t;  
t.start();

/* 작업 */

t.end();

auto a = t.elapsed_time<nrx::timer::milliseconds, int>();       // int ms
auto b = t.elapsed_time<nrx::timer::microseconds, long long>(); // long long us
auto c = t.elapsed_time<nrx::timer::milliseconds, double>();    // double ms
auto d = t.elapsed_time<nrx::timer::seconds, double>();         // double s
```
혹은 elapsed_time을 끼워넣을 수 있습니다  
  
```cpp
nrx::timer t;
t.start();

/*작업 1*/
auto a = t.elapsed_time<nrx::timer::milliseconds, int>();       // int ms
/*작업 2*/
auto b = t.elapsed_time<nrx::timer::milliseconds, int>();       // int ms
/*작업 3*/
auto c = t.elapsed_time<nrx::timer::milliseconds, int>();       // int ms
/*작업 4*/
auto d = t.elapsed_time<nrx::timer::milliseconds, int>();       // int ms

t.stop();
```

stop을 호출하면 end - start가 고정됩니다. 실생활에서도 타이머가 멈추면 더이상 증가하지 않기 때문에 직관성을 위해서 이렇게 설계했습니다.  
