# 🛠️ Development & Database Environment Setup

본 문서는 Apple Silicon(M Series) MacOS 환경에서 Docker를 활용해 Oracle Database 19c 실습 환경 및 데이터 파이프라인 개발 환경을 구축한 과정을 기록한 가이드입니다.

---

## 1. 개발 환경 스펙 (Specification)

- **Hardware:** Mac (Apple Silicon M Series)
- **OS:** MacOS Taeho
- **Virtualization:** Docker Desktop
- **DBMS:** Oracle Free 23c/21c
- **Client Tools:** Oracle SQL Developer, VS Code
- **Language/Runtime:** Python 3.10+, Bash Shell

```bash
# Docker: 애플리케이션을 컨테이너로 실행하고 관리
          Oracle 같은 데이터베이스를 컨테이너에서 실행
          이미지 다운로드, 컨테이너 생성, 실행, 삭제 등 


```

---

## 2. Docker 기반 오라클 19c 컨테이너 구축
```bash
# Oracle Free 23c/21c 설치
docker run -d \
  --name oracle-free \
  -p 1521:1521 \
  -p 5500:5500 \
  -e ORACLE_PASSWORD=oracle \
  gvenzl/oracle-free
```
<img width="892" height="612" alt="스크린샷 2026-11-13 오후 2 51 07" src="https://github.com/user-attachments/assets/72aba625-68a3-42e2-8b50-2be1b0c685ef" />

---

## 3. Oracle HR Sample Schema Setup

```bash
# Oracle 접속
docker exec -it oracle-free sqlplus system/oracle@FREEPDB1

# 현재 접속한 DB 확인
show con_name;
[ CON_NAME
  ------------------------------
  FREEPDB1                      ]

# Oracle 공식 샘플 스키마 GitHub1.
  1. Code → Download ZIP
  2. 압축 해제
  3. db-sample-schemas/human_resources 폴더 찾기

# HR user 계정 상태 확인
select username, account_status from dab_users where username = 'HR';


# Docker로 폴더 복사
docker cp "/Users/dong84/Downloads/db-sample-schemas-main/human_resources" oracle-free:/tmp/human_resources
  * 맥에 있는 파일을 Docker Container 내부에서도 실행할 수 있도록 옮김

# Docker Container 내부 terminal 접속
docker exec -it oracle-free bash

# 설치 파일 첫 80줄 내용 확인
head -80 /tmp/human_resources/hr_install.sql

# 설치 파일 80~200줄 확인
sed -n '80,200p' /tmp/human_resources/hr_install.sql


<< SYSDBA >>
# 기존 접속중인 HR user kill
1. SID, Serial# 확인
select sid, SERIAL# from v$session where username = 'HR';
       SID    SERIAL#
---------- ----------
	17	 5568

2. user kill
alter system kill session '17,5568' immediate;


<< Docker Terminal >>
# SYSTEM 계정으로 FREEPDB1 DB 접속, hr_install.sql 파일 실행
sqlplus system/oracle@FREEPDB1 @/tmp/human_resources/hr_install.sql

# 설치 확인
1. sqlplus hr/hr@FREEPDB1
2. select table_name from user_tables;

