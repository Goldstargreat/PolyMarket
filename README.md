# 🛍️ Polymarket — Android 쇼핑 앱

> 실용적인 쇼핑 경험을 제공하는 Android 네이티브 앱(2026-1 기말 과제)

---

| 학번 | 이름 |
|------|------|
| 2501110205 | 박경구 |

---

## 📌 주제

카테고리 탐색, 상품 검색, 장바구니, 주문 완료까지 이어지는 **풀 쇼핑 플로우**를 구현한 Android 쇼핑 앱

---

## 💡 주제 선택 배경

이커머스는 실생활과 가장 밀접한 모바일 서비스 중 하나입니다. 로그인 → 상품 탐색 → 구매 → 마이페이지로 이어지는 전형적인 사용자 여정을 Android Activity 구조로 직접 설계하며, Activity 간 데이터 전송(Intent)과 UI 구성 능력을 종합적으로 학습하고자 이 주제를 선택했습니다.

---

## 🛠️ 사용된 주요 기술

| 기술 | 설명 |
|------|------|
| **Android Activity** | 화면 단위 구성, 9개 화면 (Activity 3개 이상) |
| **Intent / Bundle** | Activity 간 상품 데이터, 주문 정보 전달 |
| **RecyclerView** | 상품 목록, 찜목록, 장바구니 리스트 렌더링 |
| **SharedPreferences** | 로그인 상태 유지, 찜 목록 로컬 저장 |
| **CardView** | 상품 카드 UI 구성 |
| **BottomNavigationView** | 홈 / 검색 / 장바구니 / 찜 / MY 탭 이동 |
| **Kakao / Naver 소셜 로그인** | OAuth 기반 소셜 인증 |
| **Figma** | UI/UX 프로토타입 설계 |

---

## 📱 화면 구성 (Activity 목록)

### FLOW 01 — 탐색

| # | 화면 | Activity 이름 | 주요 기능 |
|---|------|--------------|-----------|
| 1 | 로그인 | `LoginActivity` | 이메일/PW 로그인, 카카오·네이버 소셜 로그인 |
| 2 | 홈 | `MainActivity` | 배너, 카테고리, 추천 상품 그리드 |
| 3 | 검색 | `SearchActivity` | 키워드 검색, 최근 검색어, 추천 태그 |
| 4 | 상품 목록 | `ProductListActivity` | 카테고리별 리스트, 정렬 필터 |
| 5 | 상품 상세 | `ProductDetailActivity` | 상세 이미지, 가격, 찜·장바구니·바로구매 |

### FLOW 02 — 구매 & MY

| # | 화면 | Activity 이름 | 주요 기능 |
|---|------|--------------|-----------|
| 6 | 장바구니 | `CartActivity` | 상품 수량 조절, 총 결제금액, 주문하기 |
| 7 | 주문 완료 | `OrderCompleteActivity` | 주문번호, 결제 요약, 배송 조회 |
| 8 | 찜목록 | `WishlistActivity` | 찜한 상품 그리드, 바로구매 |
| 9 | 마이페이지 | `MyPageActivity` | 등급/포인트, 주문 현황, 계정 설정 |

---

## 🔗 Activity 간 데이터 전송 흐름

```
MainActivity
  └─→ ProductListActivity    (Intent: category_id, category_name)
        └─→ ProductDetailActivity  (Intent: product_id, product_name, price, image_url)
              └─→ CartActivity     (Bundle: List<CartItem>)
                    └─→ OrderCompleteActivity  (Bundle: order_id, total_price, payment_method)

SearchActivity
  └─→ ProductDetailActivity  (Intent: product_id ...)
```

---

## 🎨 디자인 시스템

- **Primary Color**: `#FF5000` (폴리마켓 오렌지)
- **Font**: Noto Sans KR
- **기준 해상도**: 375 × 812 (iPhone 14 기준 → Android dp 환산 적용)
- **총 화면 수**: 9 Screens / 2 User Flows

---

## 🖼️ 피그마 디자인

> **Figma 주소**: [추가 예정 — public 링크로 설정 후 기재]

---

## 💻 GitHub 저장소

> **GitHub 주소**: [추가 예정 — public repository로 설정 후 기재]

---

## 📋 실행 방법

```bash
# 1. 저장소 클론
git clone https://github.com/[your-username]/polymarket.git

# 2. Android Studio에서 프로젝트 열기
File > Open > polymarket/

# 3. 에뮬레이터 또는 실기기에서 실행
Run > Run 'app'
```

### 요구 사항
- Android Studio Hedgehog 이상
- minSdk: 26 (Android 8.0)
- targetSdk: 34 (Android 14)
- Kotlin 1.9 이상

---

## 📂 프로젝트 구조

```
app/
├── src/main/
│   ├── java/com/polymarket/
│   │   ├── LoginActivity.kt
│   │   ├── MainActivity.kt
│   │   ├── SearchActivity.kt
│   │   ├── ProductListActivity.kt
│   │   ├── ProductDetailActivity.kt
│   │   ├── CartActivity.kt
│   │   ├── OrderCompleteActivity.kt
│   │   ├── WishlistActivity.kt
│   │   ├── MyPageActivity.kt
│   │   ├── adapter/
│   │   │   ├── ProductAdapter.kt
│   │   │   ├── CartAdapter.kt
│   │   │   └── WishlistAdapter.kt
│   │   └── model/
│   │       ├── Product.kt
│   │       ├── CartItem.kt
│   │       └── Order.kt
│   └── res/
│       ├── layout/
│       ├── drawable/
│       └── values/
└── build.gradle
```

---

*Polymarket Shopping App · Android Programming Final Project · v1.0*
