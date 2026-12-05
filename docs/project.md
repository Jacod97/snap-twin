# Snap2Twin

> 휴대폰으로 공간을 찍으면, 그 공간을 둘러보고 만질 수 있는 디지털 트윈으로 바꿔주는 프로젝트

## Introduction

공간을 촬영하면 앱에서 둘러볼 수 있는 3D 공간으로 만들어 준다.
공간 안의 물체들은 객체 단위로 분리되어 이름과 치수를 확인할 수 있고, 옮기거나 지울 수도 있다.

## Pipeline

1. **촬영:** AR Foundation 촬영 앱으로 프레임과 카메라 포즈(ARKit) 기록. LiDAR 기기는 depth도 함께 기록 → 모델 서버로 업로드
2. **구조 복원:** ARKit 포즈(미터 단위)를 그대로 사용. depth는 LiDAR 값 또는 모델 추정(VGGT 등)으로 확보해 3D 포인트 생성
3. **장면 생성:** Gaussian Splatting(보기용) + mesh(기하용)
4. **객체 분리:** open-vocabulary 검출 + SAM 2 마스크 → 3D로 올림 → 여러 프레임의 같은 객체 병합
5. **앱 뷰어:** 장면 탐색, 객체 클릭 시 이름과 치수 표시. Mac은 Gaussian Splat, iPad는 mesh로 표시
6. **객체 편집 (확장):** 객체 이동·삭제·교체 (SAM 3D로 객체 mesh 생성)

## Environment

- **Engine**: Unity 6 (URP), AR Foundation, UnityGaussianSplatting
- **Language**: C# (앱), Python + PyTorch (모델 서버)
- **Platform**: macOS에서 개발 → iOS / iPadOS, macOS 타깃

## Resource

- **촬영 기기**: ARKit 지원 기기 (A9 이상), LiDAR 탑재 모델 권장
- **개발 Mac**: Apple Silicon, RAM 8GB 이상
- **모델 서버**: NVIDIA GPU VRAM 12GB 이상 (24GB 권장) 또는 Apple Silicon