<html>
<body>
<!--StartFragment--><h2>현재 서비스의 문제점</h2>
<p>현재 인기 간병인 API는 매 요청마다 외부 리뷰 서비스에 <strong>Feign</strong> 동기 호출을 통해  구현되어 있어 네트워크 왕복 비용이 크게 발생합니다. 이로 인해 리뷰 서비스의 응답 지연이 그대로 인기 간병인 API의 전체 응답 시간으로 이어지며, 시스템 전반의 처리 속도를 저하시킵니다. 또한 리뷰 서비스에 장애가 발생하면 인기 간병인 API도 함께 실패하여 서비스 가용성이 크게 떨어질 위험이 있습니다. 마지막으로, 상위 10명 목록은 자주 조회되지만 자주 변경되지 않는 특성을 고려하지 않아 동일한 데이터를 반복 조회함으로써 불필요한 DB 처리와 네트워크 트래픽이 계속 발생하고, 결과적으로 시스템 자원을 비효율적으로 사용하게 됩니다.</p>
<h3><strong>리팩토링 및 성능 개선 계획</strong></h3>
<ol>
<li><strong>Spring Cache 설정</strong>
<ul>
<li>인기 간병인 조회 메서드에 <code>@Cacheable(&quot;popularCaregivers&quot;)</code> 적용</li>
</ul>
</li>
<li><strong>Redis 캐시 구성</strong>
<ul>
<li>캐시 Key: <code>&quot;popularCaregivers::top10&quot;</code></li>
</ul>
</li>
<li><strong>캐시 무효화 전략</strong>
<ul>
<li><strong>TTL 만료</strong>를 기본으로 사용하거나</li>
<li>리뷰·댓글 등록 이벤트 수신 시 <code>@CacheEvict</code> 또는 Redis Pub/Sub으로 자동 무효화</li>
</ul>
</li>
</ol>
<h2>기존 서비스 성능</h2>
<blockquote>
<p><strong>GET: <code>/api/v1/caregivers/rating/top</code></strong></p>
</blockquote>
<p><strong>Threads  : 2000</strong></p>
<p><strong>Ramp-up: 10</strong></p>
<p><strong>Loop Count: 50</strong></p>
<h2>성능 개선 비교 요약</h2>
<img width="881" alt="Image" src="https://github.com/user-attachments/assets/fbcf1fcb-68b8-404a-8f04-3ca308e07e39" />

지표 | 값 | 설명
-- | -- | --
총 요청 수 (#Samples) | 100,000 | 테스트 동안 수행된 전체 HTTP 요청 건수
평균 응답 시간 | 4,300 ms | 전체 요청에 대한 평균 응답 시간
최소 응답 시간 | 26 ms | 가장 빠른 응답 시간
최대 응답 시간 | 10,893 ms | 가장 느린 응답 시간 (최대 10.9초)
표준편차 | 821.34 | 응답 시간의 산포 정도 – 일부 Outlier의 영향을 반영
에러율 | 0.00 % | 전체 요청 중 오류 발생 비율
Throughput | 455.3 req/sec | 초당 처리된 요청 수
수신 데이터량 | 863.92 KB/sec | 초당 서버로부터 전송받은 데이터 양
송신 데이터량 | 64.03 KB/sec | 초당 서버에 전송된 데이터 양
평균 응답 크기 | 1,942.8 bytes | 한 요청 당 평균적으로 수신된 데이터 크기


## 캐싱 작업 후 성능

> **GET: `/api/v1/caregivers/rating/top`**
> 

**Threads  : 2000**

**Ramp-up: 10**

**Loop Count: 50**

## 성능 개선 비교 요약
<img width="886" alt="Image" src="https://github.com/user-attachments/assets/c5e8340c-16c7-4410-8add-2cec4adc9456" />

| 지표 | 기존 값 | 개선 후 값 | 증감(%) | 설명 |
|------|---------|------------|---------|-------|
| 총 요청 수 (#Samples) | 100,000 | 100,000 | 0.00% | 테스트 동안 수행된 전체 요청 건수 |
| 평균 응답 시간 | 4,300 ms | 276 ms | –93.58% | 평균 응답 시간이 크게 감소했습니다. |
| 최소 응답 시간 | 26 ms | 1 ms | –96.15% | 최소 응답 시간이 크게 감소했습니다. |
| 최대 응답 시간 | 10,893 ms | 3,443 ms | –68.39% | 최대 응답 시간이 크게 감소했습니다. |
| 표준편차 | 821.34 ms | 167.67 ms | –79.59% | 응답 시간 편차가 크게 감소했습니다. |
| 에러율 | 0.00% | 0.00% | 0.00% | 오류 발생률에 변화가 없습니다. |
| Throughput (처리량) | 455.3 req/sec | 4,432.0 req/sec | +873.42% | 처리량이 크게 증가했습니다. |
| 수신 데이터량 | 863.92 KB/sec | 8,478.98 KB/sec | +881.45% | 거의 800% 이상 증가했습니다. |
| 송신 데이터량 | 64.03 KB/sec | 623.25 KB/sec | +873.37% | 송신 데이터량이 크게 증가했습니다. |
| 평균 응답 크기 | 1,942.8 bytes | 1,959.0 bytes | +0.83% | 평균 응답 크기에 큰 변화가 없습니다. |


<h2>성능 분석</h2>
<p><strong>캐싱</strong>을 도입한 결과, 전체 시스템 성능이 크게 개선되었습니다. 테스트 결과를 살펴보면 최대 응답 시간도 <code>68.39%</code> 감소하여, 서버가 느리게 응답하는 최악의 경우가 크게 줄었습니다. 그리고 응답 시간의 변동성은 <code>79.59%</code> 낮아져, 전반적인 응답 속도가 더 일정해졌습니다. 특히 <strong>TPS</strong> 는 <code>873.42%</code> 증가하여, 서버가 동시에 처리할 수 있는 요청 수가 대폭 늘어났습니다.</p>
<p>이러한 성능 개선은 매번 외부 리뷰 서비스 호출을 하던 기존 방식에서, <strong>Redis 캐시</strong>를 통해 한 번 캐싱된 결과를 TTL 동안 재사용하도록 전환한 덕분입니다. 불필요한 동기 호출과 네트워크 왕복이 제거되어, 전체 시스템의 응답 속도와 처리량이 크게 개선된 것으로 판단됩니다.</p>
<!-- notionvc: 35a6e9ac-29e7-4d2a-a848-223c2878fa0d --><!--EndFragment-->
</body>
</html>