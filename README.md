# 재고 시스템으로 알아보는 동시성 이슈 해결 방법

동시에 여러 요청이 들어왔을 때 발생하는 **Race Condition** 문제를 다양한 방법으로 해결하는 실습 프로젝트입니다.

## 기술 스택

- Java 17
- Spring Boot 4.x
- Spring Data JPA
- MySQL
- Redis
- Docker

## 문제 상황

재고 감소 로직에서 100개의 스레드가 동시에 요청을 보낼 경우, 동기화 처리 없이는 Race Condition이 발생하여 최종 재고가 0이 되지 않습니다.

```
예상 결과 : 100 - (1 * 100) = 0
실제 결과 : 89 (스레드 간 충돌로 인한 누락)
```

## 해결 방법

### 1. MySQL - Pessimistic Lock (비관적 락)
트랜잭션이 시작될 때 DB 레벨에서 `SELECT FOR UPDATE`로 락을 걸어 다른 트랜잭션의 접근을 차단합니다.

- 충돌이 빈번한 환경에서 유리
- 데드락 위험 있음

### 2. MySQL - Optimistic Lock (낙관적 락)
`@Version` 컬럼을 이용해 충돌 감지 후 재시도하는 방식입니다.

- 충돌이 드문 환경에서 유리
- 충돌 시 애플리케이션 레벨에서 재시도 로직 필요

### 3. MySQL - Named Lock
`GET_LOCK()`/`RELEASE_LOCK()`을 활용한 MySQL 메타데이터 락입니다.

- 분산 환경에서도 사용 가능
- 락 해제를 직접 관리해야 함

### 4. Redis - Lettuce (Spin Lock)
`SETNX` 명령어를 이용한 스핀 락 방식입니다.

- Spring Data Redis 기본 제공으로 별도 라이브러리 불필요
- 락 획득 대기 중 Redis에 지속적인 부하 발생 가능

### 5. Redis - Redisson (Pub-Sub)
Pub-Sub 방식으로 락 해제 시 대기 스레드에 알림을 보내는 방식입니다.

- Lettuce 대비 Redis 부하 감소
- 락 획득 재시도 기본 제공
- 별도 라이브러리(`redisson-spring-boot-starter`) 필요

## 방법별 비교

| 방법 | 락 위치 | 재시도 | 비고 |
|---|---|---|---|
| Pessimistic Lock | DB | X | 충돌 빈번한 경우 추천 |
| Optimistic Lock | 애플리케이션 | O (직접 구현) | 충돌 드문 경우 추천 |
| Named Lock | DB | X | 분산 환경 가능 |
| Lettuce | Redis | O (Spin) | 구현 간단, Redis 부하 있음 |
| Redisson | Redis | O (Pub-Sub) | 안정적, 라이브러리 필요 |

## 실행 방법

### 사전 요구사항

- Docker

### MySQL 실행

```bash
docker run -d -p 3307:3306 -e MYSQL_ROOT_PASSWORD=1234 --name mysql mysql
docker exec -it mysql bash
mysql -u root -p
create database stock_example;
```

### Redis 실행

```bash
docker run -d -p 6379:6379 --name redis redis
```

### 애플리케이션 실행

```bash
./gradlew bootRun
```
