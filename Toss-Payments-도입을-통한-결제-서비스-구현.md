<html>
<body>
<!--StartFragment--><ul>
<li>
<p>✅ <strong>Toss Payments 도입을 통한 결제 서비스 구현</strong></p>
<p align="left">
  <img src="https://github.com/user-attachments/assets/dad23f84-216e-450d-aad5-5b78fc435a86" alt="Toss 결제 흐름" width="600"/>
</p>
<h3>도입 배경</h3>
<ul>
<li>
<p><strong>실제 결제 흐름을 구현할 수 있는 PG사 필요</strong></p>
<p>→ 가상의 PaySo 대신 실제 PG사의 샌드박스 환경을 활용하면 보다 현실적인 API 설계 및 테스트가 가능함.</p>
</li>
<li>
<p><strong>누구나 접근 가능한 API 필요</strong></p>
<p>→ 문서가 잘 되어 있고 RESTful 방식으로 구성된 PG사를 찾던 중 Toss Payments가 적합하다고 판단</p>
</li>
<li>
<p><strong>샌드박스를 통한 테스트 환경 제공</strong></p>
<p>→ 테스트 카드로 실제 결제 흐름, 승인, 취소까지 시뮬레이션 가능</p>
</li>
<li>
<p><strong>실제 서비스 전환 시 확장 가능</strong></p>
<p>→ 사업자 등록만 있으면 실제 서비스로 확장 가능하며, 토스/카카오/간편결제 등 다양한 수단 지원</p>
</li>
</ul>
<h3>기술적 선택지</h3>

선택지 | 장점 | 단점 | 적합도
-- | -- | -- | --
아임포트 (Iamport) | 프론트-백 통합 UI/SDK 제공, 쉬움 | 커스터마이징 어려움, 외부 의존도 높음 | ⭐⭐⭐
KG이니시스 | 기업 사용률 높음, 다양한 연동 경험 | 문서 불친절, 테스트 과정 복잡 | ⭐⭐
나이스페이 | 다양한 수단 지원, 보안 인증 우수 | 테스트 불편, Java 외 기술 미지원 | ⭐⭐
Toss Payments | REST API 기반, 문서 우수, 샌드박스 무료 | 실제 결제는 사업자 필요 | ⭐⭐⭐⭐


<h3>의사 결정</h3>
<h3>1. REST 기반 API로 <strong>MSA에 통합 가능</strong></h3>
<ul>
<li>결제 흐름을 단순한 <code>POST → 확인 → 완료</code> 방식으로 구현 가능</li>
<li>FeignClient, RestTemplate, WebClient 등과 쉽게 연동됨</li>
</ul>
<h3>2. 샌드박스 제공으로 <strong>실제 결제 경험에 가까운 테스트 가능</strong></h3>
<ul>
<li><code>paymentKey</code>, <code>orderId</code>, <code>amount</code> 등 실무 데이터 구조 동일</li>
<li>취소, 조회, 승인 테스트도 가능</li>
</ul>
<h3>3. 프론트에 의존하지 않는 백엔드 주도 결제 설계 가능</h3>
<ul>
<li>React 등 UI 없이도 Postman, JMeter로 직접 결제 요청 테스트 가능</li>
</ul>
<pre><code class="language-bash"># 결제 흐름
[사용자] → 예약 생성 및 결제 생성
       ↓
[payment-service] → Toss Payments 결제 요청
       ↓
[payment-service] → Kafka 발행
       ↓
[reservation-service] → Kafka 수신 → 예약 상태 갱신
</code></pre>
</li>
</ul>
<!-- notionvc: 86dc0787-4a55-4671-917d-d01206e6e9a5 --><!--EndFragment-->
</body>
</html>