### 🧩 Setting typography and variants
디자인 시스템 내 텍스트 스타일(typography)을 공통적으로 관리하고, 다양한 상태(예: 기본, 강조, 설명 등)에 따라 컴포넌트의 variant를 설정할 수 있도록 설계했습니다. Headless 방식으로 구현하여 스타일을 컴포넌트 외부에서 커스터마이징할 수 있게 하여, 유연한 테마 변경과 재사용이 가능한 UI 시스템을 구축했습니다.

### 🧱 유연한 컴포넌트 구성 방식
`Compound Component` 패턴을 통해 하나의 컴포넌트 그룹 안에서 역할을 분리하고, 개별 서브 컴포넌트를 조합하여 사용할 수 있는 형태로 구현했습니다.
```
<Field>
    <Field.Label>Username</Field.Label>
    <Field.Input />
    <Field.ErrorMessege />
```