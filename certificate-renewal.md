# 개발 서버를 다시 켰는데 인증서 갱신은 왜 기다릴까?

개발 API 도메인은 `cog-erp.duckdns.org`, Jenkins 도메인은 `cog-jenkins.duckdns.org`다. 각 EC2에서 인증서를 갱신한다. 개발 서버는 `erp-cert-renew.timer`, Jenkins는 `erp-jenkins-cert.timer`로 갱신 시각을 확인한다. [Nginx 도메인 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/tree/main/deploy/nginx)

개발 EC2를 오래 꺼 두면 인증서 갱신을 확인할 시각도 지나간다. 그래서 서버를 켠 뒤 45초가 지나면 갱신 작업을 호출하고, 평소에는 자정과 정오에 다시 확인하도록 systemd 타이머를 설정했다.

그런데 45초는 **Certbot을 호출하는 시점**이다. 기존 명령인 `renew --quiet`에는 Certbot 자체의 무작위 대기가 남아 있었다. 타이머가 제때 실행돼도 갱신 확인은 뒤로 밀릴 수 있었다. 서버를 켜고 곧바로 HTTPS로 연동을 확인하는 개발 환경에서는 이 차이가 중요했다.

수정한 건 갱신 명령 한 줄이다.

```diff
-ExecStart=/usr/local/sbin/erp-certbot renew --quiet
+ExecStart=/usr/local/sbin/erp-certbot renew --quiet --no-random-sleep-on-renew
```

갱신할 때가 됐는지는 그대로 Certbot이 판단한다. 달라진 건 타이머가 깨운 뒤 바로 그 판단을 시작한다는 점이다. 명령이 성공하면 systemd가 NGINX를 reload해 갱신된 인증서를 읽을 수 있게 한다. [갱신 명령을 바꾼 커밋](https://github.com/Hyundai-Autoever-4th-ERP/infra/commit/6758f318c35c317223b90b4980890062afc94e8e)

## 재부팅한 날에는 어떤 로그를 볼까?

개발 EC2에서 아래 두 명령을 차례로 본다.

```sh
systemctl list-timers --all erp-cert-renew.timer
journalctl -b -u erp-cert-renew.service --no-pager
```

첫 명령의 LAST와 NEXT는 타이머가 언제 서비스를 깨웠는지 알려 준다. 두 번째 명령은 이번 부팅에서 갱신 서비스가 실제로 시작하고 종료한 시각을 보여 준다. 타이머가 제때 실행됐는데 서비스 종료만 늦었다면 타이머 주기를 줄여도 그 대기 시간은 해결되지 않는다. 이번 수정에서 Certbot 실행 옵션을 바꾼 이유다.

**부팅 후 45초가 지나도 갱신 확인이 늦어졌던 이유는 Certbot 자체의 무작위 대기였다.** 이 대기를 없애면 타이머가 호출하는 즉시 갱신 필요 여부를 검사한다. 아직 갱신할 때가 아니어도 명령은 성공하므로, 실제로 새 인증서가 적용됐는지는 HTTPS로 제공되는 인증서의 만료일로 확인한다.
