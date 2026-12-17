## 프로젝트

- **[DetectView](https://github.com/Ch2Su/DetectView)** · 개인
  - 동영상·웹캠·화면에서 실시간으로 객체를 검출하고 CCTV의 정지 차량을 찾는 Windows 앱. C#, ONNX Runtime, TensorRT
  - 내 역할: 기획, 모델 학습, 설계 결정, 측정·검증
- **[Local-Auto-Image-Labeling](https://github.com/Ch2Su/Local-Auto-Image-Labeling)** · 개인
  - 자동 라벨 → 웹 검수 → 재학습을 반복하는 로컬 라벨링 파이프라인. Python, YOLO26, SAM 2.1, FastAPI
  - 내 역할: 기획, 데이터 수집·검수, 라벨 기준, 실험 판단
- **[charchat-lab](https://github.com/Ch2Su/charchat-lab)** · 개인
  - LLM 채팅 서비스의 프롬프트 조립·기억·캐시·검수를 구현하고 계측하는 실험실. Python, FastAPI
  - 내 역할: 기획, 실험 설계
- **[EFTJourney](https://github.com/Ch2Su/EFTJourney)** · 개인
  - 게임 로그와 녹화 영상에서 이동 경로를 복원. 장소 인식 모델 ONNX 추론
  - 내 역할: 기획, 조사, 평가
- **Face Pass AI 서버 (팀 저장소, 비공개)** · 캡스톤디자인 (팀 4명)
  - 얼굴 검출 → 품질 → 위조 판별 → 임베딩 추론 서버. FastAPI, ONNX Runtime
  - 내 역할: 팀장, AI 서버 전체
- **스마트모바일 교통·학식 (팀 저장소, 비공개)** · 팀 프로젝트 (모바일프로그래밍, 4명)
  - 학교 앱을 Flutter로 개선. 교통·학식 탭과 팀 통합
  - 내 역할: 원본 분석, 교통·학식 탭, 4명 파트 통합
  - 
## 기술

- **모델·학습**: PyTorch, Ultralytics YOLO26, SAM 2.1, ArcFace, SCRFD, MiniFASNet
- **추론·배포**: ONNX Runtime, TensorRT, DirectML, NPU 양자화
- **영상 처리**: OpenCV (특징점 매칭, 호모그래피), 객체 추적, 타일 추론
- **언어**: Python, C#, Dart
- **서버·도구**: FastAPI, SQLite, pytest, GitHub Actions
