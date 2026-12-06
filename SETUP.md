# 🛠️ Development & Database Environment Setup

본 문서는 Apple Silicon(M Series) MacOS 환경에서 Docker를 활용해 Oracle Database 19c 실습 환경 및 데이터 파이프라인 개발 환경을 구축한 과정을 기록한 가이드입니다.

---

## 1. 개발 환경 스펙 (Specification)

- **Hardware:** Mac (Apple Silicon M Series)
- **OS:** MacOS Taeho
- **Virtualization:** Docker Desktop
- **DBMS:** Oracle Database 19c Enterprise Edition
- **Client Tools:** Oracle SQL Developer, Bash
- **Language/Runtime:** Python 3.10+, Bash Shell

```bash
# Docker: 애플리케이션을 컨테이너로 실행하고 관리
          Oracle 같은 데이터베이스를 컨테이너에서 실행
          이미지 다운로드, 컨테이너 생성, 실행, 삭제 등 


```

---

# Oracle Database 19c Docker 구축 및 SQL Developer 연결

## 1. 프로젝트 개요

MacBook 환경에서 Docker를 활용하여 Oracle Database 19c Enterprise Edition을 설치하고, SQL Developer를 통해 데이터베이스에 접속할 수 있는 실습 환경을 구축한다.

### 개발 환경

| 항목 | 환경 |
|---|---|
| OS | macOS |
| Database | Oracle Database 19c |
| Edition | Enterprise Edition |
| 실행 환경 | Docker |
| 컨테이너 이름 | oracle19c |
| 데이터베이스 SID | ORCLCDB |
| PDB | ORCLPDB1 |
| Listener Port | 1521 |
| DB Client | SQL Developer |

## 2. Docker Oracle Database 실행

### 2-1. 컨테이너 실행 상태 확인

```bash
docker ps
```

실행 중인 Oracle 컨테이너 및 포트 연결을 확인한다.

주요 설정:

- Container Name: `oracle19c`
- Image: `oracle/database:19.3.0-ee`
- Port Mapping: `1521:1521`

### 2-2. Oracle 컨테이너 로그 확인

```bash
docker logs --tail 100 oracle19c
```

데이터베이스 초기화 및 Listener 실행 상태를 확인한다.

정상적으로 초기화가 완료되면 다음 메시지를 확인할 수 있다.

```text
DATABASE IS READY TO USE!
```

### 2-3. 컨테이너 내부 접속

```bash
docker exec -it oracle19c bash
```

Docker 컨테이너 내부의 Linux 환경으로 진입한다.

## 3. Oracle Listener 확인

Oracle Listener는 외부 클라이언트의 데이터베이스 접속 요청을 수신하는 역할을 한다.

컨테이너 내부에서 실행한다.

```bash
lsnrctl status
```

필요한 경우 다음 명령어를 사용한다.

```bash
/opt/oracle/product/19c/dbhome_1/bin/lsnrctl status
```

확인 사항:

- Listener 실행 상태
- TCP Port 1521
- 등록된 데이터베이스 서비스
- 서비스별 연결 상태

## 4. Oracle Database 구조 확인

현재 구축한 Oracle 19c는 CDB/PDB 멀티테넌트 구조를 사용한다.

```text
Oracle Database 19c
│
└── CDB : ORCLCDB
    │
    └── PDB : ORCLPDB1
```

| 구분 | 이름 | 설명 |
|---|---|---|
| CDB | ORCLCDB | Container Database |
| PDB | ORCLPDB1 | Pluggable Database |
| SID | ORCLCDB | 데이터베이스 인스턴스 식별자 |
| Service Name | ORCLPDB1 | PDB 접속 서비스 이름 |

### CDB와 PDB 확인

SQL*Plus 접속 후 실행한다.

```sql
SHOW CON_NAME;

SELECT NAME, OPEN_MODE
FROM V$PDBS;
```

## 5. SYS 계정 접속 및 관리

SYS는 Oracle Database 설치 시 자동으로 생성되는 최고 관리자 계정이다.

### 5-1. SYSDBA 접속

컨테이너 내부에서 실행한다.

```bash
sqlplus / as sysdba
```

접속 후 확인한다.

```sql
SHOW USER;
SHOW CON_NAME;
```

정상 접속 시 SYS 계정으로 CDB$ROOT에 연결된다.

### 5-2. SYS 비밀번호 변경

SYSDBA 권한으로 접속한 상태에서 실행한다.

```sql
ALTER USER SYS IDENTIFIED BY [새로운_비밀번호];
```

SYS 계정은 직접 생성하는 계정이 아니라 데이터베이스 생성 과정에서 자동으로 만들어지는 계정이다.

## 6. SYSTEM 계정 접속

SYSTEM은 데이터베이스 운영 및 관리 작업을 수행하는 관리자 계정이다.

PDB 서비스에 접속하여 일반적인 SQL 및 관리 작업을 수행할 수 있다.

### 접속 명령어

```sql
CONNECT SYSTEM/[비밀번호]@//localhost:1521/ORCLPDB1
```

접속 확인:

```sql
SHOW USER;
SHOW CON_NAME;
```

### SYSTEM 계정의 주요 활용

- 사용자 및 권한 관리
- 테이블 및 데이터베이스 객체 관리
- 테이블스페이스 관리
- 데이터베이스 모니터링

SYSTEM과 SYS는 서로 다른 계정이며, SYSDBA 권한이 필요한 작업은 별도로 SYSDBA 인증을 사용한다.

## 7. TNS 설정

Mac에서 Oracle 접속 정보를 관리하기 위해 TNS 설정 파일을 생성했다.

### 7-1. 디렉터리 생성

```bash
mkdir -p ~/oracle/network/admin
```

### 7-2. tnsnames.ora 생성

파일 경로:

```text
~/oracle/network/admin/tnsnames.ora
```

파일 내용:

```text
ORCLPDB1 =
  (DESCRIPTION =
    (ADDRESS =
      (PROTOCOL = TCP)
      (HOST = localhost)
      (PORT = 1521)
    )
    (CONNECT_DATA =
      (SERVICE_NAME = ORCLPDB1)
    )
  )
```

### 7-3. 설정 확인

```bash
cat ~/oracle/network/admin/tnsnames.ora
```

참고: SQL Developer에서 Basic 연결 방식을 사용하는 경우 TNS 설정 파일 없이도 직접 접속할 수 있다.

## 8. SQL Developer 연결 설정

SQL Developer에서 신규 데이터베이스 연결을 생성한다.

### 8-1. SYSTEM 계정 연결

| 항목 | 설정값 |
|---|---|
| Username | SYSTEM |
| Password | 설정한 SYSTEM 비밀번호 |
| Hostname | localhost |
| Port | 1521 |
| Connection Type | Basic |
| Connection 방식 | Service Name |
| Service Name | ORCLPDB1 |
| Role | Default |

### 8-2. SYS 계정 연결

| 항목 | 설정값 |
|---|---|
| Username | SYS |
| Password | 설정한 SYS 비밀번호 |
| Hostname | localhost |
| Port | 1521 |
| Connection Type | Basic |
| Connection 방식 | Service Name |
| Service Name | ORCLCDB |
| Role | SYSDBA |

### 8-3. 연결 시 주의 사항

- SYSTEM 계정은 Role을 Default로 설정한다.
- SYS 계정은 Role을 SYSDBA로 설정한다.
- PDB에 접속할 때는 ORCLPDB1 서비스를 사용한다.
- CDB 전체 관리를 위해 SYSDBA로 접속할 때는 ORCLCDB 서비스를 사용한다.

## 9. 주요 오류 및 해결 과정

### ORA-12514: Listener does not currently know of service requested

**발생 원인**

요청한 서비스 이름이 Listener에 등록되어 있지 않거나 서비스 이름이 잘못 입력된 경우 발생한다.

**해결 방법**

```text
ORCLPDB1
```

서비스 이름을 정확하게 입력하고 Listener 상태를 확인한다.

### ORA-01017: Invalid username/password

**발생 원인**

사용자 이름 또는 비밀번호가 잘못되었거나 인증 방식이 일치하지 않는 경우 발생한다.

**해결 방법**

- 계정 및 비밀번호 재확인
- SQL Developer Role 설정 확인
- SYSTEM은 Default 선택
- SYS는 SYSDBA 선택

이번 실습에서는 SQL Developer의 Role 설정을 Default로 변경하여 SYSTEM 접속 문제를 해결했다.

### ORA-65066: The specified changes must apply to all containers

**발생 원인**

공통 사용자(Common User)의 변경 작업을 특정 PDB에서만 수행하려고 할 때 발생할 수 있다.

**해결 방법**

CDB$ROOT에서 공통 사용자 변경 작업을 수행하고 필요한 경우 `CONTAINER=ALL`을 사용한다.

### ORA-01031: Insufficient privileges

**발생 원인**

현재 접속한 계정에 해당 작업을 수행할 권한이 없는 경우 발생한다.

**해결 방법**

SYSDBA 권한으로 접속한 뒤 필요한 관리 작업을 수행한다.

## 10. 최종 접속 구조

| 계정 | 접속 서비스 | Role | 사용 목적 |
|---|---|---|---|
| SYS | ORCLCDB | SYSDBA | CDB 전체 관리 |
| SYSTEM | ORCLPDB1 | Default | 데이터베이스 관리 |
| HR | ORCLPDB1 | Default | SQL 실습 |

## 11. 향후 실습 계획

- Oracle 사용자 생성 및 권한 관리
- Tablespace 및 Datafile 관리
- Oracle Database 백업 및 복구
- RMAN 백업 및 복구 실습
- Flashback 기술 실습
- Oracle 성능 모니터링
- Linux 환경에서 Oracle 운영 및 관리

---

**프로젝트 목적**

Docker 기반 Oracle Database 19c 환경을 구축하고, CDB/PDB 구조와 Listener, 사용자 인증, SQL Developer 연결 과정을 직접 경험하면서 Oracle DBA의 기초 운영 환경을 익히는 것을 목표로 한다.
