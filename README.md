# 이치수 (Chisu Lee)

**AI·컴퓨터 비전 엔지니어**를 준비하는 한국교통대학교 소프트웨어학과 학부생입니다.

검출 모델 하나를 쓸 수 있게 만드는 전 과정을 직접 거쳐 봤습니다. 데이터를 모아 라벨링하고, 학습시켜 평가하고, 실제 PC에서 실시간으로 돌아가는 앱에 넣고, 팀 서비스의 추론 서버로 연결하는 일입니다.

## 데이터에서 배포까지

```
 데이터 수집·라벨링 ──▶ 학습·평가 ──▶ 추론 최적화·배포 ──▶ 서비스 연동
 └── Local-Auto-Image-Labeling ──┘      DetectView           Face Pass AI 서버
        (10클래스 검출 모델)          (실시간 검출 앱)        (캡스톤, 얼굴 인식)
```

Local-Auto-Image-Labeling에서 만든 검출 모델이 DetectView에 들어갑니다. 캡스톤에서는 같은 방식의 평가를 얼굴 위조 판별 모델에 적용했습니다.

## 프로젝트

| 프로젝트 | 구분 | 내용 | 내 역할 |
| --- | --- | --- | --- |
| [DetectView](https://github.com/Ch2Su/DetectView) | 개인 (학교 과제에서 출발) | 동영상·웹캠·화면에서 실시간으로 객체를 검출하고 CCTV의 정지 차량을 찾는 Windows 앱. C#, ONNX Runtime, TensorRT | 기획, 모델 학습, 설계 결정, 측정·검증 |
| [Local-Auto-Image-Labeling](https://github.com/Ch2Su/Local-Auto-Image-Labeling) | 개인 | 자동 라벨 → 웹 검수 → 재학습을 반복하는 로컬 라벨링 파이프라인. Python, YOLO26, SAM 2.1, FastAPI | 기획, 데이터 수집·검수, 라벨 기준, 실험 판단 |
| [charchat-lab](https://github.com/Ch2Su/charchat-lab) | 개인 | LLM 채팅 서비스의 프롬프트 조립·기억·캐시·검수를 구현하고 계측하는 실험실. Python, FastAPI | 기획, 실험 설계 |
| [EFTJourney](https://github.com/Ch2Su/EFTJourney) | 개인 (연구 중) | 게임 로그와 녹화 영상에서 이동 경로를 복원. 장소 인식 모델 ONNX 추론 | 기획, 조사, 평가 |
| Face Pass AI 서버 (팀 저장소, 비공개) | 캡스톤디자인 (팀 4명) | 얼굴 검출 → 품질 → 위조 판별 → 임베딩 추론 서버. FastAPI, ONNX Runtime | **팀장, AI 서버 전체** |
| 스마트모바일 교통·학식 (팀 저장소, 비공개) | 팀 프로젝트 (모바일프로그래밍, 4명) | 학교 앱을 Flutter로 개선. 교통·학식 탭과 팀 통합 | 원본 분석, 교통·학식 탭, 4명 파트 통합 |

캡스톤디자인과 팀 프로젝트는 팀원의 코드가 함께 있는 팀 저장소라 공개하지 않고, 제 역할과 결과만 적었습니다.

## 직무 역량과 근거

**데이터를 만들고, 점수를 믿을 수 있게 만든다**
- 차량·사람 10클래스 데이터 523장을 직접 모으고 전수 검수했습니다 (직접 수집 316장, AI Hub 207장).
- 검증 점수가 부풀려진 것을 찾아냈습니다. 검증 이미지의 62%가 학습 이미지와 같은 장면이었고, 그 부분의 점수(mAP50-95 0.7545)가 나머지(0.7083)보다 높았습니다. 장면 단위로 다시 나누고 시험 세트를 따로 떼었습니다. → [Local-Auto-Image-Labeling](https://github.com/Ch2Su/Local-Auto-Image-Labeling)

**좋아 보이는 결과를 한 번 더 의심한다**
- 얼굴 위조 판별 모델을 미세조정해 시험 데이터에서 위조 통과 0%를 얻었지만, 학습에 쓰지 않은 데이터로 확인하니 원본(AUC 0.956)보다 나빴습니다(0.900). 모델이 얼굴이 아니라 촬영 환경을 배운 것이 원인이었고, 미세조정 모델을 쓰지 않기로 했습니다. → Face Pass AI 서버 (캡스톤디자인, 팀 저장소 비공개)

**모델을 실제 기기에서 빠르게 돌린다**
- 같은 모델의 추론 시간을 20.5ms(DirectML)에서 6.1ms(TensorRT FP16)로 줄여 영상 처리를 초당 33~38장에서 약 82장으로 올렸습니다. NPU용 양자화 모델도 만들어 비교했습니다.
- 입력 축소 방식과 박스 좌표 보정을 고쳐 정확도(AP)를 0.6555에서 0.6658로 올렸습니다. → [DetectView](https://github.com/Ch2Su/DetectView)

**측정하고 기록한다**
- 프로젝트마다 자동 테스트가 있습니다 (라벨링 2,112개, DetectView UI 438항목, 캡스톤 AI 서버 261개).
- 잘 안 된 실험과 한계도 README와 문서에 남깁니다.

## 기술

| 분야 | 사용한 것 |
| --- | --- |
| 모델·학습 | PyTorch, Ultralytics YOLO26, SAM 2.1, ArcFace, SCRFD, MiniFASNet |
| 추론·배포 | ONNX Runtime, TensorRT, DirectML, NPU 양자화 |
| 영상 처리 | OpenCV (특징점 매칭, 호모그래피), 객체 추적, 타일 추론 |
| 언어 | Python, C#, Dart |
| 서버·도구 | FastAPI, SQLite, pytest, GitHub Actions |

## 일하는 방식

프로젝트의 코드는 대부분 AI 코딩 에이전트(Claude Code)와 함께 작성했고, 커밋 기록에 그대로 남아 있습니다. 제가 맡은 것은 무엇을 만들지 정하는 일, 데이터를 모으고 검수하는 일, 실험을 설계하고 결과를 읽어 다음 방향을 정하는 일, 실제 기기에서 확인하는 일입니다. 공개한 저장소마다 README의 "내 역할" 절에 나눠 적었습니다.

## 연락

- LinkedIn: [chisu-lee](https://www.linkedin.com/in/chisu-lee-8b3918213)
