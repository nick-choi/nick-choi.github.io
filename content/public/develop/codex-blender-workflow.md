# Micro-Tycoon — Codex + Blender Low Poly Asset Workflow

tags: #micro-tycoon #codex #blender #unity #low-poly #feasibility-probe

- 작성일: 2026-12-07
- 검증 기간: 2026-12-06 – 2026-12-07 (KST)
- 대상 프로젝트: Micro-Tycoon / `micro-tycoon-asset`
- 상태: Prototype용 에셋 제작 기술 검증 완료 / Production 품질 검증 보류

## 1. 목적

Codex를 이용해 Micro-Tycoon에 필요한 Low Poly 가구 및 건물의 기본 3D 모델을 생성하고, Blender에서 필요한 부분을 직접 수정한 뒤 Unity용 FBX로 내보내는 제작 방식을 검증한다.

이번 검증은 HD-2D 프로젝트와 별개이며, 복잡한 모델링이나 고품질 텍스처 제작이 목적이 아니다. Prototype의 분위기와 에셋 스타일을 확보하고, 실제 게임플레이를 검증하는 데 필요한 수준의 에셋을 빠르게 제작하는 것이 목적이다.

- ChatGPT Plus에 포함된 Codex 사용량 활용
- Blender Python API(`bpy`)를 이용한 기본 Mesh 생성
- Solid Material Color, Flat Shading 중심의 Low Poly 스타일
- AI에 모든 모델링 및 수정 작업을 위임하지 않음
- 별도의 MCP, 외부 API, Production Framework는 도입하지 않음

## 2. 채택한 제작 Workflow

```text
Reference Image / Asset Specification
                ↓
Codex CLI — Base Modeling
                ↓
Blender Python Script (.py)
                ↓
Blender Background Mode → .blend / .fbx
                ↓
Blender — Manual Refinement (필요한 경우)
                ↓
Save .blend
                ↓
export_unity_fbx.py (CLI)
                ↓
Unity Import → Prototype Gameplay Validation
```

Codex는 기본 형태, 비율, Mesh 구성, Material 설정을 담당한다. 세부 Geometry 오류나 디자인 조정은 필요한 경우 Blender에서 직접 처리한다. 처음부터 완성품을 AI로 만드는 것보다 기본 모델을 빠르게 확보하고 개발자가 후속 작업을 통제하는 방식이 적합하다.

**Source of Truth:** 최초 생성 단계에서는 Python 스크립트로 재현할 수 있다. Blender에서 직접 수정하기 시작한 이후에는 최종 `.blend` 파일을 원본으로 관리한다. 이후 FBX는 Export 전용 CLI로 생성한다. 최초 생성 스크립트를 다시 실행하면 수작업 수정 내용이 덮어써질 수 있다.

## 3. 환경 구성

### 3.1. Codex CLI 설치 및 로그인

macOS + Homebrew 기준:

```bash
brew install --cask codex
codex --version
codex login
codex login status
```

npm을 사용하는 경우 Homebrew 설치 대신 다음 명령을 사용할 수 있다.

```bash
npm install -g @openai/codex@latest
```

ChatGPT Plus 계정으로 로그인한다. 이번 검증에서는 별도 API Key나 API 결제를 사용하지 않았다.

### 3.2. Blender 설치 및 CLI 확인

이미 Blender가 설치되어 있다면 설치는 생략한다.

```bash
brew install --cask blender
```

```bash
/Applications/Blender.app/Contents/MacOS/Blender --version
```

```bash
/Applications/Blender.app/Contents/MacOS/Blender \
    --background \
    --python-expr 'import bpy; print(bpy.app.version_string)'
```

`bpy`는 Blender에 포함되어 있으므로 시스템 Python에 별도로 설치하지 않는다. 실제 테스트에 사용한 Blender의 세부 버전은 기록되지 않았다.

### 3.3. 독립 에셋 프로젝트 구성

Unity 게임 프로젝트와 분리된 디렉터리에서 Codex를 실행한다. 게임 코드베이스를 불필요하게 탐색하지 않도록 작업 범위를 제한한다.

```bash
mkdir -p micro-tycoon-asset/{references,scripts,output}
cd micro-tycoon-asset
git init
```

현재까지의 구성 및 Export 도구 배치 권장 위치:

```text
micro-tycoon-asset/
├── AGENTS.md
├── references/
│   └── house_reference.png
├── scripts/
│   ├── generate_office_desk.py
│   ├── generate_small_house.py
│   └── export_unity_fbx.py
└── output/
    ├── OfficeDesk_01.blend
    ├── OfficeDesk_01.fbx
    ├── SmallHouse_01.blend
    └── SmallHouse_01.fbx
```

Blender의 `.blend1` 파일은 이전 저장본에 대한 자동 백업이다. Git에서 제외하려면 다음과 같이 설정한다.

```bash
echo '*.blend1' >> .gitignore
```

## 4. Codex 작업 설정

프로젝트 루트에서 실행한다.

```bash
codex
```

이번 검증에서 실제 확인한 Codex CLI 설정:

| 항목 | 설정 |
|---|---|
| Codex CLI Version | v0.174.0 |
| Model | GPT-6-Luna |
| Reasoning Level | Low |
| Permissions | Ask for approval |
| Usage Limit | Monthly |
| 최초 잔여량 | 100% |
| 마지막 확인 Reset | 2027-01-05 23:28 KST |

Codex 내부 명령:

| 명령 | 용도 |
|---|---|
| `/permissions` | 작업 권한 선택 |
| `/model` | 모델 및 Reasoning Level 선택 |
| `/status` | 현재 설정 및 사용량 확인 |
| `/exit` | 세션 종료 |

`Ask for approval`을 사용한다. Full Access를 부여할 필요는 없다. Blender 실행이 추가 권한을 요구하는 경우 명령과 경로를 확인한 후 승인한다.

현재 모델에서 확인된 Reasoning Level은 Low, Medium, High, Extra high 및 추가 추론 옵션이다. 이번 작업은 단순 기하학적 Mesh 생성이므로 Low부터 사용한다.

> 버전별 메뉴 명칭과 사용량 제한은 변경될 수 있다. 위 설정은 이번 실제 화면에서 확인된 값이며, 향후에는 설치된 CLI의 메뉴를 기준으로 판단한다.

## 5. AGENTS.md — 제작 지침

아래는 최초 지침에 이번 검증에서 발견한 Material 및 Mesh 문제를 반영한 **개정 권장안**이다. 실제 프로젝트의 `AGENTS.md`에 반영 여부는 별도로 확인한다.

```markdown
# Micro-Tycoon Asset Probe

## Purpose
- Create simple low-poly 3D prototype assets for Unity.
- Generate editable base models, not a production framework.

## Environment
- macOS
- Blender Python API (bpy)
- Blender executable:
  /Applications/Blender.app/Contents/MacOS/Blender

## Modeling Rules
- Prefer simple geometry, readable silhouettes and flat shading.
- Use solid material colors without external textures.
- Avoid unnecessary subdivisions, bevels and modifiers.
- Keep meaningful parts as separately editable objects when useful.
- Do not add details unless explicitly requested.

## Asset Constraints
- Furniture: maximum 300 triangles by default.
- Small buildings: maximum 500 triangles by default.
- Follow asset-specific limits when provided.
- Scale: 1 unit = 1 meter.
- Asset root pivot: bottom center.
- Apply appropriate rotation and scale transforms.
- Use descriptive object and material names.

## Material Rules
- Set material.diffuse_color for viewport display.
- Set Principled BSDF Base Color to the same RGBA value.
- Default matte materials: Metallic 0.0, Roughness 1.0.
- Do not rely solely on viewport colors for FBX export.

## Mesh Integrity
- Ensure outward-facing normals on solid objects.
- Use closed meshes for solid structural components.
- Avoid unintended zero-thickness ramps, roofs and walls.
- Prevent Z-fighting and unintended gaps.
- Derive connected geometry from shared dimensions.
- Account for thickness when calculating joints.
- Ensure visible surfaces render with backface culling.

## Output
- Python scripts: scripts/
- Blender files and FBX files: output/
- Preserve useful object hierarchy and editable parts.

## Workflow
- Generate only the requested asset.
- Keep scripts simple and readable.
- Run Blender in background mode.
- Export mesh objects and required hierarchy only.
- Report actual triangle count, dimensions, material count and paths.
- Preserve unaffected geometry during localized fixes.
- Do not overwrite manually edited .blend files without permission.

## Restrictions
- Do not modify files outside this project.
- Do not install additional packages or use external APIs.
- Do not create unnecessary abstractions or a generation framework.
```

Triangle Budget은 이번 스타일을 기준으로 설정한 임시 상한이다. Production의 성능 및 품질 요구사항으로 확정한 수치는 아니다. Asset root의 Pivot은 전체 에셋 기준이며, 개별 Mesh Origin과 구분해서 Unity에서 검증해야 한다.

## 6. 기본 모델 생성

### 6.1. Text 기반 모델링 — OfficeDesk_01

Codex에 다음 Prompt를 입력한다.

```text
AGENTS.md의 규칙을 준수해.

Micro-Tycoon에서 사용할 Low Poly 사무용 책상을 제작해.

Model Name: OfficeDesk_01
Width: 1.4m
Depth: 0.7m
Height: 0.75m
Tabletop Thickness: 0.05m
Leg Thickness: 0.06m

- 직사각형 상판과 사각형 다리 4개
- 상판은 밝은 나무색, 다리는 짙은 회색
- Flat Shading
- Bevel, Texture, Subdivision 사용 금지
- 최대 100 Triangles
- Pivot은 Bottom Center

scripts/generate_office_desk.py를 작성하고
Blender Background Mode에서 실행해.

output/OfficeDesk_01.blend와
output/OfficeDesk_01.fbx를 생성해.

실제 Triangle Count, Dimensions, Material Count를 보고해.
별도의 Utility나 Framework는 구현하지 마.
```

결과: 40초, 60 Triangles, Material 2개, 요청 1회. Blender에서 기본 형태와 색상을 확인했다.

### 6.2. Reference Image 기반 모델링 — SmallHouse_01

참고 이미지를 프로젝트에 저장한다.

```text
references/house_reference.png
```

새로운 에셋은 필요에 따라 독립 세션에서 시작하여 이전 작업의 불필요한 컨텍스트를 줄인다. 기존 세션을 종료한 후 프로젝트 루트에서 다음 명령을 실행한다.

```bash
codex --image references/house_reference.png
```

```text
AGENTS.md의 규칙을 준수해.

첨부한 이미지를 참고하여 Micro-Tycoon에서 사용할
Low Poly 건물을 제작해.

Model Name: SmallHouse_01

- 참고 이미지의 형태, 비율, 색상, Polygon 밀도를 유지
- 건물 본체 폭과 깊이는 각각 3m
- 나머지 치수는 참고 이미지의 비율로 결정
- 최대 500 Triangles
- Flat Shading, Solid Material Color
- Texture 사용 금지
- Pivot은 Bottom Center
- 불필요한 디테일 추가 금지

scripts/generate_small_house.py를 작성하고
Blender Background Mode에서 실행해.

output/SmallHouse_01.blend와
output/SmallHouse_01.fbx를 생성해.

실제 Triangle Count, Dimensions, Material Count를 보고해.
기존 책상 모델이나 스크립트를 수정하지 마.
별도의 Utility나 Framework를 구현하지 마.
```

최초 결과: 36초, 142 Triangles, Material 5개, 전체 치수 4.14 × 4.86 × 6.15m(처마와 경사로 포함). 건물 본체는 3 × 3m로 보고되었다.

참고 이미지 한 장으로 보이지 않는 면과 실제 치수는 확정할 수 없다. Codex가 이를 추정하기 때문에 원본과 동일한 모델이 아닌 기본 모델로 취급한다.

### 6.3. 결과 확인 및 직접 재생성

```bash
open -a Blender output/SmallHouse_01.blend
```

Blender에서 `Z` → `Material Preview`로 색상을 확인할 수 있다. Polygon Count는 `Viewport Overlays` → `Statistics`에서 확인한다.

Python 스크립트 자체를 수정한 경우 AI를 다시 호출하지 않고 생성할 수 있다.

```bash
/Applications/Blender.app/Contents/MacOS/Blender \
    --background \
    --python-exit-code 1 \
    --python scripts/generate_small_house.py
```

이 명령은 기존 `.blend`, `.fbx`를 다시 생성한다. 수동 편집한 `.blend`를 보존해야 한다면 실행하지 말고 9장의 Export 전용 스크립트를 사용한다.

## 7. 실제 발견한 문제 및 대응

### 7.1. 지붕 구조 및 디자인 차이

최초 건물은 파란 삼각기둥 형태의 지붕으로 생성되어 회색 박공벽과 얇은 지붕판이 구분되지 않았다. Codex에 지붕판 분리, 박공벽, 모서리 Frame, 경사로 연결 등을 수정하도록 지시했다.

- 수정 시간: 72초
- Triangles: 142 → 256
- 문제: 수정 후 Frame과 본체에 Z-Fighting 발생

### 7.2. Z-Fighting — 동일 평면 중복

건물 본체와 Frame의 외부면이 동일한 X/Y 좌표(±1.500m)에 위치하여 표면 렌더링 노이즈가 발생했다.

| 항목 | 수정 전 | 수정 후 |
|---|---:|---:|
| 본체 외부면 | ±1.500m | ±1.500m |
| Frame 외부면 | ±1.500m | ±1.525m |
| Frame 돌출 | 0mm | 25mm |
| Frame 두께 | 120mm | 120mm |
| Triangles | 256 | 256 |

수정 시간은 26초였다. Frame 외부면을 벽면보다 25mm 돌출시키고 내부는 벽면과 겹치도록 처리했다. 내부 교차 자체보다 외부에 노출된 동일 평면이 문제였다.

### 7.3. 지붕과 박공벽 접합부의 틈

얇은 지붕판과 박공벽 사이에 틈이 관찰되었다. 연결된 Mesh의 경사면 좌표를 공통 치수로 계산해야 하지만, 이번 Prototype에서는 추가 AI 수정 없이 넘어가기로 했다.

해당 문제가 Production 품질에서 해결되었다고 판단하지 않는다.

### 7.4. Unity에서 Material이 회색으로 표시되는 문제

원본 `generate_small_house.py`의 Material 생성 함수는 다음과 같았다.

```python
def make_material(name, color):
    material = bpy.data.materials.new(name=name)
    material.diffuse_color = (*color, 1.0)
    return material
```

Blender Viewport의 색상만 설정되어 있어 Unity Import 시 기대한 Material 색상이 표시되지 않았다. 다음과 같이 Shader의 Base Color도 함께 설정한다.

```python
def make_material(name, color):
    material = bpy.data.materials.new(name=name)
    rgba = (*color, 1.0)
    material.diffuse_color = rgba

    if bpy.app.version < (5, 0, 0):
        material.use_nodes = True

    bsdf = material.node_tree.nodes.get("Principled BSDF")
    bsdf.inputs["Base Color"].default_value = rgba
    bsdf.inputs["Metallic"].default_value = 0.0
    bsdf.inputs["Roughness"].default_value = 1.0
    return material
```

이는 이번에 제안하고 적용 결과의 색상을 Unity에서 확인한 수정 방식이다. 모든 Blender/Unity 버전 조합에 대한 호환성 검증은 아니다.

### 7.5. Unity에서 경사로가 사라지는 문제 — Backface Culling

원본 경사로는 Vertex 4개, Quad Face 1개로 이루어진 두께 0의 Mesh였다. Vertex 순서에 따른 Normal이 아래를 향하고 있어서 Unity에서 위쪽 면이 보이지 않고 발판만 공중에 뜬 것처럼 표시되었다.

해결 방법은 기존 경사로의 상단 위치를 유지하면서 두께를 추가하고, 외부를 향하는 Face 순서로 닫힌 Mesh를 생성하는 것이다.

```python
ramp_thickness = 0.045
ramp_vertices = [
    (-0.57, -1.64, 1.365),
    (0.57, -1.64, 1.365),
    (0.57, -3.12, 0.045),
    (-0.57, -3.12, 0.045),
    (-0.57, -1.64, 1.365 - ramp_thickness),
    (0.57, -1.64, 1.365 - ramp_thickness),
    (0.57, -3.12, 0.045 - ramp_thickness),
    (-0.57, -3.12, 0.045 - ramp_thickness),
]
ramp_faces = [
    (0, 3, 2, 1),
    (4, 5, 6, 7),
    (0, 1, 5, 4),
    (1, 2, 6, 5),
    (2, 3, 7, 6),
    (3, 0, 4, 7),
]
ramp = make_mesh(
    "SmallHouse_01_EntryRamp",
    ramp_vertices, ramp_faces, [door_mat]
)
```

| 항목 | 기존 | 수정 후 (계산값) |
|---|---:|---:|
| Ramp Vertices | 4 | 8 |
| Ramp Faces | 1 | 6 |
| Ramp Triangles | 2 | 12 |
| 수직 방향 두께 | 0mm | 45mm |
| 건물 전체 Triangles | 256 | 266 예상 |

재생성한 FBX에서 경사로가 정상적으로 보이는 것을 Unity 스크린샷으로 확인했다. 최종 전체 Triangle Count 266은 계산값이며 재측정 결과는 아니다.

## 8. Blender Manual Refinement

Codex의 최초 모델 생성은 빠르지만, 재작업을 반복하면 Prompt 작성, 오류 분석, 모델 검수 비용이 추가된다. 이번 검증에서는 AI로 모든 문제를 수정하기보다 기본 모델 확보 후 Blender에서 필요한 부분을 직접 다듬는 방향을 채택했다.

Prototype에서는 게임 내 카메라에서 분위기와 실루엣이 충분히 전달된다면 세부 모델링 오류에 과도한 시간을 투자하지 않는다.

우선 학습할 Blender 기능:

| 기능 | 기본 단축키 / 위치 |
|---|---|
| Move / Rotate / Scale | `G` / `R` / `S` |
| Object / Edit Mode | `Tab` |
| Vertex / Edge / Face Select (Edit Mode) | `1` / `2` / `3` |
| Extrude / Inset Faces | `E` / `I` |
| Bevel Edges / Merge | `Ctrl+B` / `M` |
| Snapping Toggle | `Shift+Tab` |
| Apply Transform | `Ctrl+A` (Object Mode) |
| Recalculate Outside | `Shift+N` (Edit Mode) |
| Face Orientation | Viewport Overlays → Face Orientation |
| Material | Material Properties |
| Origin | Object → Set Origin |

Sculpting, Rigging, 고급 UV Mapping, Geometry Nodes 등은 현재 가구 및 건물 Prototype 제작의 필수 학습 범위에서 제외한다.

## 9. Unity FBX Export CLI

매번 Blender의 FBX Export 옵션을 수동 설정하지 않도록 `scripts/export_unity_fbx.py`를 별도로 사용한다. 일반 Python에서 실행하면 Blender Background Mode를 호출하여 저장된 `.blend` 파일을 읽고 FBX를 생성하는 방식이다.

### 9.1. 기본 사용법

```bash
python3 scripts/export_unity_fbx.py "/full/path/SmallHouse_01.blend"
```

상대 경로도 가능하다.

```bash
python3 scripts/export_unity_fbx.py output/SmallHouse_01.blend
```

입력 파일과 동일한 디렉터리에 `SmallHouse_01.fbx`가 생성된다. 기존 FBX는 덮어쓰고 원본 `.blend`는 수정하지 않는다.

### 9.2. Unity 프로젝트로 직접 Export

```bash
python3 scripts/export_unity_fbx.py \
    output/SmallHouse_01.blend \
    -o "/path/to/Unity/Assets/Art/Models/SmallHouse_01.fbx"
```

Blender 설치 경로가 기본값과 다르면 환경 변수 `BLENDER_BIN`으로 지정할 수 있다.

```bash
BLENDER_BIN="/path/to/Blender" \
    python3 scripts/export_unity_fbx.py output/SmallHouse_01.blend
```

### 9.3. Export 설정

실제 `export_unity_fbx.py`에 정의된 주요 옵션:

| Python API 옵션 | 값 |
|---|---|
| `use_selection` | False |
| `use_visible` | True |
| `object_types` | MESH, EMPTY |
| `global_scale` | 1.0 |
| `apply_unit_scale` | True |
| `apply_scale_options` | FBX_SCALE_ALL |
| `axis_forward` | -Z |
| `axis_up` | Y |
| `use_space_transform` | True |
| `bake_space_transform` | False |
| `use_mesh_modifiers` | True |
| `mesh_smooth_type` | OFF (Normals Only) |
| `use_triangles` | False |
| `add_leaf_bones` | False |
| `bake_anim` | False |
| `path_mode` | AUTO |
| `embed_textures` | False |

Camera, Light 및 Animation은 현재 Static Mesh 제작 목적에 맞춰 제외한다. Empty는 계층 구조 및 Pivot 관리용으로 포함한다. CLI는 활성 View Layer에 보이는 Mesh가 있는지 확인한다.

이 도구는 별도의 로컬 FBX Export CLI로 제공되었다. Python 명령행 검증과 모의 실행은 수행되었으나, 이 도구 자체를 사용한 실제 Blender 실행 결과는 대화에서 별도로 확인되지 않았다. 수정된 FBX의 Unity Import 성공과 독립 Export CLI의 검증 완료는 구분한다.

### 9.4. 전역 명령으로 등록 (선택)

```bash
mkdir -p ~/bin
cp scripts/export_unity_fbx.py ~/bin/blend2fbx
chmod +x ~/bin/blend2fbx
```

`~/.zshrc`에 PATH가 없다면 추가한다.

```bash
export PATH="$HOME/bin:$PATH"
```

```bash
source ~/.zshrc
blend2fbx "/full/path/SmallHouse_01.blend"
```

이후 직접 수정한 `.blend`를 저장하고 CLI를 실행하면 된다. 이 과정에 Codex 호출이나 추가 AI 토큰은 필요하지 않다.

## 10. Unity Import 및 검증

### 10.1. FBX Import

FBX 파일을 Unity Project 창 또는 `Assets/Art/Models/` 디렉터리에 복사한다. `.py`, `.blend`, `.blend1`은 Unity에 복사할 필요가 없다.

Static Mesh 기준 권장 확인 항목:

| Inspector 탭 | 설정 / 검증 항목 |
|---|---|
| Model | Scale Factor 1, Convert Units 활성화 여부 및 실제 치수 확인 |
| Model | Normals = Import, Flat Shading 유지 |
| Model | Generate Colliders는 필요에 따라 설정 |
| Rig | Animation Type = None |
| Animation | Import Animation 비활성화 |
| Materials | 색상 및 Shader 정상 표시 확인 |

좌표계 변환은 기존 FBX 설정과 실제 Unity 방향을 비교한 후 필요한 경우에만 조정한다. 처음부터 모든 Import 옵션을 변경할 필요는 없다.

### 10.2. Material 재임포트 주의사항

Unity에서 `Materials` → `Extract Materials...`를 사용하면 외부 `.mat` 파일이 생성되고 Remapped Materials에 연결될 수 있다.

기존 Material이 회색 상태로 추출되어 있다면 수정된 FBX를 덮어써도 이전 외부 Material이 계속 사용될 수 있다.

1. 수정된 FBX로 기존 FBX를 덮어쓴다.
2. Project 창에서 FBX를 선택하고 `Materials` 탭을 연다.
3. `Remapped Materials`에 연결된 기존 Material 참조를 `None`으로 해제한다.
4. `Apply` 후 색상을 확인한다.

Prototype에서 정상적으로 Import되는 Embedded Material은 반드시 추출할 필요가 없다. URP에서 외부 Material을 직접 수정해야 한다면 Shader와 `Surface Inputs` → `Base Map`의 색상을 확인한다.

### 10.3. 실제 Scene에서 확인

FBX를 Scene 또는 Hierarchy로 Drag & Drop 한다. Transform 초기값은 Position/Rotation `(0, 0, 0)`, Scale `(1, 1, 1)`을 기준으로 확인한다.

최종적으로 실제 게임 카메라에서 크기, 방향, Pivot, Material, Backface Culling, 기존 에셋과의 조화를 검증한다.

게임 로직과 Collider를 추가할 경우 FBX와 별도의 Prefab으로 관리하는 것을 권장한다. 모델 개선 시 게임 로직을 다시 작성할 필요가 없도록 분리한다.

## 11. Feasibility Probe 실측 결과

### 11.1. AI 작업 시간과 사용량

| 작업 | AI 실행 시간 | Triangles | Monthly Limit 잔여 |
|---|---:|---:|---:|
| 최초 상태 | — | — | 100% |
| OfficeDesk 최초 생성 | 40초 | 60 | 100% |
| SmallHouse 최초 생성 | 36초 | 142 | 99% |
| SmallHouse 디자인 수정 | 72초 | 256 | 99% |
| SmallHouse Z-Fighting 수정 | 26초 | 256 | 99% |
| **누적** | **174초 (2분 54초)** | — | **99%** |

- 신규 모델: 2개
- Codex 요청: 4회
- SmallHouse AI 작업 합계: 134초
- SmallHouse 재작업: 98초 (AI 실행 시간의 73.1%)
- 최종 확인 Context Window: 92% left (32.7K used / 258K 표시)
- 별도 API 결제 없음

시간은 Codex 화면의 `Worked for` 기준이며, 프롬프트 작성, Blender 검수, Unity Import 및 수동 스크립트 수정 시간을 포함하지 않는다.

`Context Window`의 사용량은 현재 세션의 컨텍스트이며 월간 결제/사용량과 동일한 지표가 아니다. Monthly Limit은 정수 퍼센트로 표시되므로 100% → 99% 변화만으로 정확한 토큰 소모량이나 월간 제작 가능 수량을 확정할 수 없다.

현재 데이터는 2개 모델에 불과하므로 Production Budget은 추가 에셋의 실제 제작 및 재작업 비용을 측정한 후 산정한다. 현재로서는 Plus 유지 및 Low Reasoning으로 시작하는 것이 합리적이다.

### 11.2. 검증 체크리스트

- [x] Codex CLI 설치 및 ChatGPT Plus 로그인
- [x] Blender Background Mode 및 Python API 기반 모델 생성
- [x] Text 기반 책상 모델 생성
- [x] Reference Image 기반 건물 모델 생성
- [x] Triangle Budget 준수 (Codex 보고 기준)
- [x] 부분 수정 및 FBX 재생성
- [x] Frame Z-Fighting 수정 후 시각적 개선 확인
- [x] Unity Import 및 건물 Material 색상 확인
- [x] Unity에서 경사로 렌더링 문제 해결 확인
- [ ] 독립 `export_unity_fbx.py`의 실제 로컬 실행 결과 확인
- [ ] Unity에서 Root Pivot, Scale 및 실제 게임 카메라 검증
- [ ] 최종 건물 Triangle Count 재측정
- [ ] 여러 에셋의 디자인 일관성 및 반복 생산 비용 측정
- [ ] Production 품질 검증 (지붕 접합부 등)

## 12. 결론 및 향후 운영 원칙

**Micro-Tycoon Prototype용 Low Poly 에셋의 기본 생성 및 Unity 적용 가능성은 확인되었다.** 다만 완성품 자동 생성이나 Production 수준의 품질까지 검증한 것은 아니다.

SmallHouse는 최초 생성보다 수정에 더 많은 AI 실행 시간이 들었다. 이는 AI 생성 속도만으로 전체 제작 비용을 평가해서는 안 된다는 사례다. 정확한 시각적 요구사항, 개발자의 Blender 숙련도, 재작업 범위가 실제 비용에 영향을 준다.

향후 제작 시 다음 원칙을 적용한다.

- Codex는 기본 모델 생성과 반복 작업 자동화에 활용한다.
- 세부 Mesh 수정은 직접 처리하는 편이 빠르면 Blender에서 수정한다.
- Prototype은 분위기, 실루엣, 게임플레이 검증에 충분한 수준을 목표로 한다.
- 수작업 이후에는 `.blend`를 원본으로 관리한다.
- FBX Export는 AI 없이 CLI로 수행한다.
- 별도의 대규모 제작 프레임워크는 실제 반복 작업에서 필요성이 확인되기 전까지 구축하지 않는다.

## 13. 참고 링크

- [Codex CLI GitHub](https://github.com/openai/codex)
- [Codex 개발자 문서](https://developers.openai.com/codex/)
- [Blender 다운로드](https://www.blender.org/download/)
- [Blender Python API](https://docs.blender.org/api/current/)
- [Unity Manual](https://docs.unity3d.com/Manual/)

이 문서는 이번 대화에서 실제 확인한 Codex 화면, Blender/Unity 결과와 제공된 생성·Export 스크립트를 기반으로 정리했다. 권장 지침과 아직 확인되지 않은 항목은 실측 결과와 구분했다.
