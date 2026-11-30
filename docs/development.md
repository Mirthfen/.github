# Godot 개발 지침

## 프로젝트별 결정 기록

Godot을 채택한 프로젝트는 루트 AGENTS.md 또는 기술 결정 문서에 아래 항목을 기록한다. 미정은 미정으로 두고 검증 이슈와 연결한다.

| 항목 | 기록 |
| --- | --- |
| 엔진 | 정확한 버전 및 에디터 배포 종류, 확인된 실행 파일 |
| 렌더러 | 검증된 설정과 플랫폼 제약 |
| 타깃 | 검증 대상과 공식 지원 대상 구분 |
| 의존성 | 플러그인 버전, 출처, 승인 및 재현 절차 |
| 테스트 | 실행 명령, 러너, 샘플 데이터 및 통과 기준 |
| 배포 | 승인 대상, 내보내기 프리셋, 서명/공유/출시 승인 |

## 권장 배치

새 Godot 프로젝트의 예시이며 기존 구조를 일괄 변경하지 않는다.

```text
project.godot
game/
  features/
    example/
      example.tscn
      example.gd
      example_settings.tres
  domain/
  ui/
  services/
assets/
  audio/
  fonts/
  models/
  textures/
addons/
data/
localization/
tests/
docs/
```

- 기능 소유 씬, 스크립트와 리소스는 가까이 둔다. 공유 에셋과 공통 로직은 실제 재사용이 생길 때 분리한다.
- res:// 참조, 리소스 UID 및 경로의 대소문자를 일관되게 유지한다. 에디터 이동 기능을 우선하고 참조를 함께 검증한다.
- 화면 및 노드는 도메인 명령을 호출하고 결과를 표시한다. 계산 규칙은 가능한 한 SceneTree 없이 테스트한다. Autoload는 명확한 수명과 책임이 필요한 경우에만 도입한다.
- 물리 업데이트는 _physics_process, 프레임 표현은 _process, 입력은 InputMap을 통한 액션을 우선한다. 일시정지, 씬 전환, 입력 포커스 및 정리 시 상태 누수를 검증한다.
- 저장 데이터에는 스키마 버전을 부여한다. 원본 보존, 마이그레이션, 손상 복구 및 재실행 시 중복 처리 방지를 검증한다. 돈처럼 정확성이 중요한 값은 정수 단위와 명시적 반올림을 사용한다.
- 데이터 식별자와 현지화 표시 문구는 분리한다. 번역 키, 자리표시자, fallback, 글꼴과 UI 잘림을 확인한다.

## GDScript

| 대상 | 예시 |
| --- | --- |
| 파일/폴더 | player_controller.gd, main_menu.tscn |
| 클래스/노드 | PlayerController, MainMenu |
| 함수/변수 | load_level(), move_speed |
| 시그널 | level_loaded, score_changed |
| 상수/열거값 | MAX_SPEED, READY |
| enum 이름 | GameState |
| 내부 멤버 | _current_state |

- 탭 들여쓰기, 일관된 엔진 스타일을 유지한다. 함수 매개변수/반환 타입과 공개 상태에 타입을 명시하고, 명확한 타입 추론은 허용한다.
- 시그널은 발생한 사건을 표현하고 연결/해제 수명을 확인한다. 의존성을 숨기는 전역 접근과 순환 참조를 피한다.
- 주석은 이유, 불변식 및 경계 조건을 설명한다. 데이터 기반 설정을 우선하되 근거 없는 추상화는 추가하지 않는다.

## 버전 관리 및 애셋 충돌

- project.godot, 승인된 씬/리소스, 필요한 임포트 설정, 채택 엔진에서 생성하는 추적 대상 UID 사이드카는 함께 커밋한다. 캐시(.godot/), 임시 빌드, 로컬 사용자 데이터, 인증/서명 설정은 제외한다. export_presets.cfg는 비밀이 없고 재현에 필요한 설정만 추적한다.
- 씬과 리소스는 가능한 경우 텍스트 형식으로 관리한다. 동일 씬/바이너리 에셋 동시 편집을 피하고 작업 클레임에 경로를 기록한다.
- 대용량 원본과 바이너리는 규모, 호스팅 제한 및 권리를 확인하여 Git LFS 등 사용 여부를 제품별로 결정한다. 적용 시 .gitattributes, 저장량 및 CI 다운로드를 함께 검증한다.
- 기존 프로젝트 구조나 엔진 버전 변경은 별도 PR로 진행하고 클린 체크아웃에서 임포트, 실행, 관련 저장 호환성을 확인한다.

참고: [Godot 프로젝트 구성](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html), [GDScript 스타일](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html). 실제 적용 시 선택 엔진 버전의 문서를 확인한다.
