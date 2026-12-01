# TNT – AI 기반 영상 썸네일·제목 추천 서비스

> 세명대학교 스마트IT학부 캡스톤디자인
> **기간** 2025.09 ~ 2026.06 · **인원** 4명 · **역할** 팀장 (기획·설계·일정 관리, 전 영역 개발 참여)
> **팀 저장소** [boostcode001/TnT](https://github.com/boostcode001/TnT)

## 프로젝트 소개

영상 크리에이터는 썸네일과 제목을 고르는 데 많은 시간을 쓰고, 어떤 장면이 좋은지 감에 의존하는 경우가 많습니다.
TNT는 영상을 올리면 장면 분할, 음성 인식, 화면 속 글자 인식을 거쳐 썸네일 후보와 제목을 추천합니다.

## 시스템 구조

```
[React] ──▶ [Nginx] ──▶ [FastAPI] ──▶ [Redis 작업 큐] ──▶ [Celery Worker: AI 분석 엔진]
                            │                                      │
                            └──────────── [MongoDB] ◀──────────────┘
```

- 분석에 시간이 오래 걸리는 영상 작업은 Celery 작업 큐로 분리해, 사용자는 업로드 후 기다리지 않고 진행 상태를 확인할 수 있습니다.
- 모든 서비스는 Docker Compose로 한 번에 실행합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Python, FastAPI, Celery |
| AI | PyTorch, Whisper(음성 인식), CLIP, VideoMAE(시각적 중요도), EasyOCR(글자 인식), PySceneDetect(장면 분할), GPT-4o-mini Vision(제목 생성) |
| Frontend | React, Zustand, Tailwind CSS, Vite |
| Database | MongoDB, Redis |
| Infra | Docker Compose, Nginx |

## 담당 역할 (팀장)

- 주제 기획, 요구사항 정의, 일정 관리, 회의 진행과 문서화
- 전체 구조 설계: FastAPI 서버, Celery·Redis 비동기 작업 처리, MongoDB 저장, Nginx와 Docker Compose 기반 실행 환경
- 백엔드·AI 엔진·프론트엔드 전 영역 개발 참여, 막힌 팀원의 작업 지원

## 회고

회의에서 목표를 정하고 할 일을 나눴는데, 다음 회의에서 결과물을 보면 각자 생각한 모습이 달라 다시 맞추는 일이 반복됐습니다.
말로 정한 목표는 사람마다 다르게 이해된다는 것을 배웠고, 이후 프로젝트에서는 작업을 나누기 전에 완성된 모습을 화면이나 예시로 먼저 맞추고 있습니다.

## 코드

전체 코드는 팀 저장소 [boostcode001/TnT](https://github.com/boostcode001/TnT)에서 확인할 수 있습니다.
