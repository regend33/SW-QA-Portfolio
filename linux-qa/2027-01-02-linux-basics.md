# 리눅스 기초 명령어 실습

- 학습일: 2027년 1월 2일
- 환경: VirtualBox의 Ubuntu Server 24.04.5 LTS
- 구분: 개인 학습 기록 (정식 테스트 수행 통계 제외)

설명과 실습 과제는 AI의 도움을 받았으며 명령어 입력, 결과 확인, 일부 명령어 및 기대 결과 작성은 직접 수행했다. 아래 내용은 실제 관찰 결과와 학습 중의 수정 과정을 정리한 기록이다.

## 1. 경로 및 파일 관리

| 명령어 | 실습 내용 및 확인 결과 |
| --- | --- |
| `pwd` | 현재 절대 경로 확인 |
| `ls`, `ls -a`, `ls -al` | 일반 항목, 숨김 항목, 상세 정보 확인 |
| `cd ..`, `cd regend33` | 상위 디렉터리 이동 후 홈 디렉터리로 복귀 |
| `mkdir qa-practice` | 실습 디렉터리 생성 후 이동 및 경로 확인 |
| `touch test.txt`, `ls -l` | 빈 파일 생성 및 0바이트 확인 |
| `cp test.txt backup.txt` | 복사본 생성과 내용, 크기, 권한 비교 |
| `mv backup.txt result.txt` | 이름 변경 및 내용 유지 확인 |
| `rm result.txt` | 대상 파일 삭제 및 원본 유지 확인 |

상대 경로와 절대 경로를 구분하는 방법, 명령어와 인수 사이에 공백이 필요하다는 점을 확인했다. 처음에는 `cd/regend33`을 예상했으나 `cd regend33`과 `cd /regend33`의 의미를 비교하며 이해했다.

## 2. 파일 권한 변경

접근 권한은 파일 종류 1자리와 소유자·소유 그룹·그 외 사용자에 대한 각 3자리로 구분된다. 읽기(r), 쓰기(w), 실행(x)을 각각 4, 2, 1로 계산하고 각 사용자 범주의 합을 세 자리 숫자로 표현한다.

| 실습 명령어 | 기대 결과 | 실제 결과 |
| --- | --- | --- |
| `chmod g-w test.txt` | `-rw-r--r--` | 일치 |
| `chmod u+x test.txt` | `-rwxr--r--` | 일치 |
| `chmod u-x test.txt` 후 `chmod o-r test.txt` | `-rw-r-----` | 최종 결과 일치 (중간 상태 미확인) |
| `chmod 754 test.txt` | `-rwxr-xr--` | 일치 |
| `chmod 640 test.txt` | `-rw-r-----` | 일치 |

처음에는 세 사용자 범주의 권한 숫자를 모두 합산했으나, 범주별 숫자를 별도로 계산한다는 점을 익혔다. 이후 754와 640을 직접 계산하고 명령어로 검증했다. 위 결과는 권한 표시의 변경을 확인한 것으로, 별도 계정에서 실제 접근 가능 여부를 검증한 것은 아니다.

## 3. 파일 내용 작성 및 비교

| 실습 | 실제 관찰 |
| --- | --- |
| `echo "QA Test" > test.txt` | 내용 저장, 줄바꿈 포함 8바이트 |
| `echo "Linux Practice" >> test.txt` | 기존 내용 유지 및 추가, 총 23바이트 |
| `cp test.txt backup.txt` | 두 파일 모두 23바이트, 내용과 일반 접근 권한 일치 |
| `diff -s test.txt backup.txt` | 동일하다는 메시지 확인 |
| 복사본에 `Error` 추가 후 `diff test.txt backup.txt` | `2a3`, `> Error` 출력 |
| 복사본 이름 변경 후 삭제 | 기존 파일 내용 유지 확인 |

추가 실습에서는 새로 추가된 15바이트만 예상했다가 기존 8바이트가 유지되는 점을 반영해 23바이트로 수정했다. `>`의 덮어쓰기와 `>>`의 추가 동작, `echo`가 추가하는 줄바꿈을 이해했다.

## 4. 검색 및 가상 로그 분석

| 명령어 | 확인 결과 |
| --- | --- |
| `grep "QA" test.txt` | `QA Test` 출력 |
| `grep "qa" test.txt` | 출력 없음 |
| `grep -i "qa" test.txt` | `QA Test` 출력 |

대소문자 무시 기능을 실습하는 과정에서 최초에는 대문자로 검색했다. 소문자 검색 조건으로 다시 실행해 옵션의 실제 동작을 확인했다. 적절한 테스트 데이터의 중요성을 학습한 사례다.

가상 로그 파일 `server.log`에 정상, 오류, 경고 메시지를 작성하고 오류 로그를 검색했다. 이후 오류 메시지 2개를 추가했다.

```text
INFO: Server started
ERROR: Connection failed
INFO: Connection restored
WARNING: High memory usage
ERROR: Request timeout
ERROR: Database connection failed
```

| 명령어 | 실제 관찰 |
| --- | --- |
| `cat server.log` | 총 6줄 확인 |
| `grep -n "ERROR" server.log` | 2, 5, 6번째 줄 출력 |
| `grep -c "ERROR" server.log` | 3 출력 |
| `grep -v "INFO" server.log` | 오류 3줄과 경고 1줄 출력 |

처음에는 `grep -c`를 글자 수로 해석했으나 일치하는 줄의 수를 반환한다는 점을 학습했다. 응용 실습에서 개수 확인을 누락했다가 명령어를 추가로 실행해 결과 3을 확인했다.

이 로그는 개인 실습용으로 직접 구성한 테스트 데이터이며 실제 시스템 장애 기록이 아니다.

## 5. 실제 시스템 로그 및 자원 확인

- `journalctl -n 10`: 최근 실제 시스템 로그 조회, CRON 및 시스템 통계 수집 서비스 기록 확인
- `journalctl -p warning -n 20 --no-pager`: 경고 이상 메시지 조회
- `journalctl -b --no-pager | grep -i "rcu"`: 현재 부팅 이후 RCU 관련 메시지 추출
- `uptime`: 평균 시스템 부하 및 로그인 사용자 확인
- `free -h`: 전체 메모리 약 3.8GiB, 가용 메모리 약 3.4GiB, 스왑 사용 0 확인
- `df -h`: 루트 파일시스템 사용률 43% 확인
- `top`: 실행 중인 프로세스 목록과 CPU·메모리 사용률 표시 확인

실행 중 발견한 커널 경고는 [별도 문제 관찰 기록](troubleshooting.md)에 정리한다.

## 6. 다음 학습

네트워크와 SSH 접속, 서버·클라이언트 구성, 서비스 상태 관리 및 장애 복구 실습은 이후 단계에서 진행한다. 이번 기록은 개인 학습 과정의 증거이며 실제 제품의 품질이나 정식 시험 수행 실적을 의미하지 않는다.
