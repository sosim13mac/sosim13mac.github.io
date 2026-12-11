---
layout: post
title: "서버비 0원으로 24시간 웹 모니터링 봇 만들기 (Cloudflare Workers 무료 Cron + 텔레그램)"
date: 2026-12-11 10:40:00 +0900
categories: [IT]
image: /assets/images/cron-monitor-hero.svg
---

내 사이트가 새벽 3시에 죽으면, 아침에 손님이 먼저 알려 줍니다. 서버 한 대 없이, 5분마다 내 사이트를 체크하고 이상이 생기면 텔레그램으로 알려 주는 봇을 만들 수 있습니다. 비용은 0원입니다. Cloudflare Workers 무료 플랜의 Cron 트리거를 쓰면 됩니다.

![서버비 0원으로 24시간 웹 모니터링 봇 만들기](/assets/images/cron-monitor-hero.svg)

<div class="callout">
<p><strong>3줄 요약</strong></p>
<ul>
<li>Cloudflare Workers 무료 플랜으로 <strong>5분마다 사이트를 체크</strong>하고, 다운되면 <strong>텔레그램으로 알림</strong>을 받습니다.</li>
<li>코드는 <strong>약 50줄</strong>, 서버도 결제 카드도 필요 없이 <strong>무료 한도 안</strong>에서 돌아갑니다.</li>
<li>KV에 이전 상태를 저장해 <strong>"죽었을 때"와 "다시 살아났을 때" 한 번씩만</strong> 알려 줍니다.</li>
</ul>
</div>

이 글은 2026년 12월 11일 기준, Cloudflare 공식 문서(Workers 제한 사항·Cron Triggers·Workers KV·Workers Logs)를 기준으로 정리했습니다. 무료 한도는 바뀔 수 있으니 배포 전에 Cloudflare 대시보드의 요금제 화면을 한 번 확인하세요.

## 시작하기 전에: 필요한 것 3가지

준비물은 딱 3가지입니다. 서버도, 결제 카드도 필요 없습니다.

- **Cloudflare 계정** — 무료 플랜이면 됩니다. 가입할 때 결제 카드 등록은 필요 없습니다.
- **텔레그램 계정** — 알림을 받을 채팅 앱입니다. 봇은 1단계에서 만듭니다.
- **감시할 사이트 URL** — 내 블로그나 홈페이지 주소입니다. 여러 개도 됩니다.

## 어떻게 돌아가나요? (구조)

![모니터링 봇 동작 구조](/assets/images/cron-monitor-flow.svg)

<ol class="step-list">
<li>Cron 트리거가 5분마다 Worker의 <code>scheduled()</code>를 깨웁니다.</li>
<li>Worker가 내 사이트에 접속해 상태 코드가 정상인지 확인합니다.</li>
<li>결과를 KV에 저장된 이전 상태와 비교합니다.</li>
<li>"정상 → 장애"로 바뀌었을 때만 텔레그램으로 알림을 보내고, "장애 → 정상"이면 복구 알림을 보냅니다.</li>
</ol>

상태가 그대로면 아무것도 보내지 않기 때문에, 텔레그램이 알림으로 도배되지 않습니다.

## 무료로 어디까지 되나요?

| 항목 | 무료 플랜 | 유료 (월 5달러부터) |
|---|---|---|
| Cron 트리거 | 계정당 5개 | 1,000개 |
| 실행 간격 | 최소 1분 | 최소 1분 |
| CPU 시간 1회당 | 10ms | 5분 (기본 30초) |
| 최대 실행 시간 | 15분 | 15분 |
| 하루 요청 수 | 10만 회 | 제한 없음 |
| 한 번에 부를 수 있는 외부 요청 | 50개 | 1만 개 |
| 로그 보관 | 7일 | 7일 |

<div class="amount-cards">
<div class="amount-card">
<p class="amount">0원</p>
<p>월 비용 (무료 한도 안)</p>
<p class="amount-total">서버·결제 카드 불필요</p>
</div>
<div class="amount-card">
<p class="amount">5개</p>
<p>Cron 트리거 (계정당)</p>
<p class="amount-total">하나로 여러 사이트 체크</p>
</div>
<div class="amount-card">
<p class="amount">1분</p>
<p>가장 짧은 실행 간격</p>
<p class="amount-total">이 글은 5분 간격 사용</p>
</div>
</div>

CPU 10ms가 빡빡해 보이지만, "계산" 시간만 잽니다. 사이트에 접속해서 응답을 기다리는 시간은 CPU 시간에 들어가지 않습니다. 그래서 "접속해서 상태 코드만 확인"하는 모니터링에는 10ms로 충분합니다. 무거운 계산을 시키면 바로 한도를 넘으니, 체크 로직은 가볍게 유지하세요.

## 1단계: 텔레그램 봇 만들기 (5분)

<ol class="step-list">
<li>텔레그램에서 <strong>@BotFather</strong>를 열고 <code>/newbot</code>으로 봇을 만듭니다. 받은 토큰은 절대 코드에 직접 적지 않습니다.</li>
<li>만든 봇에게 아무 말이나 한 번 보냅니다.</li>
<li>브라우저에서 <code>https://api.telegram.org/bot&lt;토큰&gt;/getUpdates</code>를 열어 <code>chat id</code>(숫자)를 확인합니다.</li>
<li>토큰과 chat id는 아래 명령으로 Worker 시크릿에 저장합니다.
<br><code>npx wrangler secret put TELEGRAM_BOT_TOKEN</code><br><code>npx wrangler secret put TELEGRAM_CHAT_ID</code></li>
</ol>

## 2단계: Worker 코드 작성 (약 50줄)

`wrangler.toml`에 스케줄을 적습니다. `*/5 * * * *`는 5분마다 실행한다는 뜻입니다.

```toml
name = "uptime-monitor"
main = "src/index.js"
compatibility_date = "2026-12-11"

[triggers]
crons = ["*/5 * * * *"]

[[kv_namespaces]]
binding = "STATE"
id = "<KV 네임스페이스 ID>"
```

`src/index.js` 전체 코드입니다. 사이트 목록만 바꾸면 바로 쓸 수 있습니다.

```js
const SITES = [
  { name: "내 블로그", url: "https://sosim13mac.github.io/" },
  // 여기에 감시할 사이트를 추가하면 됩니다
];

export default {
  async scheduled(event, env, ctx) {
    ctx.waitUntil(this.checkAll(env));
  },

  async checkAll(env) {
    for (const site of SITES) {
      const nowUp = await this.isUp(site.url);
      const prev = await env.STATE.get(site.url); // "UP" 또는 "DOWN"
      const now = nowUp ? "UP" : "DOWN";
      if (prev !== now) {
        await env.STATE.put(site.url, now);
        await this.notify(env, prev === null
          ? `🔍 모니터링 시작: ${site.name} (${now})`
          : nowUp
            ? `✅ 복구됨: ${site.name} 다시 살아났어요`
            : `🚨 장애 감지: ${site.name} 접속이 안 돼요 (${site.url})`);
      }
    }
  },

  async isUp(url) {
    try {
      const res = await fetch(url, { method: "GET", redirect: "follow" });
      return res.ok; // 200~299면 정상
    } catch {
      return false;
    }
  },

  async notify(env, text) {
    await fetch(`https://api.telegram.org/bot${env.TELEGRAM_BOT_TOKEN}/sendMessage`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ chat_id: env.TELEGRAM_CHAT_ID, text }),
    });
  },
};
```

KV 무료 한도는 하루 읽기 10만 회, 쓰기 1천 회입니다. 5분마다 1개 사이트를 체크하면 하루 288회 읽기·쓰기라 여유가 있습니다. 쓰기는 상태가 바뀔 때만 하므로 사이트가 늘어도 부담이 크지 않습니다.

## 3단계: 배포하고 확인하기

<ol class="step-list">
<li><code>npx wrangler kv namespace create STATE</code>로 KV를 만들고, 나온 ID를 <code>wrangler.toml</code>에 넣습니다.</li>
<li><code>npx wrangler secret put TELEGRAM_BOT_TOKEN</code>, <code>TELEGRAM_CHAT_ID</code>를 저장합니다.</li>
<li><code>npx wrangler deploy</code>로 배포합니다.</li>
<li>대시보드 Workers &amp; Pages → 해당 Worker → Settings → Triggers에서 Cron이 등록됐는지 확인합니다.</li>
<li>로컬 테스트는 <code>npx wrangler dev</code>로 실행한 뒤, <code>http://localhost:8787/cdn-cgi/local/scheduled?cron=*/5+*+*+*+*</code>로 스케줄 실행을 흉내 내 봅니다.</li>
</ol>

## 꼭 알아야 할 함정 6가지

<div class="checklist">
<ul>
<li><strong>시간은 UTC입니다.</strong> "한국 시간 9시"가 아니라 "UTC 0시"로 적어야 합니다. 5분 간격처럼 자주 돌리면 신경 쓸 일이 없습니다.</li>
<li><strong>요일은 1=일요일입니다.</strong> 월~금만 체크하려면 2-6을 씁니다. 0이 아니라 1부터 시작한다는 점이 헷갈리기 쉽습니다.</li>
<li><strong>트리거는 계정당 5개입니다.</strong> 사이트가 여러 개면 트리거를 늘리지 말고, 하나의 트리거에서 여러 사이트를 한 번에 체크하세요.</li>
<li><strong>실패해도 Cloudflare가 다시 실행하지 않고, 알림도 보내 주지 않습니다.</strong> "사이트가 죽었다"는 알림은 오는데, "봇 자체가 멈췄다"는 알림은 안 온다는 뜻입니다. 일주일에 한 번은 대시보드 Cron Events를 확인하세요.</li>
<li><strong>배포하면 트리거 목록이 통째로 바뀝니다.</strong> <code>wrangler.toml</code>에서 <code>crons</code>를 빼고 배포하면 트리거가 사라집니다.</li>
<li><strong>변경 후 반영까지 최대 15분이 걸릴 수 있습니다.</strong> 바로 안 돌아간다고 지우고 다시 만들지 마세요.</li>
</ul>
</div>

## 무료 대안과 비교

| 방법 | 최소 간격 | 비용 | 장점 | 단점 |
|---|---|---|---|---|
| **Cloudflare Workers Cron** | 1분 | 0원 | 코드로 자유롭게 제어, 텔레그램 연동 쉬움 | 코드 작성 필요, 트리거 5개 제한 |
| GitHub Actions 스케줄 | 5분 | 0원 | 코드만 있으면 됨 | 바쁠 때 늦거나 건너뜀 |
| cron-job.org | 1분 | 0원 | 가입만 하면 됨, 코드 불필요 | 내 URL을 호출만 함, 조건 분기 불가 |
| UptimeRobot 무료 | 5분 | 0원 | 대시보드·알림 내장 | 무료는 5분 간격, 모니터링 50개 제한 |

"내 조건대로 움직이는 봇"이 필요하면 Cloudflare Workers, "그냥 죽었는지 알고 싶다"면 UptimeRobot이나 cron-job.org가 빠릅니다.

## 마무리

- 서버 없이 0원으로, 5분 간격 모니터링 봇이 됩니다.
- 숫자만 기억하세요: **트리거 5개, CPU 10ms, 1분 간격, UTC**.
- 이 글의 코드는 그대로 복사해서 쓰면 됩니다. 감시할 사이트만 `SITES`에 추가하세요.

출처: [Cloudflare Workers 제한 사항](https://developers.cloudflare.com/workers/platform/limits/) · [Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) · [Cloudflare Workers KV 제한 사항](https://developers.cloudflare.com/kv/platform/limits/) · [Cloudflare Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) · [텔레그램 Bot API](https://core.telegram.org/bots/api)
