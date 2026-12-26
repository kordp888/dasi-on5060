<p align="center">
  <img src="./docs/hero.png" alt="다시ON5060, 말로 물으면 지금 할 한 단계만 알려주는 시니어 앱">
</p>

<h1 align="center">다시ON5060</h1>

<p align="center">
  <strong>말로 물어보시면, 지금 필요한 한 단계만 안내합니다.</strong><br>
  디지털 환경이 낯선 사용자를 위한 한국어 음성 우선 생활 도우미입니다.
</p>

<p align="center">
  <a href="https://dasion-app.vercel.app"><strong>Live MVP 사용하기</strong></a>
  ·
  <a href="#음성-응답-흐름">응답 설계 보기</a>
</p>

## 제품 경험

<table>
  <tr>
    <th>말로 묻는 홈</th>
    <th>휴대폰 기종 확인</th>
    <th>자기소개서 첫 질문</th>
  </tr>
  <tr>
    <td><img src="./docs/screenshots/home.png" alt="다시ON5060 음성 질문 홈 화면"></td>
    <td><img src="./docs/screenshots/device.png" alt="다시ON5060 휴대폰 기종 선택 화면"></td>
    <td><img src="./docs/screenshots/resume.png" alt="다시ON5060 자기소개서 첫 질문 화면"></td>
  </tr>
</table>

사용자는 어려운 메뉴를 탐색할 필요가 없습니다. 궁금한 작업을 말하면 서비스가 질문을
듣고, 화면에서 지금 해야 할 행동만 짧은 한국어로 안내하고, 같은 내용을 음성으로
읽어드립니다.

- 큰 글씨와 높은 대비를 사용합니다.
- 한 화면에서 한 가지 결정에 집중합니다.
- 확실하지 않은 위치, 색, 모양을 지어내지 않습니다.
- 송금이나 결제가 언급되면 절차보다 주의를 먼저 안내합니다.

## 음성 응답 흐름

<p align="center">
  <img src="./docs/diagrams/voice-flow.svg" alt="사용자 음성에서 화면 안내와 음성 낭독까지 이어지는 다시ON5060 응답 흐름">
</p>

브라우저 STT는 iOS에서 `interimResults`와 `continuous`를 활성화합니다. Edge
Function은 열 가지 안내 규칙을 적용하고 `instruction`, `needsDeviceInfo`, `done`
형식으로 응답합니다. 화면에는 `instruction`을 보여주고 `spokenText`로 분리해
낭독합니다. 서버 환경이 설정되지 않은 데모에서는 `MOCK_STEPS`로 흐름을 유지합니다.

## 공개 가능한 안전 규칙

| 원칙 | 적용 방식 |
|---|---|
| 위치를 단정하지 않습니다. | 버튼 이름과 확인 가능한 생김새로 안내합니다. |
| 색과 모양을 지어내지 않습니다. | 확실하지 않으면 이름만 사용합니다. |
| 금융 행동에는 주의를 먼저 말합니다. | 송금과 결제 절차보다 확인 안내를 먼저 제공합니다. |

## 제품 의도

다시ON5060은 버튼을 대신 눌러주는 도구가 아닙니다. 사용자가 스스로 다음 행동을
이해하고 완료할 수 있도록, 복잡한 설명을 지금 실행할 수 있는 한 단계로 줄입니다.

제가 기획하고 구현한 앱이며, 구현에는 Claude Code를 활용했습니다.

<p align="center">
  Built by <a href="https://github.com/kordp888">Derrick Hwang</a>
</p>
