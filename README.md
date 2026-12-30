# ATELIER COMPASS — 정밀 재능·적성 심층 감정 시스템

**3신호 삼각측량(감각 · 에너지 · 외부 인정)**과 **8쌍 균형 강제선택 교차검증(Ipsative Calibration)**을 결합한 전문가급 재능·적성 감정 웹 프로그램입니다.

## 주요 특징
- **듀얼 트랙 지원:** 성인·실무자용(추천 직종·세부 전담 부서·조직 내 역할·1인 독립 모델) 및 청소년·학생용(추천 전공·조별과제/동아리 역할·미래 직업군·0원 미니 프로젝트·맞춤 공부법) 통합 제공
- **8축 정밀 레이더 & 3신호 분리 오버레이:** 진짜 재능, 숨은 원석, 소모성 함정, 순수 취미, 떠밀린 역할을 시각적으로 판별
- **심층 인물 해부 & 행동 원칙:** 3단계 뇌 작동 회로, 타인의 인상 vs 오해 포인트, 스트레스 그림자 모드와 5분 즉각 리셋 처방, YES/NO 의사결정 원칙
- **90일 성장 로드맵 & 상담사 디브리핑 모드:** 내담자 데이터 기반 맞춤 심층 질문 3선, 세션 메모, `.json` 내담자 파일 저장/불러오기, PDF 인쇄 전용 레이아웃
- **100% 프라이버시 보장:** 서버 전송 없이 브라우저 내에서만 동작하는 정적 웹 애플리케이션

## Cloudflare Pages 배포 설정 (Git 연동)
1. [Cloudflare Dashboard → Workers & Pages](https://dash.cloudflare.com/) → **Create** → **Pages** → **Connect to Git**
2. 저장소 **`artchoi-78/atelier-compass`** 선택
3. 빌드 설정:
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(비워둠)*
   - **Build output directory:** `/` *(또는 비워둠)*
4. **Save and Deploy** 클릭 → 즉시 배포 완료
