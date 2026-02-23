Grip Button으로 Workspace의 이동 및 회전, 확대 & 축소가 가능합니다. (Overay Story 사양)


# Wireframe

[https://www.figma.com/design/3lCmy7Ow46QIEHp5vK08SA/Wireframe----System---Navigation?node-id=0-1&t=nwe0RePP8kr8Gsl4-1](https://www.figma.com/design/3lCmy7Ow46QIEHp5vK08SA/Wireframe----System---Navigation?node-id=0-1&t=nwe0RePP8kr8Gsl4-1)


# Included Actions

- Move Around / Rotate View:
    - 아무 Grip Button을 눌러 Workspace의 이동 및 회전이 가능하다.
    - 컨트롤러의 Transform을 따라, Workspace의 Transform이 변화한다.
- Zoom In & Out:
    - 모든 Grip Button을 눌러 Workspace의 확대 및 축소가 가능하다.
    - 컨트롤러 간 거리 변화량에 비례하여, Workspace의 Scale이 변화한다.
    - 변경될 배율이 특정 배율값과 기준값 미만의 차이를 가질 경우, 특정 배율값에 Snap 된다.

  

# User Scenario

- 사용자가 하나 이상의 Grip Button을 누르면 Active 상태가 된다.
- Active 상태에서, 하나의 Grip Button을 누르면, 컨트롤러의 움직임에 따라 Workspace를 이동(Move Around) 및 회전(Rotate View)한다.
- Active 상태에서, 모든 Grip Button을 누르면, 컨트롤러의 움직임에 따라 Workspace를 확대 & 축소(Zoom In & Out)가 가능하다.

  

# States & Conditions

### Idle ↔ Mapped

Left Grip Button: 해당 버튼에 항상 Mapped

Right Grip Button: Grip Interactor와 충돌한 객체가 없을 경우, 해당 버튼에 Mapped

### Mapped ↔ Active

아무 Grip Button이 Pressed일 때, Active

  

# Interaction

| 입력                         | 동작                        |
| -------------------------- | ------------------------- |
| (Any) Grip Button Pressed  | Move Around & Rotate View |
| (Both) Grip Button Pressed | Zoom In & Out             |

  

# Visual & Feedback

- Visual:
    - Active 상태에서, Interactor는 비활성화
    - Zoom In & Out에서, 두 컨트롤러 사이를 잇는 흰색 직선을 표시
        - 단, 두 컨트롤러 간 거리가 가까울 때, 직선은 표시되지 않음
    - Zoom In & Out에서, 직선 중앙에 검은색 외곽선을 가진 흰색 글씨로 현재 배율을 정수 단위로 표시
        - 단, 배율이 한 자릿수일 경우, 소숫점 첫째자리까지 표시
- Feedback:
    - Zoom In & Out에서, 특정 배율값에 Snap 될 떄 햅틱 발생

  

# Properties

- 배율 범위:
    - 0.1~9999%
- 특정 배율 값:
    - 50%, 100%, 150%, 200%, 300%
- 기준값:
    - 7.5%p

  

# Constraints / Exceptions

- 해당 기능이 Active 상태일 때, 다른 모든 기능은 Idle
    - [State Rules & Constraints](https://overay.sharepoint.com/:fl:/g/contentstorage/CSP_aa9b0a9b-d982-4ffe-bdc3-786de454f47a/IQDT2zGhi93-RbzibrEcC0HBAcIx7sK85hUOeRYAHzNEN4M?e=QkiF0g&nav=cz0lMkZjb250ZW50c3RvcmFnZSUyRkNTUF9hYTliMGE5Yi1kOTgyLTRmZmUtYmRjMy03ODZkZTQ1NGY0N2EmZD1iJTIxbXdxYnFvTFpfay05dzNodDVGVDBlb1pvaGhfalByNUxxZHRTUWkweFh0cFBickNXY1VhT1NwS1BkejNyS1NXbCZmPTAxRzVNTTZFR1QzTVkyREM2NTdaQzNaWVRPV0VPQVdRT0ImYz0lMkYmYT1Mb29wQXBwJnA9JTQwZmx1aWR4JTJGbG9vcC1wYWdlLWNvbnRhaW5lciZ4PSU3QiUyMnclMjIlM0ElMjJUMFJUVUh4dmRtVnlZWGt1YzJoaGNtVndiMmx1ZEM1amIyMThZaUZ0ZDNGaWNXOU1XbDlyTFRsM00yaDBOVVpVTUdWdldtOW9hRjlxVUhJMVRIRmtkRk5SYVRCNFdIUndVR0p5UTFkalZXRlBVM0JMVUdSNk0zSkxVMWRzZkRBeFJ6Vk5UVFpGUVVsS1VrMHpVbFl6TjB4U1IweExVVlpCUlVSQ1RWRklUMHclM0QlMjIlMkMlMjJpJTIyJTNBJTIyOTQ0OTRlMDktNDg3NS00M2ZlLThmOWQtODUxNmNjZmJkZGE4JTIyJTdE) 참고
- 배율 범위 밖으로 확대 또는 축소 제한(최대/최소값 유지)

  

# Error Handling / Edge Cases

- 컨트롤러 추적이 일시적으로 끊긴 경우, 입력을 무시한다.
- 입력 조건이 불명확한 경우, Workspace Transform은 유지된다.

  

# Known Issues / To-be-improved

- Overay Story 사양과 다르게, 회전의 Z축 제약을 두지 않음 -> 추후 옵션화로 멀미 개선