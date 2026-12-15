## 프로젝트

- **[DetectView](https://github.com/Ch2Su/DetectView)**: 동영상·웹캠·화면에서 실시간으로 객체를 검출하고 CCTV의 정지 차량을 찾는 Windows 앱. C#, ONNX Runtime, TensorRT
- **[Local-Auto-Image-Labeling](https://github.com/Ch2Su/Local-Auto-Image-Labeling)**: 자동 라벨 → 웹 검수 → 재학습을 반복하는 로컬 라벨링 파이프라인. DetectView에 들어가는 검출 모델을 여기서 만듭니다. Python, YOLO26, SAM 2.1
- **[charchat-lab](https://github.com/Ch2Su/charchat-lab)**: LLM 채팅 서비스의 프롬프트 조립·기억·캐시를 구현하고 계측하는 실험실. Python, FastAPI
- **[EFTJourney](https://github.com/Ch2Su/EFTJourney)**: 게임 로그와 녹화 영상에서 이동 경로를 복원하는 도구. 장소 인식 모델, ONNX Runtime

팀 프로젝트 (팀 저장소라 비공개)

- **Face Pass** (캡스톤디자인): 얼굴 인식 입장 시스템에서 AI 추론 서버를 맡았습니다. FastAPI, ONNX Runtime
- **스마트모바일 개선** (모바일프로그래밍): 학교 앱을 Flutter로 다시 만든 팀 프로젝트에서 교통·학식 탭과 통합을 맡았습니다

## 기술

- 모델·학습: PyTorch, Ultralytics YOLO, SAM 2.1
- 추론·배포: ONNX Runtime, TensorRT, DirectML
- 언어: Python, C#, Dart
- 서버·도구: FastAPI, SQLite, pytest, GitHub Actions
