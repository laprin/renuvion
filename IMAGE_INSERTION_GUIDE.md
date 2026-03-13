# 블로그 이미지 삽입 작업 가이드

> LaPrin Renuvion 마이크로사이트 — 블로그 페이지별 이미지 삽입 위치 및 사양

---

## 공통 사항

### 현재 상태
- 모든 블로그 페이지에 **본문 콘텐츠 이미지가 0개** (로고와 OG 메타 이미지만 존재)
- 기존 이미지 디렉토리: `/renuvion/img/`

### 이미지 파일 규격
| 항목 | 권장 사양 |
|------|-----------|
| 포맷 | WebP (우선), JPG (호환용) |
| 본문 이미지 너비 | 800–1200px |
| 히어로/배너 너비 | 1600–2400px |
| 파일 크기 | 200KB 이하 (WebP), 400KB 이하 (JPG) |
| 비율 | 16:9 (배너/히어로), 4:3 또는 3:2 (본문 삽화) |
| alt 텍스트 | 반드시 작성 — 언어별로 번역 |

### 이미지 저장 경로
```
/renuvion/img/blog/
  ├── glp1/          ← GLP-1 블로그용
  ├── jawline/       ← 턱선 블로그용
  └── renuvion-guide/ ← 리뉴비온 가이드용
```

### 삽입 HTML 템플릿 (Tailwind 페이지용)
```html
<figure class="my-8 md:my-12">
  <img src="img/blog/[폴더]/[파일명].webp"
       alt="[설명 텍스트]"
       class="w-full rounded-2xl shadow-lg"
       loading="lazy"
       width="1200" height="675">
  <figcaption class="text-sm text-stone-500 mt-3 text-center">[캡션 텍스트]</figcaption>
</figure>
```

### 삽입 HTML 템플릿 (en/blog-jawline.html — 커스텀 CSS용)
```html
<figure style="margin:2rem 0;">
  <img src="../img/blog/jawline/[파일명].webp"
       alt="[설명 텍스트]"
       style="width:100%;border-radius:16px;box-shadow:0 4px 20px rgba(0,0,0,0.1);"
       loading="lazy"
       width="1200" height="675">
  <figcaption style="font-size:0.875rem;color:#78716c;margin-top:0.75rem;text-align:center;">[캡션]</figcaption>
</figure>
```

---

## 1. GLP-1 블로그 (blog-glp1.html)

**주제**: GLP-1 다이어트 약물(위고비·마운자로 등) 감량 후 피부 처짐과 리뉴비온 솔루션

### KO — `/renuvion/blog-glp1.html`

| # | 삽입 위치 (h2 뒤) | 권장 이미지 | 파일명 | alt 텍스트 |
|---|-------------------|------------|--------|-----------|
| 1 | **위고비·마운자로 같은 주사 다이어트 약, 지방은 빠르게 줄입니다. 하지만—** | 급격한 체중 감량 전후 피부 변화 일러스트 | `glp1_weight_loss_skin.webp` | GLP-1 약물 감량 후 피부 처짐 변화 일러스트 |
| 2 | **FSN — 피부를 지탱하는 보이지 않는 구조** | FSN(섬유 격막 네트워크) 구조 다이어그램 | `fsn_structure_diagram.webp` | 피하 섬유 격막 네트워크(FSN) 구조 단면도 |
| 3 | **위고비·마운자로 감량 후 처짐이 가장 눈에 띄는 세 곳** | 얼굴/목/팔 3부위 처짐 포인트 표시 이미지 | `sagging_three_areas.webp` | 감량 후 처짐이 심한 세 부위: 턱선, 목, 상완 |
| 4 | **리뉴비온 — FSN 구조에 직접 작용합니다** | 리뉴비온 헬륨 플라즈마 작용 원리 도해 | `renuvion_mechanism.webp` | 리뉴비온 헬륨 플라즈마가 FSN에 작용하는 원리 |
| 5 | **부위별 리뉴비온 적용** | 부위별(얼굴/목/바디) 시술 적용 일러스트 | `renuvion_treatment_areas.webp` | 리뉴비온 부위별 적용: 안면, 목, 바디 |
| 6 | **시술은 어떻게 진행되나요?** | 시술 과정 타임라인 인포그래픽 | `procedure_timeline.webp` | 리뉴비온 시술 과정 타임라인 |

### EN — `/renuvion/en/blog-glp1.html`

| # | 삽입 위치 (h2 뒤) | 파일명 | alt 텍스트 |
|---|-------------------|--------|-----------|
| 1 | **Ozempic, Wegovy, Mounjaro — They Reduce Fat Fast. But—** | `glp1_weight_loss_skin.webp` | Skin laxity changes after GLP-1 weight loss |
| 2 | **The FSN — Your Skin's Invisible Scaffolding** | `fsn_structure_diagram.webp` | Fibrous septal network (FSN) cross-section diagram |
| 3 | **The Three Areas Hit Hardest After Ozempic · Wegovy · Mounjaro Weight Loss** | `sagging_three_areas.webp` | Three areas most affected by sagging: jawline, neck, upper arms |
| 4 | **Renuvion — Reaching the FSN Directly** | `renuvion_mechanism.webp` | How Renuvion helium plasma targets the FSN |
| 5 | **Treatment by Area** | `renuvion_treatment_areas.webp` | Renuvion treatment areas: face, neck, body |
| 6 | **What to Expect** | `procedure_timeline.webp` | Renuvion procedure timeline |

### JA — `/renuvion/ja/blog-glp1.html`

| # | 삽입 위치 (h2 뒤) | 파일명 | alt 텍스트 |
|---|-------------------|--------|-----------|
| 1 | **ウゴービ·オゼンピック·マンジャロ — 脂肪は急速に減ります。しかし—** | `glp1_weight_loss_skin.webp` | GLP-1薬による減量後の皮膚たるみの変化 |
| 2 | **FSN — 皮膚を支える見えない構造** | `fsn_structure_diagram.webp` | 線維中隔ネットワーク（FSN）構造の断面図 |
| 3 | **ウゴービ·マンジャロ減量後にたるみが最も目立つ3つの部位** | `sagging_three_areas.webp` | たるみが目立つ3部位：フェイスライン、首、二の腕 |
| 4 | **リニュビオン — FSN構造に直接アプローチ** | `renuvion_mechanism.webp` | リニュビオンのヘリウムプラズマがFSNに作用する仕組み |
| 5 | **部位別リニュビオンの適用** | `renuvion_treatment_areas.webp` | リニュビオン施術部位：顔、首、ボディ |
| 6 | **施術の流れ** | `procedure_timeline.webp` | リニュビオン施術の流れタイムライン |

---

## 2. 턱선 블로그 (blog-jawline.html)

**주제**: 감량 후 턱선 처짐과 리뉴비온 턱선 리프팅

### KO — `/renuvion/blog-jawline.html`

| # | 삽입 위치 (h2 뒤) | 권장 이미지 | 파일명 | alt 텍스트 |
|---|-------------------|------------|--------|-----------|
| 1 | **살은 빠졌는데, 왜 턱선은 처지는 걸까요?** | 감량 전후 턱선 변화 비교 일러스트 | `jawline_before_after.webp` | 체중 감량 전후 턱선 변화 비교 |
| 2 | **리뉴비온, 어떻게 작용하나요?** | 턱선 피하층에 리뉴비온 적용 단면도 | `jawline_mechanism.webp` | 턱선 피하조직에 리뉴비온이 작용하는 원리 |
| 3 | **턱선에 리뉴비온을 적용하면?** | 턱선 리프팅 효과 전후 이미지/일러스트 | `jawline_result.webp` | 리뉴비온 턱선 시술 후 리프팅 효과 |
| 4 | **시술은 어떻게 진행되나요?** | 턱선 시술 과정 단계별 도해 | `jawline_procedure_steps.webp` | 턱선 리뉴비온 시술 과정 단계별 안내 |

### EN — `/renuvion/en/blog-jawline.html` ⚠️ 커스텀 CSS 페이지

| # | 삽입 위치 (h2 뒤) | 파일명 | alt 텍스트 |
|---|-------------------|--------|-----------|
| 1 | **Why Does the Jawline Sag After Weight Loss?** | `jawline_before_after.webp` | Jawline changes before and after weight loss |
| 2 | **How Renuvion Works: The Science of Helium Plasma RF** | `jawline_mechanism.webp` | How Renuvion helium plasma works on jawline tissue |
| 3 | **What Renuvion Does for Your Jawline** | `jawline_result.webp` | Jawline lifting results after Renuvion |
| 4 | **The Renuvion Procedure: What to Expect** | `jawline_procedure_steps.webp` | Step-by-step Renuvion jawline procedure |

> ⚠️ **참고**: `en/blog-jawline.html`은 Tailwind이 아닌 커스텀 CSS를 사용합니다. 위의 "커스텀 CSS용 HTML 템플릿"을 사용하세요. 이미지 경로는 `../img/blog/jawline/` 형식입니다.

### JA — `/renuvion/ja/blog-jawline.html`

| # | 삽입 위치 (h2 뒤) | 파일명 | alt 텍스트 |
|---|-------------------|--------|-----------|
| 1 | **痩せたのに、なぜフェイスラインは処みるのでしょう？** | `jawline_before_after.webp` | 減量前後のフェイスライン変化比較 |
| 2 | **リニュビオン — どのように作用しますか？** | `jawline_mechanism.webp` | フェイスラインの皮下組織にリニュビオンが作用する仕組み |
| 3 | **フェイスラインにリニュビオンを適用すると？** | `jawline_result.webp` | リニュビオン施術後のフェイスラインリフティング効果 |
| 4 | **施術はどのように進みますか？** | `jawline_procedure_steps.webp` | フェイスラインのリニュビオン施術プロセス |

---

## 3. 리뉴비온 가이드 (blog-renuvion-guide.html)

**주제**: 리뉴비온 종합 가이드 — 원리, FDA, 비교, 시술 과정, 회복

### KO — `/renuvion/blog-renuvion-guide.html`

| # | 삽입 위치 (h2 뒤) | 권장 이미지 | 파일명 | alt 텍스트 |
|---|-------------------|------------|--------|-----------|
| 1 | **1. 리뉴비온이란?** | 리뉴비온 디바이스 제품 사진 | `renuvion_device.webp` | 리뉴비온(Renuvion) 의료기기 외관 |
| 2 | **2. 작동 원리 — 헬륨 플라즈마 + RF** | 헬륨 플라즈마 + RF 에너지 작용 메커니즘 도해 | `helium_plasma_rf_mechanism.webp` | 헬륨 플라즈마와 RF 에너지의 결합 작동 원리 |
| 3 | **3. FDA 승인과 안전성** | FDA 승인 마크 / 안전성 관련 그래픽 | `fda_approval_badge.webp` | FDA 승인 리뉴비온 안전성 인증 |
| 4 | **4. 적용 부위 — 안면부터 바디까지** | 전신 적용 부위 맵 (얼굴·목·팔·복부·허벅지) | `full_body_treatment_map.webp` | 리뉴비온 전신 적용 부위: 안면, 목, 팔, 복부, 허벅지 |
| 5 | **5. 기존 시술과 비교** | 비교 차트 인포그래픽 (리뉴비온 vs 서마지 vs 울쎄라 vs 수술) | `treatment_comparison_chart.webp` | 리뉴비온 vs 서마지 vs 울쎄라 vs 외과 수술 비교 |
| 6 | **6. 시술 과정** | 시술실 환경 / 과정 타임라인 인포그래픽 | `procedure_room_timeline.webp` | 리뉴비온 시술 과정 타임라인 |
| 7 | **7. 회복 과정과 주의사항** | 회복 타임라인 (1주→2주→4주→3개월) | `recovery_timeline.webp` | 시술 후 회복 과정 타임라인: 1주, 2주, 4주, 3개월 |
| 8 | **8. 효과 지속 기간** | 효과 지속 그래프 (1년~5년+) | `effect_duration_graph.webp` | 리뉴비온 효과 지속 기간 그래프 |

### EN — `/renuvion/en/blog-renuvion-guide.html`

| # | 삽입 위치 (h2 뒤) | 파일명 | alt 텍스트 |
|---|-------------------|--------|-----------|
| 1 | **1. What is Renuvion?** | `renuvion_device.webp` | Renuvion medical device |
| 2 | **2. How It Works — Helium Plasma + RF** | `helium_plasma_rf_mechanism.webp` | How helium plasma and RF energy work together |
| 3 | **3. FDA Approval and Safety** | `fda_approval_badge.webp` | FDA-approved Renuvion safety certification |
| 4 | **4. Treatment Areas — Face to Body** | `full_body_treatment_map.webp` | Full body treatment map: face, neck, arms, abdomen, thighs |
| 5 | **5. Comparison with Other Treatments** | `treatment_comparison_chart.webp` | Renuvion vs Thermage vs Ultherapy vs surgery comparison |
| 6 | **6. The Procedure** | `procedure_room_timeline.webp` | Renuvion procedure timeline |
| 7 | **7. Recovery Process and Precautions** | `recovery_timeline.webp` | Post-procedure recovery timeline: 1 week, 2 weeks, 4 weeks, 3 months |
| 8 | **8. How Long Results Last** | `effect_duration_graph.webp` | Renuvion results longevity graph |

### JA — `/renuvion/ja/blog-renuvion-guide.html`

| # | 삽입 위치 (h2 뒤) | 파일명 | alt 텍스트 |
|---|-------------------|--------|-----------|
| 1 | **1. リニュビオンとは？** | `renuvion_device.webp` | リニュビオン（Renuvion）医療機器 |
| 2 | **2. 作動原理 — ヘリウムプラズマ + RF** | `helium_plasma_rf_mechanism.webp` | ヘリウムプラズマとRFエネルギーの作動原理 |
| 3 | **3. FDA承認と安全性** | `fda_approval_badge.webp` | FDA承認リニュビオンの安全性認証 |
| 4 | **4. 適応部位 — 顔からボディまで** | `full_body_treatment_map.webp` | 全身適応部位マップ：顔、首、腕、腹部、太もも |
| 5 | **5. 従来施術との比較** | `treatment_comparison_chart.webp` | リニュビオン vs サーマジ vs ウルセラ vs 外科手術の比較 |
| 6 | **6. 施術の流れ** | `procedure_room_timeline.webp` | リニュビオン施術プロセスのタイムライン |
| 7 | **7. 回復過程と注意事項** | `recovery_timeline.webp` | 施術後の回復タイムライン：1週間、2週間、4週間、3ヶ月 |
| 8 | **8. 効果の持続期間** | `effect_duration_graph.webp` | リニュビオン効果持続期間のグラフ |

---

## 필요 이미지 총 목록

3개 블로그 × 3개 언어 = 9개 페이지에서 **동일 이미지를 언어별로 공유**합니다.
alt 텍스트와 figcaption만 언어별로 다릅니다.

### GLP-1 블로그용 (6개)
| 파일명 | 설명 | 비율 |
|--------|------|------|
| `img/blog/glp1/glp1_weight_loss_skin.webp` | GLP-1 감량 후 피부 변화 일러스트 | 16:9 |
| `img/blog/glp1/fsn_structure_diagram.webp` | FSN 구조 단면 다이어그램 | 4:3 |
| `img/blog/glp1/sagging_three_areas.webp` | 처짐 3대 부위 포인트 이미지 | 16:9 |
| `img/blog/glp1/renuvion_mechanism.webp` | 리뉴비온 작용 원리 도해 | 4:3 |
| `img/blog/glp1/renuvion_treatment_areas.webp` | 부위별 시술 적용 일러스트 | 16:9 |
| `img/blog/glp1/procedure_timeline.webp` | 시술 과정 타임라인 인포그래픽 | 16:9 |

### 턱선 블로그용 (4개)
| 파일명 | 설명 | 비율 |
|--------|------|------|
| `img/blog/jawline/jawline_before_after.webp` | 턱선 전후 변화 비교 | 16:9 |
| `img/blog/jawline/jawline_mechanism.webp` | 턱선 피하층 작용 단면도 | 4:3 |
| `img/blog/jawline/jawline_result.webp` | 턱선 리프팅 결과 이미지 | 16:9 |
| `img/blog/jawline/jawline_procedure_steps.webp` | 시술 단계별 도해 | 16:9 |

### 리뉴비온 가이드용 (8개)
| 파일명 | 설명 | 비율 |
|--------|------|------|
| `img/blog/renuvion-guide/renuvion_device.webp` | 리뉴비온 디바이스 제품 사진 | 4:3 |
| `img/blog/renuvion-guide/helium_plasma_rf_mechanism.webp` | 헬륨 플라즈마 + RF 메커니즘 | 4:3 |
| `img/blog/renuvion-guide/fda_approval_badge.webp` | FDA 승인 마크 그래픽 | 3:2 |
| `img/blog/renuvion-guide/full_body_treatment_map.webp` | 전신 부위 맵 | 3:4 (세로) |
| `img/blog/renuvion-guide/treatment_comparison_chart.webp` | 시술 비교 인포그래픽 | 16:9 |
| `img/blog/renuvion-guide/procedure_room_timeline.webp` | 시술 과정 타임라인 | 16:9 |
| `img/blog/renuvion-guide/recovery_timeline.webp` | 회복 과정 타임라인 | 16:9 |
| `img/blog/renuvion-guide/effect_duration_graph.webp` | 효과 지속 기간 그래프 | 16:9 |

### 총계: **18개 이미지 파일** 필요

---

## 작업 순서 체크리스트

- [ ] `/renuvion/img/blog/glp1/`, `jawline/`, `renuvion-guide/` 디렉토리 생성
- [ ] 이미지 18개 제작 또는 소싱
- [ ] 각 이미지 WebP 변환 + 최적화 (200KB 이하)
- [ ] KO 블로그 3개 페이지에 `<figure>` 삽입 (14개소)
- [ ] EN 블로그 3개 페이지에 `<figure>` 삽입 (14개소) — `en/blog-jawline.html`은 커스텀 CSS 템플릿 사용
- [ ] JA 블로그 3개 페이지에 `<figure>` 삽입 (14개소)
- [ ] 모든 alt 텍스트 언어별 확인
- [ ] 모바일 반응형 확인 (각 이미지 `w-full` / `width:100%`)
- [ ] 페이지 로딩 속도 테스트 (Lighthouse)
