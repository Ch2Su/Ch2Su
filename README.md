## 프로젝트

- **[DetectView](https://github.com/Ch2Su/DetectView)** · 개인
  - 동영상·웹캠·화면에서 실시간으로 객체를 검출하고 CCTV의 정지 차량을 찾는 Windows 앱. C#, ONNX Runtime, TensorRT
  - 내 역할: 기획, 모델 학습, 설계 결정, 측정·검증
- **[Local-Auto-Image-Labeling](https://github.com/Ch2Su/Local-Auto-Image-Labeling)** · 개인
  - 자동 라벨 → 웹 검수 → 재학습을 반복하는 로컬 라벨링 파이프라인. Python, YOLO26, SAM 2.1, FastAPI
  - 내 역할: 기획, 데이터 수집·검수, 라벨 기준, 실험 판단
- **[EFTJourney](https://github.com/Ch2Su/EFTJourney)** · 개인
  - 게임 로그와 녹화 영상에서 이동 경로를 복원. 장소 인식 모델 ONNX 추론
  - 내 역할: 기획, 조사, 평가

## 기술

- **모델·학습**: PyTorch, Ultralytics YOLO26, SAM 2.1, ArcFace, SCRFD, MiniFASNet
- **추론·배포**: ONNX Runtime, TensorRT, DirectML, NPU 양자화
- **영상 처리**: OpenCV (특징점 매칭, 호모그래피), 객체 추적, 타일 추론
- **언어**: Python, C#, Dart
- **서버·도구**: FastAPI, SQLite, pytest, GitHub Actions
