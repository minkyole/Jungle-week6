<div align="center">

# 🏗️ Week 06 · World/Level 구조 · PIE · 컴포넌트

**언리얼 구조를 따라 엔진 뼈대 다시 세우기**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 6주차 · 팀 프로젝트*

</div>

---

## 📖 소개

에디터와 런타임을 나누고 World/Level/Actor/Component 구조를 세웠습니다. 저는 **엔진 · 월드 구조, PIE 월드 복제, 컴포넌트 계층과 직렬화**를 맡았습니다.

## 🙋 내가 맡은 부분

| | 기능 | 내용 |
|:---:|---|---|
| 🏛️ | **엔진 구조** | `FEditorEngine` → `UEngine` / `UEditorEngine` 분리, `UWorld` / `ULevel` |
| ▶️ | **PIE** | 에디터 월드를 복제(Duplicate)해 PIE 월드 생성 |
| 🧩 | **컴포넌트** | ActorComponent 분리, 계층 구조 직렬화 · 역직렬화, 아웃라이너(Actor) · 디테일(Component) |

> 📂 **주요 파일:** `AActor.*`, `USceneComponent.*`, `UWorld.cpp`, `ULevel.cpp`, `UEditorEngine.*`

## 🔁 동작 흐름

```mermaid
flowchart TD
    E[UEngine] --> EE[UEditorEngine]
    EE --> W1[Editor World]
    W1 --> L1[ULevel] --> A1[AActor] --> C1[Component 계층]
    EE -- Play --> DUP[월드 Duplicate]
    DUP --> W2[PIE World]
    W2 -- Stop --> X[PIE 월드 삭제]
```

## 🚀 빌드 및 실행

`GenerateProjects.bat`으로 솔루션을 생성한 뒤 Visual Studio 2022로 빌드합니다. (Windows · x64)

## 👥 팀

| 팀원 | 내 커밋 |
|---|:---:|
| grukall, HYOJEONG0213, OOKSUNG, minkyole | 20개 (merge 제외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week6/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
