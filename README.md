# 배움기차

만 4~7세 아이를 위한 한국어·영어 듣기, 말하기, 읽기, 쓰기와 문제 풀기 앱의 배포 파일입니다.

- 안드로이드 8.0 이상 휴대폰과 태블릿: `Malnori_v숫자_Android.apk`
- Windows 10, 11: `Malnori_v숫자_Windows.exe` (Edge 또는 Chrome 필요)

앱을 한 번 설치하면 새 버전을 스스로 찾습니다. 받은 파일은 서명과 SHA-256이 맞을 때만 씁니다.

## 개인정보

- 학습기록은 쓰는 기기 안에만 저장합니다. 인터넷은 새 버전 확인에만 쓰고 학습기록이나 이름을 보내지 않습니다.
- 말하기 평가는 기기의 음성 인식을 씁니다. 기기 안에서 처리할 수 없으면 목소리가 Google 또는 Microsoft 서버로 갈 수 있어, 어른이 동의한 때만 켜집니다.

## 음성

앱의 목소리는 사람이 녹음한 것이 아니라 AI로 만든 음성입니다. 문장은 Qwen3-TTS(Alibaba Qwen, Apache-2.0)로, 짧은 낱말과 영어는 Supertonic 3(Supertone Inc., 모델 OpenRAIL-M, 예제 코드 MIT)로 읽힌 뒤 Chatterbox(Resemble AI, MIT)로 한 목소리로 맞췄습니다. 음성을 만드는 모델은 앱에 들어 있지 않습니다. 자세한 내용은 `VOICE_LICENSE.txt`에 있습니다.

## 그림

움직이는 그림은 Google의 [Noto Emoji](https://github.com/googlefonts/noto-emoji)를 앱에 맞게 줄이고 움직임을 더한 것입니다. 움직이는 그림은 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), 멈춘 그림은 Apache-2.0 조건입니다. 그림을 움직이는 도구는 lottie-web(MIT)입니다. 자세한 내용은 `ART_LICENSE.txt`에 있습니다.
