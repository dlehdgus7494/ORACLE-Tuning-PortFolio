# 🗄️Oracle 19c Performance Tuning & Analysis Portfolio

> **Oracle Database 성능 분석 및 대용량 데이터 튜닝 실습 및 자동화 스크립트 저장소입니다.**
> 본 저장소는 오라클 아키텍처에 대한 이해를 바탕으로 비효율적 쿼리 분석, 인덱스 재설계, 대기 이벤트(Wait Event) 분석 및 자동화 스크립트 작성 과정을 담고 있습니다.

---

## 📌 개요 ( Overview )

> **진행 기간:** 2026.10.15 ~ 2026.12 (예정)
> **목표:**
  * 설치 및 환경 설정
  * Backup / Recovery
  * Performance Tuning 
> **[Notion 상세 PortFolio 바로가기** [https://app.notion.com/p/439f0b4603cc83a199b101f79a9889d6?v=b15f0b4603cc83ce954408ec6518116a&source=copy_link]

---

## 💻 실습 및 분석 환경 ( Environment )

* **OS:** MacOS (Apple Silicon M Series)
* **Virtualization / Container:** Docker Desktop
* **DBMS:** Oracle Database 19c Enterprise Edition
* **Client Tool:** Oracle SQL Developer, Bash
* **Language / Shell:** Oracle SQL, PL/SQL, Bash Shell

---

## 📁 저장소 구조 ( Directory Structure )

```text
.
├── README.md                     # 프로젝트 개요 및 요약 문서
├── SETUP.md                      # Docker Desktop 오라클 설치 상세 가이드
├── TROUBLESHOOTING.md            # 에러 해결 일지
├── 01_data_pipeline/               [파이프라인 설계]
│   ├── extract_source.py         # 공공 데이터 API 또는 외부 파일에서 데이터 수집
│   └── 03_after_tuning.sql       # Python을 이용해 오라클 DB로 대용량 적재 (Bulk Insert)
├── 02_dummy_data/
│   └── generate_data.sql         # 대용량 더미 데이터 생성 스크립트
├── 03_index_query_tuning/        # 적재된 대용량 데이터를 대상으로 한 쿼리 최적화
│   ├── 01_before_tuning.sql         # 튜닝 전 쿼리 및 실행계획
│   ├── 02_create_index.sql          # 인덱스 설계 및 생성 DDL
│   └── 03_after_tuning.sql          # 튜닝 후 쿼리 및 실행계획
├── 03_awr_ash_analysis/
│   └── wait_event_analysis.md    # 파이프라인 적재 및 조회 시 발생한 부하 분석
└── 04_monitoring_script/
    └── db_health_check.sh        # 파이프라인 상태 및 DB 상태 모니터링 셸 스크립트
```

---

## Oracle Database 19c - CDB & PDB Architecture

### 1. Multitenant Architecture란?

Oracle Database 12c부터 도입된 멀티테넌트 아키텍처로, 하나의 Container Database(CDB) 안에 여러 Pluggable Database(PDB)를 구성하여 통합 관리하는 구조이다.

기존 Non-CDB 방식과 달리 여러 데이터베이스를 하나의 CDB에서 관리할 수 있으며, 각 PDB는 논리적으로 독립적인 데이터베이스처럼 동작한다.

### 2. CDB와 PDB의 구조

현재 구축한 Oracle Database 19c 환경

```text
Oracle Database 19c
│
└── CDB : ORCLCDB
    │
    ├── CDB$ROOT
    │   ├── SYS
    │   ├── SYSTEM
    │   └── 공통 메타데이터
    │
    ├── PDB$SEED
    │   └── PDB 생성용 템플릿
    │
    └── PDB : ORCLPDB1
        ├── SYS
        ├── SYSTEM
        ├── HR
        └── 업무 데이터 및 객체
```

#### 2-1. CDB (Container Database)

CDB는 여러 PDB를 포함하고 통합 관리하는 최상위 컨테이너 데이터베이스이다.

주요 구성 요소:

- CDB$ROOT: CDB 전체의 공통 메타데이터 및 관리 정보 저장
- PDB$SEED: 새로운 PDB 생성 시 사용하는 기본 템플릿
- PDB: 실제 업무 데이터 및 데이터베이스 객체를 저장하는 독립적인 논리 공간

#### 2-2. PDB (Pluggable Database)

PDB는 CDB 내부에 생성되는 독립적인 논리 데이터베이스이다.

주요 특징:

- 개별 사용자 및 스키마 관리
- 독립적인 테이블 및 데이터 관리
- 자체 SYSTEM, SYSAUX 등의 테이블스페이스 보유
- 별도의 서비스 이름을 통해 클라이언트 접속 가능
- 하나의 CDB에 여러 PDB 구성 가능

### 3. CDB와 PDB의 차이

| 구분 | CDB | PDB |
|---|---|---|
| 역할 | 전체 데이터베이스 통합 관리 | 개별 데이터베이스 업무 처리 |
| 구성 | ROOT, SEED, PDB | 독립적인 논리 데이터베이스 |
| 사용자 관리 | 공통 사용자 관리 | 로컬 사용자 관리 |
| 주요 작업 | PDB 생성, 삭제, 관리 | 테이블, 사용자, 권한 관리 |
| 접속 | CDB 서비스 | PDB 서비스 |

### 4. Common User와 Local User

CDB/PDB 환경에서는 사용자를 Common User와 Local User로 구분한다.

#### 4-1. Common User

CDB$ROOT에서 생성되며 여러 컨테이너에서 동일한 사용자 정체성을 갖는 사용자이다.

대표 계정:
- SYS
- SYSTEM

특징:
- CDB$ROOT에서 생성
- 여러 PDB에서 동일한 사용자로 존재
- 컨테이너별 권한에 따라 접근 및 관리 가능
- 사용자 생성 시 일반적으로 C## 접두사 사용 (Oracle 기본 설정 기준, Oracle 제공 계정 제외)

#### 4-2. Local User

특정 PDB에서만 생성하고 사용할 수 있는 사용자이다.

대표 계정:
- HR

특징:
- 특정 PDB에 종속
- 다른 PDB나 CDB$ROOT에 직접 로그인할 수 없음
- 해당 PDB 내부의 객체 및 데이터 관리

### 5. 현재 컨테이너 확인

현재 접속한 컨테이너를 확인한다.

```sql
SHOW CON_NAME;
```

현재 사용자 확인:

```sql
SHOW USER;
```

현재 컨테이너의 ID 확인:

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_ID') AS CON_ID
FROM DUAL;
```

### 6. CDB 전체 컨테이너 조회

CDB$ROOT에서 실행한다.

```sql
SELECT NAME,
       CON_ID,
       OPEN_MODE
FROM V$CONTAINERS
ORDER BY CON_ID;
```

주요 CON_ID:

| CON_ID | 컨테이너 |
|---|---|
| 1 | CDB$ROOT |
| 2 | PDB$SEED |
| 3 | ORCLPDB1 (현재 구축 환경 기준) |

### 7. CDB와 PDB 이동

#### 7-1. CDB$ROOT 접속

SYSDBA로 CDB 서비스에 접속한다.

```sql
CONNECT SYS/[비밀번호]@//localhost:1521/ORCLCDB AS SYSDBA;
```

#### 7-2. PDB로 이동

```sql
ALTER SESSION SET CONTAINER = ORCLPDB1;
```

#### 7-3. 현재 컨테이너 확인

```sql
SHOW CON_NAME;
```

결과:

```text
ORCLPDB1
```

#### 7-4. CDB$ROOT로 복귀

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
```

### 8. PDB 상태 관리

#### 8-1. PDB 상태 조회

```sql
SELECT NAME,
       OPEN_MODE
FROM V$PDBS;
```

#### 8-2. PDB 열기

SYSDBA 권한으로 CDB$ROOT에서 실행한다.

```sql
ALTER PLUGGABLE DATABASE ORCLPDB1 OPEN;
```

#### 8-3. PDB 닫기

```sql
ALTER PLUGGABLE DATABASE ORCLPDB1 CLOSE;
```

#### 8-4. PDB OPEN 상태 저장

```sql
ALTER PLUGGABLE DATABASE ORCLPDB1 SAVE STATE;
```

SAVE STATE를 설정하면 데이터베이스 재시작 시 저장된 PDB의 OPEN 상태가 복원된다.

### 9. 사용자 정보 확인

#### 9-1. 현재 PDB의 사용자 조회

```sql
SELECT USERNAME,
       ACCOUNT_STATUS,
       COMMON
FROM DBA_USERS
ORDER BY USERNAME;
```

#### 9-2. CDB 전체 사용자 조회

CDB$ROOT에서 실행한다.

```sql
SELECT CON_ID,
       USERNAME,
       COMMON
FROM CDB_USERS
WHERE USERNAME IN ('SYS', 'SYSTEM', 'HR')
ORDER BY USERNAME, CON_ID;
```

#### 9-3. 컨테이너 이름과 사용자 정보 조회

```sql
SELECT U.CON_ID,
       C.NAME,
       U.USERNAME,
       U.COMMON
FROM CDB_USERS U
JOIN V$CONTAINERS C
  ON U.CON_ID = C.CON_ID
WHERE U.USERNAME IN ('SYS', 'SYSTEM', 'HR')
ORDER BY U.USERNAME, U.CON_ID;
```

#### COMMON 컬럼 의미

| COMMON | 의미 |
|---|---|
| YES | 공통 사용자 |
| NO | 로컬 사용자 |

#### CON_ID 의미

각 컨테이너를 구분하는 고유 식별자이다.

- 1: CDB$ROOT
- 2: PDB$SEED
- 3 이상: 사용자 생성 PDB 등

### 10. 실습 환경 접속 구성

현재 Docker Oracle 19c 접속 구성

| 계정 | 서비스 이름 | Role | 접속 목적 |
|---|---|---|---|
| SYS | ORCLCDB | SYSDBA | CDB 전체 관리 |
| SYS | ORCLPDB1 | SYSDBA | PDB 관리 |
| SYSTEM | ORCLPDB1 | Default | 일반적인 DB 관리 |
| HR | ORCLPDB1 | Default | SQL 실습 |

※ SYS와 SYSTEM은 Oracle에서 제공하는 공통 사용자이며, HR은 ORCLPDB1에 생성된 로컬 사용자이다.

### 11. DBA 관점에서 CDB/PDB를 사용하는 이유

1. 여러 데이터베이스를 하나의 CDB에서 통합 관리할 수 있다.
2. PDB별로 사용자, 스키마, 데이터 및 권한을 분리할 수 있다.
3. PDB 단위로 플러그인, 언플러그 및 복제 작업을 수행할 수 있다.
4. PDB별 독립적인 운영 환경을 구성할 수 있다.
5. 여러 데이터베이스를 통합하여 관리 효율성을 높일 수 있다.

### 12. 핵심 정리

- CDB는 여러 PDB를 포함하고 통합 관리하는 상위 컨테이너이다.
- CDB$ROOT는 공통 메타데이터 및 관리 정보를 보관한다.
- PDB$SEED는 새로운 PDB를 생성하기 위한 템플릿이다.
- PDB는 실제 업무 데이터 및 객체를 관리하는 논리적인 데이터베이스이다.
- SYS와 SYSTEM은 공통 사용자이다.
- HR은 특정 PDB에 속하는 로컬 사용자이다.
- CDB 전체 관리와 일반적인 업무 SQL 실습은 접속 컨테이너를 구분하여 수행한다.

#### Reference
- Oracle Database 19c Documentation - Multitenant Architecture
  https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/overview-of-the-multitenant-architecture.html
