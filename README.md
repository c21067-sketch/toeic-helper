# 토익 단어장 — 안드로이드 앱

토익 빈출 단어 1000개(19개 주제)를 간격 복습으로 외우고, Part 5 문법 문제와 회화 연습까지 하는 단어장 앱입니다.

```
www/index.html           앱 본체 (파일 하나) — 안드로이드 앱(APK)에 들어가는 것
index.html · sw.js ...   예전 웹(PWA) 버전 — 그대로 두었습니다
assets/icon-only.png     앱 아이콘 원본
capacitor.config.json    안드로이드 앱 설정 (앱 이름 · 색)
package.json             안드로이드 래퍼(Capacitor 9)와 플러그인 버전 고정
keystore/debug.keystore  APK 서명 키 (업데이트해도 같은 앱으로 인식되게 하는 용도)
.github/workflows/       GitHub가 APK를 자동으로 만들어 주는 설정
```

## APK 받기

1. 저장소의 **Actions** 탭 → ‘Android APK 만들기’ → 가장 위 실행을 엽니다. (`www/index.html` 등을 바꿔 올리면 자동으로 시작되고, **Run workflow** 로 직접 시작할 수도 있어요.)
2. 실행 화면 아래 **Artifacts → toeic-helper-apk** 를 내려받아 압축을 풀면 `app-debug.apk` 가 나옵니다.
3. 휴대폰으로 옮겨 설치합니다. (처음에는 ‘출처를 알 수 없는 앱 설치’를 허용해야 해요.)

## 앱 안에서

- **‘이전’ 버튼**: 열린 창 → 닫기, 회화 상황 → 회화 목록, 다른 탭 → 학습 탭, 학습 탭에서는 “앱을 종료할까요?”를 묻습니다.
- **발음 듣기**: 휴대폰의 음성 읽기(TTS) 엔진을 씁니다. 소리가 안 나면 설정 → 음성 읽기(TTS)에서 영어 음성을 받아 두세요.
- **학습 기록 백업**: ‘JSON 내보내기’를 누르면 공유 창이 열려 내 파일에 저장하거나 보낼 수 있어요.
- 학습 기록은 휴대폰 안에 저장됩니다.

## 단어 목록 (2026-12 검수)

예전 목록 1000개 중 488개는 그대로 두고, 512개를 토익 빈출 단어로 바꿨습니다.
바꾼 것: 토익에 거의 안 나오는 어려운 시험용 단어(abjure, aegis, apostasy 등), IT·무역 전문 용어(webhook, schema, demurrage, incoterms 등),
같은 단어의 파생형 중복(endorse/endorsement/endorser 등), 이름이 깨진 항목(oversee-role, layover-stay 등).
