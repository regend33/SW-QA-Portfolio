# 문제 관찰 및 로그 확인 기록

## RCU Stall 경고 발생

- 관찰일: 2027년 1월 2일
- 환경: VirtualBox 7.2.24, Ubuntu Server 24.04.5 LTS, 가상 CPU 2개
- 상황: 로그인 이후 기본 명령어 실습 중 자리를 비웠다가 돌아오자 터미널에 커널 경고가 표시되어 있었다.

### 관찰한 메시지

다음은 화면에서 확인한 주요 메시지 일부다.

```text
rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
rcu: rcu_preempt kthread timer wakeup didn't happen for 59849 jiffies!
rcu: Possible timer handling issue on cpu=1
rcu: rcu_preempt kthread starved for 59852 jiffies!
rcu: RCU grace-period kthread stack dump:
```

### 확인 과정 및 결과

1. 화면에서 CPU 작업 처리 지연과 타이머 관련 경고를 확인했다.
2. `pwd` 등 기본 명령어를 실행해 시스템이 계속 정상적으로 응답하는지 확인했다. 명령어 실행에는 문제가 없었다.
3. 이후 `journalctl -p warning -n 20 --no-pager`를 실행해 해당 경고가 실제 시스템 저널에도 남아 있음을 확인했다.
4. `journalctl -b --no-pager | grep -i "rcu"`를 실행해 정상 부팅 초기화 기록과 경고 발생 기록을 구분했다. 경고가 기록된 시각은 시스템 로그 기준 12:02:11이었다.
5. `uptime`, `free -h`, `df -h`, `top`을 통해 이후 시스템 상태 및 프로세스 정보를 확인했다.

### 현재 판단

- 커널 경고 발생 자체는 확인했다.
- 관찰 후 기본 명령어 실행은 정상적으로 진행됐다.
- 가상 CPU 처리 지연이나 타이머 문제 등이 가능한 설명이지만, 정확한 원인을 확인하거나 재현하지 못했다.
- 원인 미확인 상태이므로 제품 결함으로 확정하지 않았다.
- 경고가 반복되거나 응답 불가 현상이 발생하면 추가 로그 확보 및 재현 조건 확인이 필요하다.

참고 자료: [Linux 커널 공식 문서 — RCU CPU Stall Detector](https://docs.kernel.org/RCU/stallwarn.html)

이 문서는 개인 환경에서 발생한 현상의 관찰 기록이며, 실제 제품의 결함 보고서는 아니다.
