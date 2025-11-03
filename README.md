# 🏡 고급 프로젝트 Welive: 강시연 개발 리포트

## 1. 프로젝트 개요

- 프로젝트명: 위리브(Welive)
- 목적: 주민과 아파트 관리 단체를 위한 상호 관리 플랫폼 구축. 민원, 공지사항, 댓글 및 알림 기능을 통해 사용자 간 효율적인 소통 환경 제공

**관련 링크**
- [Github](https://github.com/nb02-welive-team3-org/nb02-welive-team3-org)
- [Project Wiki](https://github.com/nb02-welive-team3-org/nb02-welive-team3-org/wiki)
- [Swagger](https://api.welive-test.online/api/docs/)
- [Test Server](https://www.welive-test.online/)

**핵심 기능:**

* 민원, 댓글 CRUD(Create, Read, Update, Delete) 기능
* 댓글 작성자 정보 표시
* 사용자 권한 기반 접근 제어 (일반 사용자와 관리자 구분)
* 민원 및 댓글 관련 실시간 알림

## 2. 담당한 작업

1. **백엔드 설계 및 구현**

   * TypeORM을 기반으로 댓글(Comment), 민원(Complaint), 엔티티 설계
   * 댓글과 게시판(민원/공지사항) 간의 다대일(Many-to-One) 관계 설정
   * UUID 기반 고유 식별자 적용 및 데이터 무결성 보장
2. **API 개발**

   * Express.js 기반 RESTful API 구현
   * 댓글 등록, 수정, 삭제, 조회 기능 구현
   * DTO와 Zod 스키마를 활용한 요청 데이터 검증
   * 사용자 권한 체크 미들웨어 적용
  
3. **알림 처리**
   * 신규 민원 등록 시 관리자 알림
   * 민원 상태 변경 시 입주민 알림

4. **서비스 및 레포지토리 분리**
   * CommentService와 CommentRepository를 분리하여 비즈니스 로직과 데이터 접근 로직 구분
   * 재사용성과 유지보수성을 높임

5. **에러 핸들링**
   * 존재하지 않는 댓글 접근 시 `NotFoundError`, 권한 없는 접근 시 `ForbiddenError` 반환
   * 일관된 에러 메시지와 HTTP 상태 코드 적용

## 3. 기술적 성과

* **스택:** Typescript, Express, TypeORM, PostgreSQL, Zod, UUID
  
* **주요 구현 기능:**
  * 민원, 댓글 CRUD 기능 완전 구현
  * 작성자 이름 자동 삽입
  * 생성/수정 일자 관리
  * 권한 기반 접근 제어 (USER vs ADMIN/SUPER_ADMIN)
  * 민원/댓글 알림 처리

* **코드 구조화**
  * 서비스(Service)와 레포지토리(Repository) 분리
  * DTO와 Zod 스키마 적용으로 데이터 검증 및 타입 안정성 확보

* **테스트**
  * Postman을 이용한 API 기능 검증 완료
  * 유닛 테스트 및 통합 테스트 계획 수립

## 4. 문제점 및 해결 과정

1. **댓글과 게시판 관계 매핑 문제**
   * Situation: 초기 설계 시 댓글이 민원과 공지사항 모두에 연결되도록 해야 했으나, TypeORM 관계 매핑에서 혼동 발생
   * Task: 댓글이 어느 게시판에 속하는지 정확히 구분하고 데이터 삭제 시 CASCADE 적용
   * Action: ManyToOne 관계 설정과 nullable 옵션을 활용, complaintId / noticeId 컬럼 분리
   * Result: 민원/공지사항 댓글 연동 문제 해결, 삭제 시 연관 데이터 자동 삭제 구현

2. **UUID 기반 식별자 처리 문제**
   * Situation: 로컬 환경에서는 UUID CRUD가 정상 동작했으나, 배포 서버에서 일부 조회/삭제 실패
   * Task: 배포 환경에서도 UUID 정확히 인식 및 쿼리 동작 보장
   * Action: TypeORM 엔티티 및 Repository 코드 점검, 컬럼 타입 명시
   * Result: UUID CRUD 안정화, 서버 환경에서도 정상 동작 확인

3. **권한 검증 로직**
   * Situation: 댓글 수정/삭제 시 사용자 본인과 관리자 권한 구분 필요
   * Task: 사용자 권한 체크 미들웨어 및 서비스 레이어에서 검증
   * Action: AllowedRole 기반 접근 미들웨어 적용, Service에서 추가 권한 확인
   * Result: 본인 댓글만 수정/삭제 가능, 관리자는 모든 댓글 접근 가능

## 5. 협업 및 피드백
* GitHub PR 기반 코드 리뷰 진행, 팀원 피드백 반영
* PR 링크: [댓글 dto 및 zod schema PR]((https://github.com/nb02-welive-team3-org/nb02-welive-team3-org/pull/79))
* 협업 과정에서 배운 점:
  * 코드 분리와 모듈화의 중요성
  * DTO와 스키마 검증으로 협업 시 데이터 계약 명확화
  * 에러 처리와 로그 기록의 필요성

## 6. 코드 품질 및 최적화

* **가독성 및 유지보수성**
  * Service/Repository 분리, DTO 사용, 타입 안전성 강화
  * 함수 및 변수 명 명확화, 일관된 코드 스타일 적용

* **성능 고려**
  * 댓글 조회 시 정렬(order by createdAt ASC) 적용
  * 향후 대용량 민원/댓글 처리 시 인덱스 및 파티셔닝 계획
  * 필요한 컬럼에 인덱스 적용 예정 (userId, complaintId, noticeId 등)

## 7. 향후 개선 사항 및 제안

1. **미완성 기능 보완**
   * 댓글 알림 기능 세분화: 특정 댓글에 대한 알림, 멘션 기반 알림
   * 댓글 좋아요/비추천 기능 추가

2. **대용량 데이터 최적화**
   * 민원이나 댓글이 수십만 건 이상 발생 시 쿼리 성능 개선
   * PostgreSQL 인덱스 최적화, 파티셔닝 적용
   * 캐싱(redis 등) 활용 고려

3. **UX 및 기능 확장**
   * 댓글 답글 기능 구현 (Nested Comment)
   * 댓글 작성/수정 히스토리 관리

4. **알림 기능 고도화**
   * 실시간 알림: WebSocket 기반
   * 댓글/대댓글 알림 세분화, 관리자 알림과 사용자 알림 구분

5. **테스트 강화**
   * 유닛 테스트 + 통합 테스트 자동화
   * 배포 전 로드 테스트 및 성능 측정
