# 개발 서버를 다시 켰는데 인증서 갱신은 왜 기다릴까?

**개발 API 서버는 부팅 45초 뒤에 인증서 갱신이 필요한지 확인한다.** 아직 유효기간이 충분하면 점검이 성공해도 만료일은 그대로다.

통합 Swagger를 열면 브라우저는 서버가 제시한 **HTTPS 인증서**를 확인한다. 이 인증서는 지금 연결한 서버가 해당 도메인의 서버인지 확인하는 데 쓰이며 유효기간이 있다. 만료되면 직원이 로그인하거나 API를 호출하기 전부터 브라우저에 보안 경고가 뜰 수 있다.

| 팀원이 여는 주소 | 인증서를 점검하는 곳 |
| --- | --- |
| 개발 API·Swagger · `cog-erp.duckdns.org` | 개발 EC2(가상 서버)의 `erp-cert-renew.timer` |
| [Grafana](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus) · `cog-monitor.duckdns.org` | 개발 API와 같은 EC2의 `erp-cert-renew.timer` |
| Jenkins · `cog-jenkins.duckdns.org` | Jenkins EC2의 `erp-jenkins-cert.timer` |

개발 서버는 API와 [Grafana의 인증서](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/nginx/setup-https.sh)를 각각 발급받고 같은 타이머로 점검한다. Jenkins 서버는 자체 타이머로 점검한다. 아래 45초 설정과 로그 예시는 **개발 API 서버** 기준이다. [Nginx 도메인 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/tree/main/deploy/nginx)

## 서버를 켜면 어떤 일이 일어날까?

1. **예약 실행기가 점검을 시작한다.** 개발 서버의 systemd 타이머는 부팅 후 45초에 갱신 작업을 호출하도록 설정돼 있다. 서버가 켜져 있는 동안에는 서버 시각 기준 자정과 정오에도 점검한다.
2. **Certbot이 갱신 시기를 확인한다.** Certbot은 인증서를 관리하는 도구다. 갱신할 시기가 됐으면 새 인증서를 받고, 유효기간이 충분하면 기존 인증서를 유지한다.
3. **Nginx가 인증서를 다시 읽는다.** 점검 명령이 성공하면 브라우저의 HTTPS 연결을 받는 Nginx가 설정을 다시 읽는다. 새 인증서가 발급됐다면 이후 연결에서 사용한다.

예전에는 타이머가 제때 작업을 호출해도 Certbot 자체에서 임의의 시간만큼 더 기다릴 수 있었다. 서버를 켜고 바로 연동을 확인하는 팀원 입장에서는 점검이 언제 시작됐는지 알기 어려웠다. 아래 옵션을 추가해 Certbot이 호출되면 곧바로 갱신 필요 여부를 판단하도록 했다. 실제 갱신에 걸리는 시간은 처리 결과에 따라 달라진다. [갱신 명령을 바꾼 커밋](https://github.com/Hyundai-Autoever-4th-ERP/infra/commit/6758f318c35c317223b90b4980890062afc94e8e)

```diff
-ExecStart=/usr/local/sbin/erp-certbot renew --quiet
+ExecStart=/usr/local/sbin/erp-certbot renew --quiet --no-random-sleep-on-renew
```

## 재부팅한 날에는 어떤 로그를 볼까?

**팀원이 접속 상태를 확인할 때**는 브라우저에서 해당 도메인을 열고 주소창의 사이트 정보 → 연결 보안 정보 → 인증서에서 도메인과 만료일을 확인한다. 갱신 전후의 만료일을 비교하면 브라우저가 새 인증서를 받았는지 알 수 있다.

**운영자가 점검 과정을 확인할 때**는 개발 EC2에서 다음 두 명령을 실행한다.

| 확인할 질문 | 읽기 전용 명령 | 결과에서 볼 곳 |
| --- | --- | --- |
| 타이머가 작업을 호출했나? | `systemctl list-timers --all erp-cert-renew.timer` | `LAST`는 마지막 호출 시각, `NEXT`는 다음 예정 시각이다. |
| 호출된 작업이 끝났나? | `journalctl -b -u erp-cert-renew.service --no-pager` | 이번 부팅 이후 작업의 시작·종료 시각과 실패 메시지를 확인한다. |

작업이 성공했는데 만료일이 그대로라면 갱신 시기가 남았을 수 있다. 타이머 기록은 **언제 점검했는지**, 브라우저 인증서는 **어떤 인증서를 실제로 제공하는지** 보여 준다.
