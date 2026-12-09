# 기간별 주문내역서 템플릿 (Order History by Period Template)

**ActiveReportsJS Designer**로 제작된 기간별 주문내역서(Order History by Period) 샘플 보고서 템플릿입니다.
`.rdlx-json` 형식으로 제공되며, 주문(마스터)과 주문 품목(디테일)으로 구성된 **마스터-디테일(Master-Detail) 보고서** 구조로 설계되었습니다.

> 마스터-디테일 보고서는 주문번호·고객사·주문일 같은 하나의 상위 데이터(마스터)에 여러 개의 하위 데이터(디테일)가 연결된 구조를 표현하는 보고서로, 주문마다 품목 수가 달라도 양식은 그대로 유지되고 데이터에 따라 품목 행이 늘어나거나 줄어듭니다.

---

## 📌 주요 특징

- **중첩 데이터 집합(Nested Data Set)** 을 활용해 JSON 안의 품목 배열을 별도 가공 없이 주문별 상세 테이블로 표시
  - `Orders` 데이터 집합에 연결한 목록(List) 안에 `details` 중첩 데이터 집합에 연결한 테이블(Table)을 배치하여, 별도의 필터 설정 없이 각 주문에 해당하는 품목만 자동 표시
- **식(Expression)을 활용한 조건부 서식** 적용
  - 주문 상태(주문접수/결제대기/배송중/배송완료/취소)에 따라 상태 배지의 배경색 자동 변경
  - 취소된 주문은 합계 금액에 취소선을 표시하고, 합계 집계에서 제외된다는 안내 문구 함께 표시
  - `RowNumber()` 함수로 품목 테이블에 줄무늬 행 적용 (주문마다 1부터 다시 계산)
- **집계 함수**로 주문별 품목 소계와 취소 주문을 제외한 기간 합계를 자동 계산
- 2026년 6월~8월 3개월간의 **샘플 주문 120건(품목 418행)** 이 포함되어 있어, 별도의 데이터 연결 없이 바로 미리보기 가능

---

## 🗂️ 포함된 주문내역서 항목

| 구분 | 항목 |
|---|---|
| 보고서 기본 정보 | 보고서 제목, 조회 기간, 회사 정보 |
| 요약 지표 | 주문 건수, 총 판매 수량, 공급가액, 합계 |
| 주문별 상세 내역 | 주문·고객 정보, 주문 품목 테이블, 주문별 합계 |
| 기간 합계 | 취소 주문을 제외한 기간 전체 합계 |

### 샘플 데이터 구조

```
{
  report    : 리포트 정보 (객체)
  summary   : 리포트 전체 집계 (객체)
  orders[]  : 주문 목록 = 마스터 (배열, 120건)
    └ customer  : 고객 정보 (객체)
    └ details[] : 주문 품목 = 디테일 (배열, 주문당 1~8건, 총 418건)
}
```

---

## 📄 보고서 구조 특징

| 구성 요소 | 설명 |
|---|---|
| 마스터-디테일 구성 | JSON 경로 `$.orders[*]`로 만든 `Orders` 데이터 집합과 자동 생성된 `details` 중첩 데이터 집합을 목록(List)·테이블(Table)에 연결 |
| 주문 상태 배지 | `Switch` 식으로 주문 상태별 배경색 지정 |
| 취소 주문 표시 | 글자 장식(TextDecoration) 속성에 `IIF` 식을 입력해 취소선 표시 |
| 품목 테이블 | No 열은 데이터의 품목 행 번호(`lineNo`)를 표시하고, 줄무늬는 표시 순서 기준 `RowNumber()`로 적용 |
| 주문별 소계 | 테이블 바닥글에 `Sum(quantity)`, `Sum(amount)`, `CountRows()`로 수량·금액 소계와 품목 수 표시 |
| 요약 지표·기간 합계 | 집계 범위를 `Orders` 데이터 집합으로 지정하고 `IIF`로 취소 주문 제외 |

### 적용된 주요 식(Expression)

```
// 주문 상태별 배지 배경색
{
  Switch(
    status = "주문접수", "#6A1B9A",
    status = "결제대기", "#E65100",
    status = "배송중", "#1565C0",
    status = "배송완료", "#2E7D32",
    status = "취소", "#C62828",
    true, "#546E7A"
  )
}

// 취소 주문 취소선
{IIF(status = "취소", "LineThrough", "None")}

// 품목 테이블 줄무늬 행
{IIF(RowNumber() Mod 2 = 0, "#F8FAFC", "Transparent")}

// 취소 주문을 제외한 기간 합계
{Sum(IIF(status <> "취소", totalAmount, 0), "Orders")}
```

---

## 🚀 사용 방법

ActiveReportsJS Viewer를 이용하여 아래와 같이 보고서를 불러올 수 있습니다.

```javascript
viewer.open("기간별주문내역서.rdlx-json");
```

Viewer 상단의 페이지 이동 화살표 버튼을 클릭하면 페이지를 이동하며 주문별 세부 내역을 확인할 수 있습니다.

본 샘플은 데이터가 보고서 파일 안에 포함된 형태입니다. 실제 서비스 데이터로 바꾸려면 같은 구조의 JSON 데이터를 불러와 데이터 원본의 연결 문자열에 전달한 뒤 보고서를 열면 됩니다.

```javascript
const report = await (await fetch("기간별주문내역서.rdlx-json")).json();
const data = await (await fetch("주문데이터.json")).json();
report.DataSources[0].ConnectionProperties.ConnectString = "jsondata=" + JSON.stringify(data);
viewer.open(report);
```

템플릿은 **ActiveReportsJS Designer**에서 열어 자유롭게 커스터마이징(항목 추가/수정, 레이아웃 변경, 데이터 소스 연결 등)하실 수 있습니다.

📖 자세한 설명은 [ActiveReportsJS 템플릿 공유 게시글](https://dev.mescius.co.kr/bbs/board.php?bo_table=arjs_template&wr_id=26)을 참고하세요.

---

## 🛠️ 사용 기술

- [ActiveReportsJS](https://www.mescius.co.kr/activereportsjs) Designer
- `.rdlx-json` 리포트 포맷
- 마스터-디테일(Master-Detail) 보고서
- 중첩 데이터 집합(Nested Data Set)
- 식(Expression) 기반 조건부 서식
- 집계 함수(`Sum`, `CountRows`, `RowNumber`)

---

## 📝 라이선스

본 템플릿은 학습 및 참고 목적의 샘플로 자유롭게 사용 및 커스터마이징이 가능합니다.

---

## 🔖 Keywords / Tags

`ActiveReportsJS` `RDL` `rdlx-json` `Report Designer` `Reporting Tool` `보고서 템플릿` `주문내역서` `기간별 주문내역서` `Order History` `Master-Detail Report` `마스터-디테일 보고서` `Nested Data Set` `중첩 데이터 집합` `조건부 서식` `JavaScript Reporting` `Web Reporting`
# 기간별 주문내역서 템플릿 (Order History by Period Template)

**ActiveReportsJS Designer**로 제작된 기간별 주문내역서(Order History by Period) 샘플 보고서 템플릿입니다.
`.rdlx-json` 형식으로 제공되며, 주문(마스터)과 주문 품목(디테일)으로 구성된 **마스터-디테일(Master-Detail) 보고서** 구조로 설계되었습니다.

> 마스터-디테일 보고서는 주문번호·고객사·주문일 같은 하나의 상위 데이터(마스터)에 여러 개의 하위 데이터(디테일)가 연결된 구조를 표현하는 보고서로, 주문마다 품목 수가 달라도 양식은 그대로 유지되고 데이터에 따라 품목 행이 늘어나거나 줄어듭니다.

---

## 📌 주요 특징

- **중첩 데이터 집합(Nested Data Set)** 을 활용해 JSON 안의 품목 배열을 별도 가공 없이 주문별 상세 테이블로 표시
  - `Orders` 데이터 집합에 연결한 목록(List) 안에 `details` 중첩 데이터 집합에 연결한 테이블(Table)을 배치하여, 별도의 필터 설정 없이 각 주문에 해당하는 품목만 자동 표시
- **식(Expression)을 활용한 조건부 서식** 적용
  - 주문 상태(주문접수/결제대기/배송중/배송완료/취소)에 따라 상태 배지의 배경색 자동 변경
  - 취소된 주문은 합계 금액에 취소선을 표시하고, 합계 집계에서 제외된다는 안내 문구 함께 표시
  - `RowNumber()` 함수로 품목 테이블에 줄무늬 행 적용 (주문마다 1부터 다시 계산)
- **집계 함수**로 주문별 품목 소계와 취소 주문을 제외한 기간 합계를 자동 계산
- 2026년 6월~8월 3개월간의 **샘플 주문 120건(품목 418행)** 이 포함되어 있어, 별도의 데이터 연결 없이 바로 미리보기 가능

---

## 🗂️ 포함된 주문내역서 항목

| 구분 | 항목 |
|---|---|
| 보고서 기본 정보 | 보고서 제목, 조회 기간, 회사 정보 |
| 요약 지표 | 주문 건수, 총 판매 수량, 공급가액, 합계 |
| 주문별 상세 내역 | 주문·고객 정보, 주문 품목 테이블, 주문별 합계 |
| 기간 합계 | 취소 주문을 제외한 기간 전체 합계 |

### 샘플 데이터 구조

```
{
  report    : 리포트 정보 (객체)
  summary   : 리포트 전체 집계 (객체)
  orders[]  : 주문 목록 = 마스터 (배열, 120건)
    └ customer  : 고객 정보 (객체)
    └ details[] : 주문 품목 = 디테일 (배열, 주문당 1~8건, 총 418건)
}
```

---

## 📄 보고서 구조 특징

| 구성 요소 | 설명 |
|---|---|
| 마스터-디테일 구성 | JSON 경로 `$.orders[*]`로 만든 `Orders` 데이터 집합과 자동 생성된 `details` 중첩 데이터 집합을 목록(List)·테이블(Table)에 연결 |
| 주문 상태 배지 | `Switch` 식으로 주문 상태별 배경색 지정 |
| 취소 주문 표시 | 글자 장식(TextDecoration) 속성에 `IIF` 식을 입력해 취소선 표시 |
| 품목 테이블 | No 열은 데이터의 품목 행 번호(`lineNo`)를 표시하고, 줄무늬는 표시 순서 기준 `RowNumber()`로 적용 |
| 주문별 소계 | 테이블 바닥글에 `Sum(quantity)`, `Sum(amount)`, `CountRows()`로 수량·금액 소계와 품목 수 표시 |
| 요약 지표·기간 합계 | 집계 범위를 `Orders` 데이터 집합으로 지정하고 `IIF`로 취소 주문 제외 |

### 적용된 주요 식(Expression)

```
// 주문 상태별 배지 배경색
{
  Switch(
    status = "주문접수", "#6A1B9A",
    status = "결제대기", "#E65100",
    status = "배송중", "#1565C0",
    status = "배송완료", "#2E7D32",
    status = "취소", "#C62828",
    true, "#546E7A"
  )
}

// 취소 주문 취소선
{IIF(status = "취소", "LineThrough", "None")}

// 품목 테이블 줄무늬 행
{IIF(RowNumber() Mod 2 = 0, "#F8FAFC", "Transparent")}

// 취소 주문을 제외한 기간 합계
{Sum(IIF(status <> "취소", totalAmount, 0), "Orders")}
```

---

## 🚀 사용 방법

ActiveReportsJS Viewer를 이용하여 아래와 같이 보고서를 불러올 수 있습니다.

```javascript
viewer.open("기간별주문내역서.rdlx-json");
```

Viewer 상단의 페이지 이동 화살표 버튼을 클릭하면 페이지를 이동하며 주문별 세부 내역을 확인할 수 있습니다.

본 샘플은 데이터가 보고서 파일 안에 포함된 형태입니다. 실제 서비스 데이터로 바꾸려면 같은 구조의 JSON 데이터를 불러와 데이터 원본의 연결 문자열에 전달한 뒤 보고서를 열면 됩니다.

```javascript
const report = await (await fetch("기간별주문내역서.rdlx-json")).json();
const data = await (await fetch("주문데이터.json")).json();
report.DataSources[0].ConnectionProperties.ConnectString = "jsondata=" + JSON.stringify(data);
viewer.open(report);
```

템플릿은 **ActiveReportsJS Designer**에서 열어 자유롭게 커스터마이징(항목 추가/수정, 레이아웃 변경, 데이터 소스 연결 등)하실 수 있습니다.

📖 자세한 설명은 [ActiveReportsJS 템플릿 공유 게시글](https://dev.mescius.co.kr/bbs/board.php?bo_table=arjs_template&wr_id=26)을 참고하세요.

---

## 🛠️ 사용 기술

- [ActiveReportsJS](https://www.mescius.co.kr/activereportsjs) Designer
- `.rdlx-json` 리포트 포맷
- 마스터-디테일(Master-Detail) 보고서
- 중첩 데이터 집합(Nested Data Set)
- 식(Expression) 기반 조건부 서식
- 집계 함수(`Sum`, `CountRows`, `RowNumber`)

---

## 📝 라이선스

본 템플릿은 학습 및 참고 목적의 샘플로 자유롭게 사용 및 커스터마이징이 가능합니다.

---

## 🔖 Keywords / Tags

`ActiveReportsJS` `RDL` `rdlx-json` `Report Designer` `Reporting Tool` `보고서 템플릿` `주문내역서` `기간별 주문내역서` `Order History` `Master-Detail Report` `마스터-디테일 보고서` `Nested Data Set` `중첩 데이터 집합` `조건부 서식` `JavaScript Reporting` `Web Reporting`
