# AllinOneDesign — 기능 상세 노트 (버전별)


> 버전별로 더해진 기능의 자세한 동작과 명령어입니다. 개요는 [README](../README.md), 사용 설명서는 [docs/manual.html](manual.html)을 보세요.

시스템 설계부터 회로·PCB·기구까지 한 화면에서 순서대로 진행하는 단일 HTML 설계 도구입니다. 상단의 단계 표시줄로 이동합니다.

1. **시스템 다이어그램** — 부품을 정하지 않은 **HW 블록 다이어그램**(아키텍처)을 그립니다. 블록은 전원(Battery Input · PMIC / LDO / Buck · Watchdog / Reset) → 통신(CAN-FD Bus · Transceiver) → 제어(Main MCU: Core · ADC · PWM/Timer · Safety) → 구동·센싱·진단(H-Bridge / Gate Driver · Current Sensing & Temp. · Debug / Calib.) → 외부 연결(External Connector) 띠로 나뉘고, 화살표에 레일(VBAT 12 V, VCC_MCU 3.3 V…)·버스(CAN_H / CAN_L)·제어/피드백 신호(Control PWM/EN, Analog Feedback ADC…)를 적습니다. 띠를 건너뛰는 전원은 받는 블록 위에 `⇢ VCC_DRV 12 V` 태그로 표시합니다.
   - 결정론: 요구사항 문장 → `arch` 규칙(전압·배터리, CAN/CAN-FD/LIN/이더넷, DC/BLDC 모터, 전류·온도·홀 센싱, ECU·ASIL → 워치독·안전, XCP·JTAG 디버그, 플래시, LED/버튼).
   - 편집: `block <그룹> "<이름>" --feat "…"` · `feat` · `rename` · `move` · `link <A> <B> "<라벨>" --kind power|signal|bus --both` · `unlink` · `del`, 또는 오른쪽 패널에서 이름·그룹·기능을 고칩니다.
   - AI 모드: Claude가 같은 명령으로 블록과 인터페이스를 설계합니다(부품 번호는 쓰지 않음, 회로 생성은 요청할 때만).
   - 블록마다 `impl`로 회로 라이브러리 블록을 연결해 두면(기본값은 규칙으로 채움) **다음: 회로 생성**이 그 블록들로 회로도와 보드를 만듭니다. 대응 블록이 없는 HW 블록(예: Watchdog, Relay Driver)은 알려 주고 회로 단계에서 직접 추가합니다.
   - **부품 구성** 탭은 회로 계획·보드의 부품 수준 다이어그램입니다. **보드에서 추출**은 불러온 보드에서 부품 번호를 뺀 HW 블록을 가져옵니다. SVG로 저장할 수 있습니다.
2. **회로** — 다이어그램의 블록으로 **회로만** 만듭니다(`다음: 회로 생성`): 부품 선정 · 넷리스트 · MCU 핀 배정 · 회로도. 부품 배치·배선은 하지 않습니다. 회로도 편집·회로 CLI는 아래 설명과 같습니다.
3. **PCB** — 처음 들어오면 **PCB 설계 시작** 카드가 열립니다: 동박 층(2/4/6/8/10), 보드 크기(최소화 · 자동 · 직접), 배치 전략, 이어서 자동 배선을 고르면 배치·배선 CLI가 `board layers` → `board minimize`/`reset` → `route`를 차례로 실행합니다. 1단계에서 적어 둔 PCB 조건(예: "8층, 크기 최소화")이 미리 채워집니다. 이 단계에서는 배선을 위해 **회로를 함께 고칠 수 있습니다** — `pinswap`으로 MCU 핀 배정을 배선하기 좋게 바꾸면 보드 넷·회로도·HSIS가 함께 바뀌고, 분할 보기에서 회로도를 직접 편집할 수도 있습니다. 시뮬레이션, 3D/TOP/BOTTOM 보기.
4. **기구 CAD** — 보호 하우징을 Text-to-CAD 콘솔로 설계합니다. PCB가 배치된 뒤에 열립니다.

## 외부 FET 파워 스테이지 — H-브리지 · 3상 게이트 드라이버 블록 (v1.51.0)

- 이전에는 "H-Bridge / Gate Driver IC" 블록이 `dcmotor`(로우사이드 AO3400A 1개)로, BLDC는 FET 내장 DRV8313(2.5 A)로 만들어져 회로도에 게이트 드라이버·외부 FET가 없었고, EPS 템플릿의 "3-Phase MOSFET Inverter"는 회로 구현이 비어 있었습니다.
- 새 회로 블록 `hbridge` (`--i` 모터 전류 A): 하프브리지 게이트 드라이버 IR2104S ×2(부트스트랩 ES1D + 1 µF, VCC 디커플링, nSD 공용 + 10 kΩ 풀다운) + N-MOSFET ×4 (DPAK `TO-252`, VM에 맞춰 40/60/100 V — IPD90N04S4-04 등 AEC-Q101) + 게이트 10 Ω · G-S 10 kΩ + 로우사이드 공통 션트(전류에 맞춰 10 m~0.25 mΩ, 2512, 손실 표기) + INA181A2-Q1(×50) → RC → ADC + VM 벌크 470 µF(전류 20 A당 1개) · 세라믹 2.2 µF ×2 + 모터 단자 5.08 mm. MCU 신호 HB_INA/HB_INB(PWM) · HB_EN · HB_ISNS(ADC).
- `gdrv3` (`--i` 상전류, `--hall`): IR2104S ×3 + N-MOSFET ×6 + 레그별 션트·앰프 ×3 + 벌크 + 3상 단자 + 홀 입력(선택). PWM은 3상 그룹(pwm3).
- 병렬 FET: 전류 ≤ 25 A → 1, ≤ 60 A → 2, ≤ 100 A → 3, 그 이상 → 4(위치마다 게이트 저항 개별). FET 발열 P = (I/병렬)²·Rds·0.6. 같은 블록을 두 번 넣으면 넷 이름에 HB2_ / PH2_ 접두사.
- 큰 전류(모터 블록 합 > 2 A)이면 `pwr_in`이 SS14 대신 역전압 보호 P-MOSFET(SQD50P04-09L, 병렬) + 게이트 풀다운 + 12 V 제너, 입력 단자 5.08 mm를 씁니다. 빌드가 `curr`(넷 → A)를 내고 `toBoard`가 `B.netCurrent`에 넣어 트레이스 폭 계산(`CURRENT.widths`)이 모터 전류를 씁니다(`HB\d*_A/B`, `PH\d+_U/V/W`도 상 넷으로 인식).
- 블록 선택: `HWARCH.motorKind(text,bldc)` — DC 모터는 "H-bridge · 정/역 · 4 MOSFET · 게이트 드라이버 · 외부 FET" 또는 3 A 초과면 `hbridge`, BLDC는 2.5 A 초과나 외부 FET/게이트 드라이버/인버터면 `gdrv3`, 아니면 기존 `dcmotor`/`bldc`. `toPlan` 직전 `upgradeMotor`가 AI나 이전 버전이 `dcmotor`/`bldc`로 남긴 블록을 문구·요구사항 전류로 승격하고 로그를 남기며, 옆의 인버터/MOSFET 블록은 `via`(→ 그 회로에 포함)로 표시해 "회로 구현 없음"에서 뺍니다. 고전압(400 V+, SiC, IGBT, 절연 게이트) 문구가 있으면 승격하지 않습니다.
- 템플릿: EPS `gate`는 `gdrv3`(타입 답변 60/120/200 A → `i`), BCM H-브리지 옵션은 `hbridge`. AI 프롬프트에 모터 파워 스테이지 선택 규칙 추가. 2단계 콘솔 자연어 "H-브리지 추가", "게이트 드라이버 추가"도 새 블록으로.

## 데이터시트 PDF → 핀 표 → 라이브러리 (v1.50.0)

- `src/core/dspdf.js` (`DSPDF`): 데이터시트 텍스트(페이지별 pdf.js 텍스트 항목 {str,x,y} 또는 일반 텍스트)에서 핀 표를 찾습니다. 같은 y의 항목을 한 줄로 묶고(`linesOf`), "Pin Configuration / Pin Description / Terminal Functions / 핀 설명" 머리 뒤에서 **핀 번호(1, 2 … · BGA A1) + 핀 이름(VIN, nRESET, GPIO_1 …)** 행(번호 먼저 또는 이름 먼저)이 4개 이상 이어지면 표로 보고, "Absolute Maximum / Electrical Characteristics …"에서 끝냅니다. 번호 열이 여럿(SOIC TSSOP …)이면 열마다 후보를 만들고 머리글의 패키지 이름을 열에 붙입니다. 점수 = 번호 연속성·이름 비율·전원 핀 존재. `parse(pages,{mpn,pkg,npins})` → `{mpn,title,pkg,npins,pins:[{num,name,desc}],conf,notes,candidates,packages}`; `/RESET·#RESET·~RESET → nRESET`. `sectionText`(핀 표 페이지만) + `aiPrompt/fromAi`로 Claude 판독, `record(r,file)`는 PARTLIB 레코드(출처 `ds`, 승인 목록에 저장).
- `src/app/pdfui.js`: pdf.js(3.11.174, cdnjs)를 **필요할 때만** 로드해 PDF 텍스트를 뽑고(최대 60쪽, .txt도 가능), 후보 표가 여럿이면 패키지 선택 카드, 규칙 확신도 < 60 %이거나 표가 없으면 AI 모드에서 Claude가 핀 표 페이지를 읽습니다. 저장 확인 뒤 `plRemember` → IndexedDB. 진입점: 콘솔 `datasheet <MPN> [--pkg SOIC] [--pins 14]`(1단계·회로도 콘솔, 저장 뒤 그 부품을 쓰는 블록은 `impl … part`로 재연결), 1단계 부품 선택에서 핀 정보가 없을 때 "데이터시트 PDF 올리기" 질문, `add part`/`replace` 흐름의 첫 선택지 "데이터시트 PDF 올리기", 부품 라이브러리 대화상자의 **데이터시트 PDF → 핀** 버튼.
- `PARTLIB.ORDER`에 `ds`(승인 목록 다음, 내장 DB·Claude 추정보다 우선), 출처 표시 "데이터시트". 스캔(이미지) PDF는 텍스트가 없어 읽지 못하며 안내 후 `add part … --pins`를 권합니다.

## 안전 목표(SG) 기반 아키텍처 추천 · 검증 (v1.49.0)

- `src/core/sgarch.js` (`SGARCH`): 안전 목표 = {id, text, asil, ftti(ms), kind(actuation·loss·thermal·hv·data), state(안전 상태), path(위반 경로 블록)}. `GOALS`에 EPS·BMS·BCM·INV 템플릿별 기본 목표(예: EPS SG1 의도하지 않은 조향 토크 방지 ASIL D FTTI 50 ms → 토크 0·상 차단). `setGoals/addGoal/removeGoal/tag/tagBlock`: 경로 블록·링크에 `sg` 태그, 메커니즘 블록은 감지 종류로 자동 태그, 블록 ASIL을 목표 등급으로 올림, 시스템 ASIL은 최고 목표.
- `verify(A)`: 목표마다 규칙 검사 — ①감지 블록(위반 종류를 잡는 감시 IC·fault 리드백·모니터·리던던트 센서) ②C 이상이면 세이프 스테이트 차단 블록 + 메인 MCU가 아닌 곳에서 나오는 독립 `safe` 링크 ③감지+반응 지연 ≤ FTTI(`MECHX` 표: det/act ms) ④감지가 MCU 안에서만이면 위반, D는 락스텝 MCU·세이프티 MCU·2채널 중 하나 ⑤전원 감시 없는 공통 원인 ⑥경로 미지정. DC는 감지 메커니즘 결합(최대 99 %).
- `propose(A)`: 구조 변형 3안 — `single` 단일 MCU+외부 감시, `dual` 메인+세이프티 MCU(`smcu`, 상호 감시 safe 링크, SAFE_EN 차단 링크), `decomp` ASIL 분해 2채널(`DUP_IDS` 복제 #2, 채널 비교 링크). 등급별 메커니즘 세트를 임시 사본에 적용해 검증·DC·FTTI 만족 수·추가 블록/부품/원가(`MECHX.cost`)·복잡도로 점수(검증 통과 40 + DC·FTTI − 원가·복잡도, 가용성 목표는 분해 가산). `applyVariant(A,HW,key)`가 실제 적용(`SAFETY.apply` + SW 항목), `A.safety.variant` 기록.
- 흐름: 제품 템플릿이면 부품 선택 뒤, 아니면 ASIL이 QM이 아닐 때(목표를 요구사항에서 유도: 구동 블록 → actuation, 그 외 data · loss · thermal) **안전 목표 선택(복수) → 변형 추천 카드 → 선택 적용 → 검증 ✓/✗** 순으로 Q&A. 콘솔 `sg list|defaults [eps]|add "…" --asil D --ftti 50 --kind … --state "…" --path a,b|del SGn|tag <블록> SGn [--off]|variants|apply single|dual|decomp|verify`; 블록 편집 패널에 SG 체크박스; HW 다이어그램 블록 오른쪽 아래에 SG 태그; `HWARCH.text`에 `{SG1,SG2}`; `safety status`에 검증 결과 포함. AI 프롬프트에 SG 규칙·현재 목표(`aiRules`)가 들어가고, 안전 블록을 바꾼 뒤 `sg verify`로 ✗를 고치도록 지시.
- `SAFETY.hasMech`: 블록의 `safety` id로도 메커니즘 존재를 인식(세이프티 MCU = lockstep).

## 하우징 시안 A·B·C·D 선택 (v1.48.0)

- `HOUSING.CONCEPTS`: **A** 다이캐스팅 알루미늄 ECU(ADC12 베이스+커버 · 커버 방열 핀 · 코너 장착 이어 · 커넥터 플랜지 · O-링) · **B** PC/ABS 사출 스냅핏 박스(핀 없음 · 스냅 훅+보조 나사 2개 · 키홀 장착 · 내부 리브 · LED 라이트 파이프 · 그로밋) · **C** 압출 알루미늄 프로파일+엔드 플레이트(A6063 · 윗면 가로 핀 · 엔드 플레이트 M3×4 · DIN 클립 · 커넥터는 엔드 플레이트) · **D** 하이브리드(ADC12 베이스에 바닥 핀·이어, PC/ABS 커버에 커넥터 헤더 일체 성형·라이트 파이프·황동 인서트).
- `inp.concept`(A|B|C|D, 없으면 자동: 금속 → A, A6063 → C, 플라스틱 → B)이 베이스/커버 재질(`d.m`/`d.mLid`), 핀 위치(`fins.where` lid|floor|top), 체결(`fasten` screw|snap|endplate|insert), 장착(`ears` ear|slot|din)을 정하고, 질량·원가는 커버 부피 비율(`lidFrac`)로 두 재질을 섞어 계산합니다. 시안을 지정하면 재질 비교(`R.all`)는 그 베이스 재질 하나만 계산합니다.
- 기구 CAD 왼쪽 **하우징 시안** 카드(자동·A·B·C·D)로 고르면 3D에 이어·슬롯·DIN 클립·스냅 훅·엔드 플레이트·성형 커넥터 헤더·LED·바닥 핀이 시안별로 그려지고 커버는 커버 재질 색으로 표시됩니다. 콘솔 `set concept A|B|C|D|auto`, PCB 콘솔 `housing --concept D`, 자연어 "하이브리드로", "스냅핏 사출 케이스", "압출 프로파일", "다이캐스팅 하우징", "시안 C". AI 프롬프트에 시안 설명이 들어갑니다.

## 보드가 작으면 키워서 재배치·재배선 (v1.47.1)

- `reset`(처음부터 배치): 자리가 모자라 겹치는 부품(`fails`)이 있으면 보드를 10 %씩(가운데 기준) 키워 다시 배치, 원래 면적의 3배까지(`--no-grow`로 끔). 메시지 "보드가 40 × 30 mm로는 부족해 44 × 33 mm로 키웠습니다".
- `board minimize`: 탐색 크기가 원래 보드보다 커도 멈추지 않고 원래 면적의 3배(`--maxgrow N`)까지 키워 가며 배치(`--no-grow`면 이전처럼 멈춤). 결과에 "면적 N% 증가 — 원래 크기에 부품이 안 들어가 키움". `--both`가 이제 `AUTOPLACE.minimize`에 전달됨(양면 배치로 최소화).
- AI 프롬프트: "보드 밖 부품"에서 멈추지 말고 reset → route.

## 보드 외곽 그리기 도구 (v1.47.0)

- `src/app/shapeui.js`: PCB 편집 도구 **외곽 그리기 (O)** — 하위 모양 사각형·라운드(코너 R 입력)·원·타원은 끌어서, 다각형은 꼭짓점 클릭(첫 점 재클릭·더블클릭·Enter로 완성, Esc 취소), 꼭짓점 모드는 현재 외곽의 점을 끌어 수정, 컷아웃 원·사각은 끌어서 추가, 컷아웃 지우기는 클릭. 격자 스냅, 미리보기(치수 표시).
- `PCBEDIT.setOutlineRing(B,ring,meta)`: 보드 좌표로 그린 링을 외곽으로 — 원점을 링의 왼쪽 아래로 옮기면서 부품·트랙·비아·구멍을 같이 이동(`translateAll`)해 부품이 새 외곽에 대해 제자리에 있도록, 밖으로 나간 컷아웃·장착 구멍은 삭제, `B.shape={kind:'poly'|…}`. 되돌리기는 이동량까지 복원.
- `pcbui`: 도구 목록·툴바(하위 모양 줄)·peDown/Drag/Up/Click/Dbl/키(Enter·Esc·O) 위임, 오버레이에 미리보기.

## ECU 라우팅 기준 — 우선순위 · 리턴 비아 · 외곽 금지 · 접지 분리 · 써멀 비아 (v1.46.0)

- `autoroute.netPrio(B,net,W)`: 0 대전류 전원·구동(전류 ≥ 0.5 A 레일·모터 상·GND) → 1 고속·클록·차동(`HS_RE`: XTAL·CLK·CAN_H/L·USB D±·SPI SCK·SWCLK·PWM_U/V/W·LIN…) → 2 민감 아날로그(`AN_RE`: ADC·SENSE·VREF·VMON·NTC·HALL·TORQUE…) → 3 일반 디지털. `route`는 모든 전략에서 이 순서(같은 등급 안에서는 짧은 넷 먼저)로 배선하고 "배선 순서" 줄을 출력(`--order length`로 끔). 노이즈 전략은 스위칭 넷을 0등급으로.
- 외곽 금지 띠: `prepare`가 외곽(다각형 포함) 2 mm 안 셀을 `G.edgeBand`로 표시, 1등급(고속) 넷의 A*에 셀당 1.5 비용 추가(`--edge N`, `--no-edge`).
- 리턴 비아: `autoroute.returnVias(B,{dist,clear,via,W})` — GND 플레인/동박면이 있을 때 고속·아날로그 넷의 층 전환 비아 0.8 mm(→1.0→1.3) 옆 8방향 중 빈 자리에 GND 비아(`ret:true`) 추가. `route`가 기본 실행(`--retvia 0.8`, `--no-retvia`), 결과 "리턴(GND) 비아 N개 추가 · 자리 없음 M개".
- 가이드라인 규칙 5개 추가(프리셋별 가중치): `rt_priority`(우선 넷 우회율 = 배선 길이/맨해튼 거리, 2.2× 초과 지적), `rt_return_via`(신호 비아 1 mm 내 GND 비아 비율, 고속 넷 비아 > 2개 지적), `rt_edge_keepout`(고속 트랙 중 외곽 2 mm 띠 비율), `pw_agnd_star`(아날로그 부품군 ↔ 스위칭·구동 부품군 거리 ≥ 8 mm, AGND가 있으면 GND 연결점 1개), `th_via_array`(노출 패드 아래 비아 수 / 필요 수). 디커플링(`pl_decoupling`·`sch_decap`·`sch_bulk`)과 열 패드(`ds_thermal_pad`)는 기존 규칙.
- AI 프롬프트에 라우팅 기준과 규칙 키 안내.

## 전류 기반 배선 폭 (v1.45.0)

- 이전: 넷 이름으로 전원(0.3 mm)/신호(0.2 mm)만 구분, 전류는 보지 않음.
- `src/core/current.js` (`CURRENT`): IPC-2221 `ipcWidth(I,{oz,dT,inner})`·`ipcCurrent`·`ipcRise`; 부품 부하표 `LOADS`(모터 드라이버·게이트 드라이버·벅·LDO·PMIC·MCU·CAN·플래시·센서 앰프·LED·RF, 부품 번호 정규식 → A·역할); 레일 전압은 넷 이름(`+12V`, `VCC_5V`, `+3V3`, `VIN_RAW`…)에서, 모터 상 넷은 이름(`PH_U`, `OUT1`, `MOTOR_A`…)에서. `netCurrents(B)`: 부품마다 전원 레일에 소비 전류를 더하고(레귤레이터는 출력 레일 전류 × V비/효율로 입력 레일에), 모터 드라이버는 상 넷에 상전류(요구사항의 "N A" 또는 블록 `params.i`, 없으면 부품 정격)와 전원 레일에 0.7×, 입력 보호 넷은 첫 레일과 동일, GND는 최대 레일 전류. `widths(B,{oz,dT,cap})`: 권장 폭·상한(기본 3 mm, 넘으면 동박면 권장)·사용자 지정(`B.netWidth`, `B.netCurrent`). `check(B)`: 배선된 트랙이 권장의 85 % 미만이면 온도 상승과 함께 경고. `text(B)` 표.
- 배선기: `widthFor`가 `o.netWidth[net]`(상한 `widthCap`)을 우선. 넓은 넷은 A*에서 중심선 주변 `dil` 셀(기본 폭 대비 초과분)까지 비어 있어야 통과(할로는 기본 폭으로 칠해져 있으므로).
- 콘솔: `width`(표) · `width <넷> <mm|auto>` · `width <넷> --current A` · `--oz`·`--dt`; `route --iw [--iwmax 2]`로 전원·모터 넷(≥0.5 A, 권장 > 기본 전원 폭)에 적용, 지정 폭은 항상 적용; 넓은 폭으로 자리가 없으면 기본 전원 폭으로 다시 배선하고 "동박면으로 보강" 안내; `drc`에 "전류 대비 폭 부족" 항목. 문장: "전류 기준으로 폭 맞춰 배선", "PH_U 폭 2mm로", "+12V 전류 4A로 배선". AI 프롬프트에 width/route --iw 안내. 스냅샷에 netWidth/netCurrent/oz/dT 저장.

## 보드 외곽을 따르는 하우징 (v1.44.0)

- 이전: 하우징은 보드의 바운딩 사각형(Lo×Wo, 코너 R)만 사용 → 원형·타원·L자 보드도 사각 하우징.
- `housing.js`: 다각형 도우미 `offsetRing`(CCW 링을 d만큼 바깥/안쪽으로 오프셋, 마이터·베벨), `ringPoints`(둘레를 따라 n점), `ringHit`(점에서 방향으로 쏜 선이 링을 만나는 점·법선), `shapedBoard`. `boardNeeds`에 `ring/shaped/shapeKind`. `design()`: shaped면 `geo.ringI`(= 보드 외곽 + gap) · `geo.ringO`(= + rim) · `areaO/areaI/perO`, 외형 치수는 링의 바운딩, 커버 나사는 둘레를 따라 균등 배치, 지지 보스는 구멍이 없으면 외곽 안쪽 4점(중앙 보스 후보는 보드 안만), 핀(fins)은 안쪽 링에 완전히 들어가는 것만(`fins.keep`), 체적·질량은 링 면적·둘레로.
- 3D(`mechui.mechGroup`): shaped면 네 벽 대신 **링 벽 한 덩어리**(바깥 링 − 안쪽 링 extrude), 바닥·커버 판·R/C 밴드는 링 오프셋으로, 커넥터 창·벽 구멍은 벽 면에 투영한 마커(`ringHit`), 가스켓 선은 링 오프셋.
- 도면 SVG·부품도 SVG: 평면도가 다각형 경로(외곽·안쪽·R/C·O-링 홈), 보드 외곽도 다각형. OpenSCAD: `psolid(pts,z,layers)` + `outerPts/innerPts` polygon 기반 shell. `HOUSING.text`에 "보드 외곽을 따르는 하우징 (원형) · 바닥 면적 · 둘레".
- `PCBEDIT.setShape`: 새 외곽 밖으로 나간 장착 구멍은 삭제(메시지에 표시).

## 양면 배치 옵션 (v1.43.1)

- 기본은 **상단 단면**(SMT 리플로 1회 · 가장 싼 조립 · 커넥터·스루홀·전해 캡은 어차피 상단). `--both`가 있어야 하단을 쓰며, 이전엔 2핀 수동소자만 하단 후보였음.
- `autoplace`: `--both`면 수동소자 + **소형 SMD IC**(바운딩 ≤ 7 mm: SOT-23·SOIC-8급, MCU·드라이버·레귤레이터·FET·0.3 W 이상 발열 부품 제외)도 하단 후보. `bothIcs:false`면 2핀만.
- 3단계 시작 카드 "양면 배치" 체크 → `reset/board minimize --both`. 문장: "양면으로 다시 배치", "하단에도 부품 놓고 배선" → `--both`. AI 프롬프트에 단면/양면 규칙.

## 회로 안 단가 모델 — 부품 + PCB + 조립 + 등급 (v1.43.0)

- 왜 비슷했나: 세 안은 헤더·플래시·LED·LDO↔벅 같은 센트 단위 블록만 바꾸고, MCU(TC364 $17.5 = 부품값 65%)·드라이버·CAN은 요구사항으로 고정이라 부품값이 거의 같았음. PCB·조립·등급은 아예 없었음.
- `newproj.costModel(r,B,{layers,grade})`: PCB 제작 `$/cm²`(2층 0.065 · 4층 0.14 · 6층 0.24 · 8층 0.36 · 10층 0.5, 셋업 $0.6) × 추정 보드 면적, 조립 `1.2 + 부품×0.03 + 패드×0.01 + 스루홀 핀×0.04`, 등급 계수(상용 1.0 · 산업 1.12 · 핵심 IC AEC 1.2 · 전 IC AEC 1.35 · 전 부품 AEC+보호 1.5)를 U/Q/D/J/Y 부품값에 적용. 500개 기준 추정.
- `variants`: 안별 티어 — 저가형 2층(모터+AURIX면 4층)·상용(차량이면 핵심 IC만 AEC), 표준 4층(모터/CAN)·전 IC AEC, 확장형 4층(AURIX+모터면 6층)·전 부품 AEC. `plan.pcb.layers`가 3단계 시작 카드 기본 층수로 이어짐. `planMetrics.price`는 예상 단가(총액), `partsPrice`는 부품값, `cost`에 내역. 저가형 diff에 "MCU는 요구사항으로 고정" 설명.
- 카드: 예상 단가 + 내역 줄(부품 · PCB n층 · 조립 · 등급), BOM 버튼·회로 생성 메시지·`variants` 텍스트에 내역. 가격 점수는 총액 기준.

## 부품 이동·뒤집기 뒤 자동 재배선 (v1.42.1)

- `pcbcli.cliOne` (`move`·`rotate`·`flip`): 부품의 패드가 움직이면 트랙은 그 자리에 남아 끊기므로, 그 부품 넷(플레인 넷 제외)의 **자동 배선 트랙·비아를 지우고 바로 `route --nets …`로 다시 배선**. `--no-route`면 지우기만 하고 "열린 연결 N개 → route" 안내. 손으로 그린 트랙은 보존(끊기면 래츠네스트·DRC에 표시). 되돌리기 1회로 이동+재배선 복원.
- 문장 규칙: "U3를 하단으로/뒤집어", "C5를 20,30으로 옮겨", "U1 90도 돌려", "배선 없이 …" → flip/move/rotate [--no-route]. AI 프롬프트에 동작 설명.

## 보드 외곽 모양 — 사각형 외 (v1.42.0)

- `pcbedit.js`: `SHAPES` rect · round · circle · oval(스타디움) · L · T · hex · oct · poly. `shapeRing(kind,p)` → 외곽 링, `setShape(B,kind,p,{anchor})` → `B.outline[0]`·W·H·`B.shape` 갱신 + 보드 밖 부품 목록, `addCutout(B,'circle'|'rect',{x,y,d|w,h,r})` → 안쪽 링(구멍) 추가(`B.cutouts`), `clearCutouts`, `shapeText`. `resizeBoard`는 모양 보드를 비례 파라미터로 다시 생성(원형은 min(W,H) 지름). `PCB.inBoard(x,y,outline)` = 외곽 안 ∧ 구멍 밖.
- 배치: `autoplace`가 외곽(모든 꼭짓점·중심)과 컷아웃(바운딩 겹침)을 피함. 배선: `autoroute.outlineBlock`이 컷아웃 셀을 막고 테두리 캡을 칠함. 3D·KiCad 내보내기는 이미 다중 링 지원.
- 3단계 시작 카드: **보드 모양** 선택(사각형·라운드·원형·타원·L자·T자·육각·팔각) + 모양 값(코너 R · 지름 · 절개 가로x세로 [tr|tl|br|bl] · 폭). 최소화와도 조합.
- 콘솔: `board shapes` · `board shape <kind> [가로 [세로]] [--corner R] [--cut WxH] [--at tr|tl|br|bl] [--pts "x,y …"] [--anchor center]` · `board cutout circle <d> --at x,y` · `board cutout rect WxH --at x,y [--corner R]` · `board cutout clear` (되돌리기 지원). 문장: "보드를 원형 60mm로", "L자로 100x60 절개 40x25 오른쪽 위", "육각형 보드 50mm", "라운드 모서리 R3". AI 프롬프트에 모양·컷아웃 명령 안내. 상태·보고서·요약 시트에 모양 표시, 스냅샷에 shape/cutouts 저장.

## 블록별 부품 후보 — 제조사별로 고르기 (v1.41.0)

- `products.js` `PARTS`: 템플릿 블록마다 **제조사가 다른 후보 3–5개** `[MPN, 제조사, 한 줄 특징]` — 안전 PMIC(TLF35584·TPS65381A-Q1·FS2600·L9396), 락스텝 MCU(TC364·S32K344·SPC58·RH850/U2A·TMS570), CAN-FD(TJA1443·TLE9251·TCAN1043·MCP2542FD·ATA6563), 3상 게이트 드라이버(TLE9180·L9908·DRV8353·GD3000·A4919), 40 V MOSFET, 션트 앰프/전류 센서, 역접속 보호, HSD/LSD/LIN, 절연 AFE·ΔΣ·전압 앰프, 절연 게이트 드라이버, 파워 모듈, RDC, 각도·토크 센서. `candidates(prof,id)`로 조회(AI 프로필은 `parts` 객체 {mpn,mfr,note,grade}를 같은 형식으로 검증). 요약 출력에 "후보: …" 표시.
- 1단계 흐름: 블록 Q&A 뒤 **부품 선정 Q&A** — 후보가 있는 블록마다 `[블록] 부품을 고르세요`(선택지: 후보 · 라이브러리 기본 유지 · 나머지 모두 1순위). 건너뛰면 1순위.
- `npSetPart`: 블록에 `part{mpn,mfr,note}` 기록 + 기능 줄 "부품: MPN (제조사)". 블록이 교체 가능한 단일 IC(can·bldc·dcmotor·hs_switch·vmon·uart·i2c·flash·led·button, 또는 구현 없음)이고 핀을 알면(라이브러리, AI 모드면 Claude 추정) `impl <id> part <MPN>`으로 회로 구현까지 교체; 핀을 못 얻으면 구현을 되돌리고 기록만. 전원/SBC/MCU처럼 복합 블록은 기록만(2단계 `add part`로 교체 가능). `map`에 "· 부품 MPN" 표시.
- 콘솔 `parts` (후보 목록) · `parts <블록>` · `parts <블록> <번호|MPN>`.

## 제품 프로필 — 표준 블록 먼저, 블록별 Q&A (v1.40.0)

- `src/core/products.js` (`PRODUCTS`): 제품(차량용 ECU)마다 **표준 구성**을 프로필로 둠 — `defaults`(표준 요구사항 문장), `req`(규칙 엔진용 키워드), `blocks`(id·group·label·feats·impl·parts·why), `links`, `questions`(블록에 매인 질문; 선택지마다 `effect`: feats/add/links/remove/impl/dup/asil/req). `apply(prof,answers,name)`가 HWARCH 아키텍처를 결정론적으로 만들고 답변 효과를 반영(자유 입력은 해당 블록 feats에 "요구: …"로 기록), `req`에 ASIL 충돌을 정리한 요구 키워드 반환.
- 내장 템플릿: **EPS**(KL30/KL15, Safety PMIC/SBC, 락스텝 MCU, CAN-FD, 게이트 드라이버, 3상 인버터, 페이즈 컷, 상전류·토크·각도 센서 IF; 질문: 타입/상전류, 토크센서 IF, 위치센서, 리던던시(2채널 복제), 추가 통신), **BMS**(절연 AFE 체인, 팩 전류, HV/절연 감시, 컨택터·프리차지; 질문: 팩 전압/셀 수, 전류 방식, ASIL, 밸런싱), **BCM**(SBC, HSD 어레이, LSD/릴레이, 스위치 입력, LIN; 질문: 채널 수, LIN 수, 모터 구동, ASIL), **트랙션 인버터**(절연 게이트 전원·드라이버, 파워 모듈, 리졸버, HV 측정; 질문: 전압/소자, 위치 센서, ASIL).
- AI 모드: `PRODUCTS.aiPrompt(req)`로 Claude가 **어떤 제품이든** 같은 형태의 프로필(블록 8–16개·질문 3–6개·효과)을 만들고(`fromAi`로 검증), 못 알아보면 `{product:null}` → 내장 템플릿 → 기존 일반 질문 흐름. 규칙 모드는 템플릿 정규식으로 감지.
- `newui.npAnalyze`: 프로필이 있으면 요약(제품·표준 요구·필요 블록 목록) 출력 → 요구사항에 이미 적힌 질문(`re`)은 건너뛰고 블록별 질문만 copAsk(`[블록명] 질문`) → `apply` → 요구사항 "보강: 제품 … · 키워드" → 기존 ASIL 메커니즘 제안으로 이어짐. 요구사항에 "템플릿 없이/직접 구성"이 있으면 프로필을 쓰지 않음. 빠른 시작 칩 EPS ECU · BMS 추가.

## GitHub Copilot CLI 연동 (v1.39.0)

- `scripts/serve.mjs --copilot` (`npm run serve:copilot`, 또는 `AI_BACKEND=copilot`): `POST /v1/messages`(페이지가 쓰는 Anthropic Messages 형식)를 **GitHub Copilot SDK**(`@github/copilot-sdk`, Copilot CLI 런타임 내장)로 처리. 요청의 `tools`를 `defineTool`로 세션에 등록하고, Copilot이 도구를 부르면 핸들러가 대기 → 페이지에 `stop_reason:"tool_use"` + `copilot_run` ID로 응답 → 페이지가 명령을 실행해 `tool_result`를 같은 `copilot_run`으로 보내면 핸들러를 풀어 다음 응답(또 도구 호출 또는 최종 답)을 돌려줌. 세션은 `availableTools`를 앱 도구로 제한하고 시스템 메시지로 파일·셸 금지. 인증: 저장된 Copilot/gh 로그인 또는 `COPILOT_GITHUB_TOKEN`/`GH_TOKEN`; 미로그인은 401 + 안내. 모델: `COPILOT_MODEL` > 요청 모델(Anthropic ID 형식이면 무시) > Copilot 기본. `GET /v1/backend`로 백엔드 알림.
- `localai.js`: 응답의 `copilot_run`을 다음 라운드에 실어 보냄, `laiBackend()`로 백엔드 조회 → 머리 "AI 대기 · GitHub Copilot", 연결 확인에 백엔드 표시. Anthropic 전달 때는 `copilot_run` 제거.
- `package.json`: `optionalDependencies` `@github/copilot-sdk`, `serve:copilot` 스크립트, package-lock 추가.

## 부품 지정은 교체 · 로컬 AI 웹 검색으로 데이터시트 (v1.38.1)

- `impl <ID> part <MPN>`: 블록에 이미 `part`가 있으면 그 부품을, 없으면 주 라이브러리 구현(bldc·can·mcu … LDO/벅/캡/TVS/LED 제외)을 **교체**(메시지 "(bldc → A4911; 둘 다 두려면 --add)"). `--add`로 추가. `map`/응답에 `part <MPN>` 표시.
- `remove <MPN>`: 부품 번호로 구현 삭제(블록 ID·종류보다 먼저 매칭), HW 블록은 남김(`--block`이면 블록도 삭제). 삭제 후 블록 ID 재부여 문제 회피.
- 로컬 AI(Messages API)에서는 부품 조회(`impl … part`, `add part`, `replace`, 라이브러리 "Claude 추정") 때 Anthropic **웹 검색 도구**(`web_search_20250305`, 최대 5회)를 붙여 Claude가 제조사 데이터시트를 찾아 핀 배열을 읽고 `pdf`·`conf`를 채움(레코드 note "웹 검색 · URL"). 설정 "웹 검색" 체크로 끔. claude.ai 아티팩트의 `sample`에는 웹 접근이 없어 기억으로 추정.
- 시스템 프롬프트: 부품 지정은 교체이므로 먼저 remove 하지 말 것.

## 로컬 AI — claude.ai 밖에서 Messages API (v1.38.0)

- `src/app/localai.js`: `window.claude`가 없으면(파일·다른 서버) `[Claude 허용]`이 **로컬 AI 설정**을 엶. 설정(`pcbv.localai`): 직접(API 키 + `anthropic-dangerous-direct-browser-access`) 또는 프록시 URL, 등급별 모델(`claude-haiku-5-5` / `claude-sonnet-5-5` / `claude-opus-5-5`) 또는 고정 모델. `laiBuild()`가 sample 호환 함수 생성: `sample(prompt,{tools,signal,modelTier,onText})` — tool_use 루프(최대 40라운드, execute → tool_result), `sample.json` — 코드펜스/중괄호 추출 후 JSON 파싱, `limits()`. 오류 코드는 기존 처리와 맞춤(401/403 → `not_granted`, 429 → `rate_limited`, 중단 → `cancelled`).
- `pcbcli.cliAiProbe`: `window.claude` 없고 설정이 있으면 `CLI.sample=laiBuild()`; 머리 표시 "AI 대기 · 로컬 API".
- `scripts/serve.mjs` (`npm run serve`): dist/ 정적 서빙 + `POST /v1/messages`를 api.anthropic.com으로 전달(브라우저가 키를 안 보내면 `ANTHROPIC_API_KEY` 사용), CORS 허용. 기본 포트 8787.
- 매뉴얼 "claude.ai 밖에서 AI 쓰기" 절.

## Claude 허용 버튼 (v1.37.4)

- `aimode.js`: AI 모드인데 `claude.use('sample')`이 null이면 도우미 머리에 **[Claude 허용]** 버튼 표시. 플랫폼 내장 `permissions` 기능으로 `state('sample')` → `prompt`면 `request(['sample'])`(허용 대화상자 1회), `denied`면 `manage()`(권한 설정 창, 클릭 시에만), `unavailable`이면 안내(아티팩트 페이지·로그인 필요, 내려받은 파일에서는 불가). 허용 뒤 `cliAiProbe`를 다시 돌려 "AI 대기"로 전환.
- 매뉴얼 "Claude 사용 허용" 절 추가.

## 수량 — 모터 2개 → 드라이버 2개 (v1.37.3)

- `hwarch.archFrom`: 요구사항의 "BLDC 모터 2개/2대/듀얼"을 읽어 드라이버 블록을 N개(`drv`, `drv2` … 라벨 "#n") 만들고 MCU 제어·전원·커넥터 링크를 각각 연결.
- `newui`: `dup <블록ID|회로블록>` — 기존 블록을 구현·연결까지 복제(라벨 #n). 규칙 "BLDC motor는 2개라서 드라이버가 2개 필요함" → 부족한 수만큼 `dup bldc`; `npIsChange`에 필요·개라서; NP_SYS에 수량은 dup으로.

## 1단계 콘솔 무응답 수정 (v1.37.2)

- 원인: `npExec`가 `NP.busy=true`로 둔 채 `npAnalyze`를 부르는데 `npAnalyze`는 `if(NP.busy)return`으로 **조용히 종료** → 규칙에 안 걸리는 문장은 아무 출력이 없었음. `npAnalyze(req,inner)`로 내부 호출 허용.
- AI 모드인데 Claude를 쓸 수 없으면(권한·한도) 한 번 안내(`aimUnavailableNote`)하고 규칙으로 대체. 규칙 추가: "ASIL-C로 대응" → `safety level C` + `safety apply all`, "BLDC 모터 2개 구동" → 부족한 수만큼 `add bldc`; `npIsChange`에 하도록·되도록·대응·적용.

## 블록의 부품 번호 → 회로 구현 (v1.37.1)

- 원인: 부품 구성도·2단계 회로는 `impl`로만 만들어지는데 Claude가 블록 라벨/기능에 부품 번호를 글자로만 적음.
- `newproj.LIB.part`(`--mpn`, `--pins`, `--vcc`): `NEWPROJ.partLookup`(앱이 `plFind`로 덮어씀, 기본은 내장 DB + 알려진 핀 배열) 레코드로 `ctx.part` 생성 — 전원/접지 자동, SPI/I²C/UART/IRQ/RESET·EN 핀은 `ctx.sig`로 MCU 배정(넷 `<MPN8><블록번호>_<핀>`), 풋프린트는 `FPGEN.ensure`, 100 nF 디커플링; 핀 정보 없으면 경고. `ctx.railNear(v)`, `ctx.warn`.
- `newui`: `impl <ID> part <MPN> [--pins …]`(AI 모드면 라이브러리에 없을 때 Claude 추정), `bind` 명령·`npBindParts`(블록 라벨/기능의 부품 번호 토큰 → impl part, AI 생성 뒤 자동 실행), NP_SYS에 "부품을 고르면 impl part로 묶기" 안내.

## 아무 부품이나 추가 — add part (v1.37)

- `schcli.scAddPart(part,o)`: 라이브러리 레코드(핀 배열)로 `SCH.boxSym` 심볼을 만들어 현재 쪽 빈 자리에 놓고, `--pins 핀=넷`(이름/번호) 지정 연결 + 전원·접지 핀 자동 연결(`scRailFor`: GND 넷, VCC는 ≤3.6 V 중 가장 높은 레일, VIN/VBAT는 가장 높은 레일), 나머지 열림. 심볼에 `mpn/desc` 보관 → `apply`(`seAddBoardPart`)가 mpn·설명을 보드 부품에 넘기고 미등록 풋프린트는 `FPGEN.ensure`로 생성. 참조 접두는 분류(커넥터 J · FET Q · 다이오드 D · 기타 U).
- `add part <MPN|설명> [--pins …] [--ref] [--near] [--page] [--noauto]`: `plFind/plSearch` → 핀 없으면 `pinoutFor` → 없으면 `plAskClaude`(AI 모드 에이전트가 호출해도 동작). AI 시스템 프롬프트에 "다른 부품은 add part로 — 추가 못 한다고 하지 말 것".
- `partui.plAddIntent/plAddFlow`: "CC2420 추가해줘" 문장 가로채기(참조·수동 부품 제외), 라이브러리 → Claude 추정/API/파일 질문 → 부품 카드 → 연결 방식 질문(전원·접지 자동 / 연결 없이 / "핀=넷" 직접 입력) → 추가. 회로·PCB 콘솔 모두.

## AI 모드 기본값 (v1.36.3)

- `AIM.mode` 기본값 `ai`(저장된 설정에 버전 표식 `v:2`가 없으면 AI로 재설정), 실행 방식 토글은 AI · 결정론 순. 시작 시 Claude 사용 가능 여부를 확인하고(`cliAiProbe`) 쓸 수 없으면 각 콘솔이 규칙으로 대체. 모든 콘솔(1 시스템 · 2 회로 · 3 PCB · 4 기구)은 AI 모드에서 문장을 먼저 Claude에게 보내고, 규칙 해석은 Claude가 없거나 결정론을 고른 경우에만 씁니다.

## 1단계 부품 구성 변경 요청 수정 (v1.36.2)

- 원인: 다이어그램이 있는 상태에서 "LDO를 벅으로 바꿔줘" 같은 변경 문장이 규칙 해석에 걸리지 않으면 **요구사항에 덧붙여 다시 분석**(npAnalyze)되어 아무것도 바뀌지 않았고, AI 모드에서도 "보드/모듈" 같은 단어가 있으면 재분석으로 빠졌음. 또 `add/set/remove`로 회로 계획만 바꾸면(`planManual`) 이후 `impl`·`safety apply`의 `archToPlan()`이 무시되어 부품 구성도에 반영되지 않았음.
- 수정: `npIsChange`(바꿔·교체·추가·빼·n개로 …)면 재분석하지 않음 — AI 모드는 `npAI`, 결정론은 `npNL2` 규칙("A를 B로", "LED 3개로", "CAN 빼줘", "버튼 추가", "MCU를 TC364로", "입력 24V로"), 못 알아들으면 예시와 함께 안내. `impl --swap <기존>`(파라미터 승계, 첫 일치 항목만 교체). `add/set/remove/mcu`는 아키텍처가 있으면 HW 블록·impl을 함께 고치고 `archToPlan(true)`로 동기화(`npArchImpl`), `safety apply`도 강제 동기화. AI 프롬프트에 "작은 변경은 impl/add/set/remove로, 전체 재생성 금지" 안내.

## HW·SW 안전 메커니즘 추천 (v1.36.1)

- `safety.MECH`에 HW 메커니즘별 `needs`(그 부품이 DC를 내기 위해 필요한 SW), `SW_MECH` 11종(최소 등급·설명·DC), `swMechanisms(A)`(A.safety.sw / MCU 블록 `SW:` 기능 줄로 존재 판정), `hwNeeds(A)`. `apply`는 SW 항목을 ctrl 블록 feats에 `SW: …`로 기록하고 `A.safety.sw`에 저장(`safety apply sw`); `hasMech`는 SW 줄을 무시. `archText` HW/SW/필요한 SW 구분, `fmeda`는 기록된 SW 메커니즘의 DC를 반영.
- `hwarch.svg`: SW 줄은 "⚑ SW 안전 메커니즘 n개" 한 줄로 요약(`bh` 높이 보정). `newui`: 추가 카드 "HW + SW 모두 / HW만 / SW만", `safety sw` 명령. 보고서: HW 표에 "필요한 SW" 열, SW 메커니즘 표.

## 등급 부품 자동 적용 · 점검 (v1.36)

- `partlib`: 레코드 필드 `grade`(`gradeOf` 정규화: Q100-0~3 · Q101 · Q200 · industrial · commercial, MPN 접미 -Q1/Q 시리즈 추정) · `temp` · `asil` · `fitv`; CSV 열 Grade/Temp/ASIL/FIT, Claude 추정 프롬프트·Mouser/Nexar 속성 파싱에 반영. `AUTO_PARTS`(차량용 내장 레코드: TPS3823-Q1 · TLV1117LV-Q1 · TPS54331-Q1 · NVTR4502N · DMP2035UQ · NRVB140SF · SMAJ15A-Q · GCM 커패시터), `AUTO_ALT`(상용 → 핀 호환 대체), `AUTO_HINT`(핀 호환 없음 안내), `autoAlt`, `requiredGrade(level)`, `gradeOk(rec,kind,level)`.
- `parts.js` 내장 DB에 grade/temp/asil/fit 필드(TC364 ASIL D · TLE9251 Q100 · STM32F042 산업용 등).
- `newproj.build`: `plan.asil`(hwarch.toPlan이 A.safety.level에서 복사)이 A 이상이면 `autoAlt` 핀 호환 대체를 자동 적용하고 경고 메시지에 요약; 핀 호환 없는 IC는 힌트 경고.
- `safety.parts/partsText`: 안전 관련 부품의 등급 판정·대체품·힌트, `fmeda`는 레코드 FIT 우선(`fitSrc`)과 등급 열. `schcli`/`pcbcli`: `safety parts [--apply]`(PARTLIB.plan 번호 매핑으로 `plApply` 일괄), `safety check`에 부품 요약 포함. 보고서 "등급 부품" 표, Excel 시트, 지표 타일 "등급 미달 n", 라이브러리/카드 등급 배지, `revSig`에 안전 등급.

## 기능 안전 — ASIL 등급별 설계 (v1.35)

- `src/core/safety.js`: `LEVELS/parseLevel/TARGETS`, `MECH`(등급별 권장 메커니즘: 인식 키워드 · 추가 블록 · 회로 impl · DC), `mechanisms(A)`, `boundaries(A)`(FFI), `apply(A,HWARCH,ids)`(블록·세이프 스테이트 링크 추가), `archText`, `circuitChecks(B,{level,arch})`(supervisor·wdt·wdt_qa·revpol·tvs·drv_fault·drv_en·isense·cutoff2·can_tx·sensor_red·conn_adj·clk), `fmeda`(부품 등급 FIT, 클래스별 DC, SPFM/LFM/PMHF, 목표 판정), `fmedaAoa`, `circuitText`.
- `hwarch`: `A.safety{level,goals}`, `b.asil`, 링크 종류 `safe`(빨강), 블록 ASIL 배지·테두리, FFI 라벨, 범례, `text()`에 안전 요약; 규칙 해석의 Watchdog 블록은 `supervisor` 구현·`safe` 링크.
- `newproj`: 회로 블록 `supervisor`(TPS3823 SOT-23-5: nRESET/PORST + WDI gpio_out), `hs_switch`(AO3401 하이사이드 + AO3400 레벨시프트 + SAFE_EN), `ctx.mcu()/railV()`; `pcb-core` FP `SOT-23-5`.
- `newui`: `safety [status|level|goal|block|apply|ffi]`, 요구사항의 ASIL 자동 적용 + 빠진 메커니즘 질문 카드, 블록 패널 ASIL 선택, 질문 카드 환경 항목에 ASIL A~D, NP_SYS 안내. `schcli/pcbcli`: `safety [check|fmeda|level]`(조회, `analyze safety`), AI 프롬프트 안내. `exportui`: 보고서 "기능 안전" 절, Excel FMEDA·점검 시트. `nextui`: 기능 안전 타일. `hsis`: `asil`·`sm` 필드와 표 열.

## 회로 해석 명령 analyze (v1.34)

- `src/core/analyze.js`: `powerTree`(SIM.extractCircuit의 REG/LOAD/소스로 레일별 공급원·부하·디커플링·경고), `decap`(IC 전원 핀별 접지 커패시터·거리·심각도), `patterns`(RC/LC/FB-π/분압/풀업·풀다운/션트/LED 전류), `acSweep`(복소 MNA: R·C·L, 비드=0.1 Ω+L(Z@f), 다른 전원 레일 AC 접지, 1 V 소스, 로그 스윕, −3 dB·피크), `dcText`(SIM.dcop 요약). 단위 포맷 `fmt`.
- `schcli.scAnalyze`(회로 콘솔, PCB 콘솔 `analyze`도 같은 함수): power · decap · rc · ac(--from/--to/--fmin/--fmax) · dc · ir(simui `irConfig/irPickNet/runIR`, --net/--total) · si(`runSI`, zmin/zmax·폭·비아·차동 쌍) · thermal/emc(`cliReport`) · all. 읽기 전용이라 질문 모드에서 허용되고, AI 시스템 프롬프트에 "숫자 질문은 analyze 먼저" 규칙. 규칙 해석: "해석/분석/디커플링/전원 트리/동작점/전압 강하" → analyze.

## 회로 콘솔 보강 명령 — 테스트 포인트 · NC 핀 · 직렬 삽입 (v1.33)

- `schedit.LIB`에 `TP`(1핀, `SCH.onePin` 심볼, 풋프린트 `TP-1.5`/`TP-1.0`/`TP-TH`), `TVS`, `Z`(SOD-123), `F` 추가. `kindOf`는 `TP*`를 3D 몸체 없음으로, 실크는 참조만, BOM 참고가·BOM 표에서 제외.
- `schcli`: `scAddOne`(배치 내부용) 분리, `--pins`에 핀 토큰(`U1.12`/`U1.PA3`) 허용(`scNetFor`: 연결된 핀은 그 넷, 빈 핀은 핀 이름의 새 넷 + 핀 연결). 새 명령 `hsis`(HSIS 신호 목록·분류·넷·TP), `tp`(HSIS 신호 넷/지정 넷에 TP 일괄, 중복 건너뜀, `hsisRun` 갱신), `tie`(빈 핀을 R/C/직접으로 넷에), `insert`(핀 넷에 직렬 부품, 핀 쪽 새 넷). 규칙 해석에 "테스트 포인트 추가"·"NC 핀 저항" 추가, AI 명령 한도 12 → 40, 시스템 프롬프트에 벌크 명령·마무리 `apply`/`erc` 안내, 요약(`scBrief`)에 HSIS 신호 목록. 한국어 문장은 첫 단어가 명령어여도 문장으로 처리(`hsis 기준으로 …`).
- `hsis.check`: 신호 넷의 `TP*` 부품을 찾아 `TP`(ok) / `TP_MISSING`(전원·아날로그·통신, info), `it._tp`; HSIS 표에 **TP** 열.

## 아이콘 시안 적용 (v1.32.1)

- 아이콘 제안서(앱 로고 L-04 "Trace A", 설계 단계 S-01~06, 핵심 기능 F-01~08, 지표 띠 M-01~06, 보기·창 V-01~04)를 `iconui.js`의 16-grid 선 아이콘으로 옮겼습니다. 단계 아이콘은 단계 색(파랑·호박·초록·보라), 기능 아이콘은 강조색 하나, 지표 띠 아이콘은 중립색(상태는 타일 테두리·점).
- 로고: 머리글 브랜드 버튼과 파비콘(SVG data URL)을 배선·패드로 그린 "A"로 교체(`LOGO_SVG`, `logoApply`). `icon()`은 `|` 뒤에 채움 경로를 받습니다(층 선택의 가운데 층).

## 부품 교체 · 부품 라이브러리 (v1.32)

- `src/core/partlib.js`: 부품 레코드 `{mpn,mfr,title,cat,pkg,fp,val,pins:[{num,name}],specs,price,pdf,page,src:user|builtin|ai|api,status,conf}`. CSV/Excel 표 가져오기(`parseTable`, 머리글 별칭 한/영), `toCsv`, 내장 `PARTS` 변환, `merge`(user > builtin > ai > api), `find/search`, 핀 역할(`role`: VIN/VOUT/GND/VCC/EN/FB/NC/PG/SDA/SCL/…), `mapPins`(이름 → 역할 → 번호, 같은 넷의 중복 핀은 merged), `plan`(경고·단가 차이), `aiPrompt/fromAi`(Claude JSON 스펙), `PROVIDERS`(mouser · nexar · custom), 알려진 핀 배열 `PINOUTS`(1117 계열·SOT-23-5 LDO·MCP1700·SOT-23 MOSFET·SMA 다이오드·CAN 트랜시버), `pageHTML`(데이터시트 요약).
- `src/core/fpgen.js`: 패키지 이름·핀 수로 풋프린트 생성(0201~2512 · SMA · SOT-23/-5/-6/-8 · SOT-89 · SOT-223 · TO-252/263/220 · SOIC · TSSOP/MSOP · DFN · QFN · QFP · DIP · HDR-NxM), `FPGEN.ensure(PCB,pkg,n)`로 `PCB.FP`에 등록.
- `src/app/partui.js`: `PL` 상태(IndexedDB `aod-parts`, API 설정 localStorage `aod.partapi`), `plIntent`(문장 → {ref,q}), `plReplaceFlow`(copAsk 카드로 진행: 찾기 → 없으면 Claude 추정/API/파일 → 후보 카드 → 핀 대응 → 짝 없는 핀·EN/전원 핀 질문 → 적용), `plApply`(보드 패드·실크·드릴 교체, 회로도 심볼 갱신 또는 `SCH.boxSym`으로 재생성, HSIS `hw` 참조 재매핑, PE 스택에 되돌리기 한 단계), 라이브러리 창 `openPartLib`(가져오기·템플릿·내보내기·승인·API 설정·조회 테스트), 데이터시트 탭 폴백 `plDsPage`.
- 콘솔: `replace <ref> [<MPN|설명>]`, `parts lib`; 회로·PCB·시스템 콘솔 모두 "…로 바꿔줘/교체/대신 써" 문장을 가로채 대화형으로 처리(AI 모드의 에이전트 명령 목록에서는 제외). `copSubmit`은 콘솔 자신의 스택이 안 바뀌면 다른 스택(PCB)의 변화를 변경 요청 카드로 올립니다. 카드 종류 `html` 추가.

## 멀티보드 시스템 — 보드 간 커넥터 연결 (v1.31)

- **시스템 = 보드 여러 장 + 연결(link)**. 머리글의 보드 선택 상자(`#mbSel`)로 보드를 오가고 `파일에서… / 신규 설계… / 예제` 로 보드를 **추가**합니다(첫 화면에서 여는 것은 시스템을 새로 시작). 보드마다 단계·NP·HSIS·모드 상태를 따로 보관(`mbSaveState/mbLoadState`).
- **시스템 연결** 워크스페이스(`setWorkspace('mb')`, 보드 2장 이상이면 탭 표시): 보드 목록(역할·열기·제거), 연결 추가 폼(A/B 보드·커넥터, 케이블/B2B, 매핑, 라벨), 연결별 핀 표(자동 매핑 `number`/`net`, `manual` 드롭다운), 점검 목록, 보드 연결도 SVG, 시스템 넷, 시스템 BOM, 내보내기(SVG·PNG·Excel).
- 코어 `src/core/multiboard.js`: `connectors(B)`(J*/CN*/P*/X* 또는 Connector 풋프린트), `mapPins(A,B,mode)`, `check` — `MISSING · PINCOUNT · NOPINS · UNMAPPED · OPEN · GND_MIX · RAIL · RAIL_SIG · NAME · DIFF · UNLINKED`, `systemNets`(union-find로 보드를 건너는 넷 합집합), `systemBom`(MPN/값/풋프린트로 합산, 보드별 수량), `svg`(연결도), `linksAoa`, `text`.
- 지표 띠 `시스템 연결` 타일(보드·연결 수, 오류·경고 → 탭으로 이동), 설계 보고서 `시스템 보드 연결` 항목, 설계 데이터 Excel에 `시스템 연결·BOM·넷·점검` 시트, 내보내기 창의 `보드 연결도 SVG/PNG`, `시스템 연결·BOM`.
- 리비전 스냅샷에 `mb`(이름·보드·역할·연결)가 들어가며 복원 시 같은 보드가 있으면 되살립니다. `revSig`에 연결 상태가 포함되어 변경 시 자동 리비전이 기록됩니다.

## 차세대 UI — 지표 띠 · 전체 보기 · 변경 요청 · 원장 · 분해 (v1.29)

다섯 시안(무한 캔버스 · 엔지니어링 콕핏 · 대화형 리뷰 스튜디오 · 설계 원장 · 제품 분해 뷰)에서 핵심을 섞어 넣었습니다.

- **지표 띠(콕핏)** — 머리 아래 한 줄: BOM 참고가(이름 붙인 마지막 리비전 대비 증감), 가이드라인 점수·미준수, DRC·미배선·층, HSIS 정상/전체, 최고 Tj(열 해석이 있으면 그 값, 없으면 하우징 추정), 하우징 무게·재질·IP·조건 만족. 상태색(정상·주의·오류)으로 표시되고, 타일을 누르면 그 자리로 갑니다(데이터시트 탭, 가이드라인 점검, DRC 목록, HSIS, 열 해석, 기구). 1단계·신규 설계에서는 시스템 블록·AI 확인 정보를 보여 줍니다. `src/app/nextui.js`의 `nxMetrics()`가 리비전 지문을 키로 캐시합니다.
- **전체 보기(무한 캔버스)** — 머리의 **전체** 버튼. 시스템 다이어그램 → 회로 → PCB → 기구 네 프레임이 "무엇이 무엇을 만들었는지" 화살표(회로 안, 층·전략, 재질·IP)로 이어지고, 프레임마다 그 단계의 그림(다이어그램·회로도 1장·TOP·조립도)과 요약 수치가 들어갑니다. 프레임을 누르면 그 단계로 가고, 아래 AI 바에 적으면 지금 단계 콘솔로 보냅니다. 오른쪽 도킹 패널은 그대로 유지됩니다.
- **변경 요청 카드(리뷰 스튜디오)** — 도우미에서 설계를 바꾼 실행마다 "유지/되돌리기" 대신 **변경 요청** 카드가 붙습니다: 시스템·회로(+추가 −삭제 값변경)·PCB·HSIS·기구·BOM(단가 증감) 영향 칩, 변경 요약, 실행한 명령 목록. **승인 · 리비전 기록**은 `CR-n` 이름으로 리비전을 남기고, **겹쳐 보기**는 마지막 리비전과 현재를 PCB 겹쳐 보기로 엽니다. 영향은 실행 전후 스냅샷을 `REVLOG.compare`로 비교해 셉니다.
- **원장(리비전 기록 창)** — **목록 | 원장** 전환. 가로 리비전(최근 14) × 세로 영역(시스템·계획, 회로, PCB, 기구, HSIS) 표에 직전 대비 바뀐 항목 수, 부품·넷·층, 원인이 들어갑니다. 열을 누르면 B, Shift+클릭은 A로 두고 아래에서 비교합니다. 이름 붙인 리비전은 밑줄로 표시됩니다.
- **기능 아이콘** — 모든 버튼·탭이 기능을 나타내는 한 벌의 선 아이콘(16격자, 1.6 px)을 갖습니다: 단계(블록·회로·보드·상자), 보기(3D 큐브·윗층·아랫층·회로), 파일(불러오기·내보내기·리비전), 도킹 탭(AI·정보·시뮬레이션·데이터시트), 정보·시뮬레이션·HSIS 탭, 2D 조작(화면 맞춤·편집·새 창·SVG/PNG), 기구(커버·zip·도면·BOM), 리비전 창, 변경 요청 카드, 지표 띠. `src/app/iconui.js`의 선택자 표가 정적·동적 버튼에 모두 붙이고(재렌더링 뒤에도 MutationObserver로 다시 붙임), 새 버튼은 표에 한 줄 더하면 됩니다.
- **기존 프로젝트도 단계별로** — 파일·예제로 연 보드(뷰어)에도 단계 표시줄이 보입니다. 1단계는 보드에서 추출한 HW 블록 다이어그램([보드에서 추출]로 편집 가능), 2단계 회로도, 3단계 PCB, 4단계 기구이며, 전체 보기와 지표 띠도 같습니다.
- **분해 보기·부품 띠(제품 뷰)** — 기구 CAD 오른쪽 패널의 **분해** 슬라이더로 커버를 들어 올리고(커버 열기 = 100), 그 아래 **부품(BOM 순)** 띠에서 HSG 품번을 누르면 3D의 해당 요소가 선택됩니다(베이스·커버·O-링 둘레·나사·보스·글랜드·벤트·페데스탈·커넥터 창; Shift로 여러 개). 선택 뒤에는 기존처럼 요청을 적어 AI에게 맡깁니다.

## 기구 BOM · 부품도 (v1.28)

- **기구 BOM** — 하우징을 이루는 부품을 품번별로 정리합니다: HSG-01 베이스 · HSG-02 커버(제작품: 재질·공정·외형·질량 추정·표면 처리·각인), HSG-10 O-링/개스킷(IP 등급별 규격, 분할면 둘레 길이, 홈 치수), HSG-20 커버 체결 나사(규격·길이·수량·체결 토크, 금속은 탭 / 수지는 HSG-21 열 압입 인서트), HSG-22 PCB 고정 나사, HSG-30 케이블 글랜드(크기별 수량·위치), HSG-31 ePTFE 벤트, HSG-40 방열 갭 패드/갭 필러(부품별 크기·두께 또는 도포량 g), HSG-50 방수 커넥터 플랜지 FIPG 실링, 장착 볼트(고객 측, 참고). 참고 단가(USD)는 초기 견적용 추정치입니다.
- **부품도** — HSG-01 베이스와 HSG-02 커버 각각: 평면도(베이스는 안쪽, 커버는 바깥 + 안쪽 요소 점선)에 구멍·형상 ID(B 보스, S 나사, P 페데스탈, T 장착 탭, F 사용자 형상), 단면 A–A(벽·바닥/윗판 두께, 높이, 보스, 방열 핀, O-링 홈), 구멍·형상 표(기준 A = 외곽 모서리에서 X·Y, 크기, 높이·깊이), 벽 개구 표(커넥터 창·글랜드·벤트를 높이로 베이스/커버에 나눔, 부품 높이를 벗어나면 표시), 주기(재질, 공정·빼기 구배, 표면, ISO 2768-m, 모서리 처리, 실링, 질량), 표제란(품번·품명·프로젝트·리비전·날짜). 기존 3면 도면은 **조립도**로 이름을 바꿨습니다.
- **설계 보고서**의 기구 섹션에 하우징 보고 → 기구 BOM → 조립도 → 부품도(베이스·커버) → 재질 비교 → 3D 순서로 들어갑니다. "설계 데이터 전체" Excel에 기구 BOM 시트가 더해집니다.
- 내보내기: 기구 CAD 오른쪽 패널의 **도면·BOM**(zip: 조립도·부품도 SVG+PNG, BOM CSV, SCAD) · **BOM Excel**, 내보내기 창의 부품도 SVG · 기구 BOM · 기구 도면 묶음.

## 리비전 기록 · 비교 (v1.27)

머리의 **리비전** 버튼(마지막 리비전 번호, 저장되지 않은 변경이 있으면 점 표시)으로 엽니다.

- **자동 기록** — 설계를 바꾸면(명령, AI 실행, 직접 편집, 회로 생성, 파일·예제 열기) 2–4초 뒤 리비전 `r1, r2, …`가 쌓입니다. 바뀐 게 없으면 기록하지 않습니다. 리비전마다 시각, 단계(1–4단계/뷰어), 원인(그 사이 실행한 명령), 직전 리비전과의 변경 요약(예: `동박 층 2→4 · 부품 +3 −1 · 넷 2개 · 배치 1개 이동`)이 남습니다. 창의 **자동 기록** 체크로 끕니다.
- **이름 붙인 리비전** — **지금 저장…**에서 이름(A01, EVT1…), 단계(Proto · EVT · DVT · PVT · MP), 메모(ECO 번호, 바뀐 이유)를 붙여 저장하거나, 기존 리비전에 [이름]으로 붙입니다. 이름 붙인 리비전은 정리 대상에서 빠집니다(자동 리비전은 프로젝트당 최근 150개 유지).
- **비교** — 목록에서 A·B를 고릅니다(“현재”도 고를 수 있음). 탭: 요약(크기·층·부품·넷·비아·트랙 길이 등 A/B/변화) · 부품(추가·삭제·값/풋프린트/부품 번호 변경) · 배치(Δx·Δy·회전·면) · 넷(새 넷·없어진 넷·연결 바뀐 넷, 핀별 넷 변경) · **PCB 겹쳐 보기**(층을 골라 같은 동박은 회색, A에만 있는 것은 빨강, B에만 있는 것은 초록, 비아·외곽 포함, 휠 확대·드래그 이동) · 다이어그램·계획(요구사항, HW 블록·연결, 회로 계획 블록) · HSIS(신호 추가·삭제·핀/넷 변경) · 기구(조건, 형상 지정값, 모서리, 추가 형상). **Excel**로 비교 결과를 시트별로 내려받습니다.
- **복원** — 리비전의 [복원]은 지금 상태를 먼저 리비전으로 남긴 뒤 보드·회로 계획·시스템 다이어그램·HSIS·하우징을 그 리비전으로 되돌리고, `rN 복원` 리비전을 남깁니다.
- **저장 위치 · Git** — 기록은 이 브라우저(IndexedDB, gzip)에 프로젝트별로 남아 새로고침해도 유지됩니다. **기록 내보내기**는 전체 이력을 JSON 파일 하나(`<프로젝트>_revisions.json`, `format: aod-revisions`)로 저장하므로 설계 파일과 함께 Git에 커밋할 수 있고, **불러오기**로 다른 PC에서 이어 봅니다(이미 기록이 있으면 뒤에 번호를 이어 붙이고 원래 번호를 `가져옴 rN`으로 표시).
- 설계 보고서와 "설계 데이터 전체" Excel에 리비전 기록 표가 들어갑니다.
- 스냅샷은 `src/core/revlog.js`: 보드는 패드·드릴이 서로 참조하는 객체 그래프라 같은 객체를 한 번만 쓰고 참조로 잇는 인코더로 저장하고, 복원 시 `PCB.finalize`로 넷·인덱스를 다시 만듭니다.

## 새 창의 층별·다이어그램·기구 보기 · 내보내기 (v1.26)

- **새 창(팝아웃) 보기 종류가 늘었습니다.** 칸의 보기 선택에 TOP · 내층(`L2/4 In1.Cu · GND 플레인 …`, 보드의 층 수만큼) · BOTTOM · 3D · 회로도 · **시스템 다이어그램 · 부품 구성도 · 기구 3D · 기구 도면** · HSIS · 시뮬레이션이 있습니다. 모두 메인 창과 연동되어 요구사항 분석, 기구 명령, 보드 변경이 바로 반영됩니다(기구 3D 칸이 있으면 메인에서 기구 CAD를 나가도 하우징이 유지됨).
- **기구 도면** — 하우징의 평면도(커버 위에서) · 정면도(앞 벽 S) · 우측면도(오른쪽 벽 E)를 치수(외형, 분할면 높이, 구멍 위치·높이)와 함께 SVG로 그립니다. PCB 보스·커버 나사·장착 탭·구멍·글랜드·각인·커넥터 창(빨간 표시)·분할면이 들어갑니다. `HOUSING.drawingSVG(R, name)`.
- **그림 내보내기(SVG · PNG)** — 머리의 **내보내기** 버튼, 보드 보기 위의 **SVG/PNG** 버튼, 새 창 칸마다의 **SVG/PNG** 버튼. 2D 보드(TOP · 내층 · BOTTOM)와 회로도는 화면을 그리는 캔버스 호출을 그대로 기록해 SVG로 쓰므로(`SvgCtx`) 화면과 똑같은 벡터가 나옵니다(클리핑·텍스트·점선 포함). 3D는 PNG로, 시스템 다이어그램·기구 도면은 SVG/PNG 둘 다. "모든 층 + 회로도 SVG (zip)"도 있습니다.
- **표 내보내기(Excel)** — HSIS 탭 머리의 **Excel** 버튼(지금 탭의 표), 새 창 HSIS·시뮬레이션 칸의 **Excel** 버튼, 내보내기 창의 HSIS 전체(신호 표·핀 맵·추적성·검사·핀 추천·MCAL·테스트 케이스를 시트별로) · BOM(수량·참조·부품 번호·참고 단가) · 부품 배치 · 넷리스트 · **설계 데이터 전체**(요약·BOM·배치·넷·층 구성·HSIS·하우징 형상). SheetJS를 못 불러오면 CSV로 내려받습니다.
- **설계 보고서(HTML → PDF)** — 내보내기 창에서 항목(개요·요구사항, 시스템 다이어그램, 회로·BOM·회로도, PCB 층별·층 구성·배치·넷, 3D, 시뮬레이션 결과, HSIS, 기구(하우징 보고·도면·3D), 설계 도우미 기록)을 골라 **HTML 파일 하나**로 저장하거나 바로 인쇄합니다. 그림(SVG·PNG)과 표가 모두 파일 안에 들어 있고, 맨 위 **[PDF로 저장]** 버튼이나 브라우저 인쇄의 "PDF로 저장"으로 PDF가 됩니다(A4 인쇄 CSS 포함).

## 다층 보드 층별 보기 · 기구 요소 선택 (v1.25)

- **동박 층별 보기** — 4층 이상 보드면 보기 탭(3D · TOP · BOTTOM) 옆에 **층 선택**이 나옵니다(`L2/4 In1.Cu · GND 플레인`처럼 층 번호·이름·역할 표시). 내층을 고르면 그 층의 동박(트랙·플레인)만 위에서 본 모습으로 그리고, 모든 층을 지나는 관통 패드·비아와 드릴을 함께 보여 줍니다. `[` `]` 키로 위·아래 층을 오갑니다. 내층 트랙·존을 눌러 넷을 강조할 수 있습니다.
  - KiCad `.kicad_pcb`의 `In1.Cu … In30.Cu` 트랙·호·채운 존을 이제 읽습니다(예전엔 버렸음). `power` 형식 내층은 플레인으로, 가장 큰 존의 넷을 플레인 넷으로 표시합니다.
  - Gerber 내층(`In1_Cu.gbr`, Protel `.G1`/`.G2`, `.GP1`, X2 `FileFunction,Copper,L2,Inr`)은 **Gerber · 내층 동박** 역할로 읽고 X2 층 번호나 파일 이름 번호 순서대로 In1, In2…에 놓습니다.
  - PCB CLI로 층을 늘린 보드(`board layers 4|6|8`)도 같은 방식으로 각 층을 봅니다.
- **기구 요소 선택 → AI 지시** — 기구 CAD 3D에서 요소를 클릭하거나 형상 트리에서 고릅니다. **Shift/Ctrl+클릭**으로 여러 개를 고르고, 빈 곳을 누르면 선택이 풀립니다. 선택한 요소는 주황색으로 표시되고, 위에 선택 막대(칩 · 요청 입력 · 적용)가 나옵니다.
  - 고를 수 있는 요소: 베이스·커버, 네 벽, 커버 윗면·바닥, 모서리(윗면 둘레·바닥 둘레·세로 모서리), 추가 형상(F1… 구멍·글랜드·사각 구멍·탭·리브·보스·핀·각인), 자동 요소(PCB 보스, 커버 나사, 방열 페데스탈, 커넥터 창, 자동 방열 핀).
  - 요청은 선택 막대나 도우미 입력창 어디에 적어도 선택과 함께 갑니다. **AI 모드**에선 Claude가 선택한 요소의 키·위치·쓸 명령을 받아 그 요소에만 적용합니다("이것", "여기" = 선택). **결정론 모드**는 규칙으로 바꿉니다: "지름 12로" → `edit F1 --d 12`, "위로 3mm" → `edit F2 --dz 3`(실제 높이로 환산), "왼쪽 벽으로 옮겨" → `--side W`, "M4로" → 탭 나사, "R3 둥근모따기" → 선택한 모서리, "삭제" → `del`, 벽을 고르고 "M16 글랜드 2개" → 그 벽에 추가.
  - 새 명령 `edit <F번호> [--d --w --h --u --z --du --dz --side --label --size | --screw --len --n --sides | --x --y | --pos --axis | --text --pitch]`: 이미 있는 형상을 지우지 않고 고칩니다.

## 첫 화면 · 단계 설계 · 디자인 뷰어 (v1.24)

앱을 열면 **첫 화면**이 나옵니다. 머리의 로고 아이콘으로 언제든 돌아올 수 있습니다.

- **신규 설계** — 요구사항부터 시작하는 단계 모드. 단계마다 그 단계에 필요한 것만 보입니다.
  - **1단계 시스템 다이어그램**: 프로젝트 이름과 요구사항을 적고 **블록 다이어그램 만들기**(또는 도우미에 문장을 바로 보내기)를 누르면 AI가 요구사항을 분석합니다. **빠진 필수 정보(입력 전원 · MCU 계열 · 통신 · 구동/센싱 · 환경/안전 등급)는 도우미에 응답형 질문 카드로 물어보고**, 선택지를 누르거나 직접 적어 답하면 요구사항에 `보강: …` 줄로 합쳐진 뒤 시스템 다이어그램을 그립니다(AI 모드에선 Claude가 질문을 고르고, 결정론 모드·AI 실패 시엔 규칙으로 묻습니다). 이 단계엔 PCB 조건 입력이 없고, 도킹 패널도 **설계 도우미** 탭만 있습니다(정보·시뮬레이션 없음).
  - **2단계 회로**: 다이어그램을 **세 가지 회로 안**(저가형 · 표준 · 확장형)으로 풀어 카드로 보여 줍니다. 각 안의 BOM 참고가(데이터시트 DB의 참고 단가 합, 약 1k 수량 추정), 부품 수, 여유 MCU 핀, 레귤레이터 손실, 가격·기능·확장성 점수와 기준 안과의 차이를 비교하고, 위의 **우선순위**(가격 · 균형 · 기능 · 확장성)로 추천이 바뀝니다. 안을 고르면 부품 · 넷리스트 · 회로도가 만들어지고 **회로도만** 보입니다 — 3D/TOP/BOTTOM, 레이어, 보드 요약 등 PCB 관련 화면은 3단계까지 나오지 않습니다. 도킹 패널에는 **데이터시트** 탭이 더해집니다. 도우미 명령: `variants [pick cost|std|ext]`, `generate [cost|std|ext]`.
  - **3단계 PCB** 부터는 기존과 같습니다(PCB 설계 시작 카드 → 배치·배선, 3D/TOP/BOTTOM, 정보·시뮬레이션).
- **기존 프로젝트** — 파일(KiCad · Gerber · 뷰어 JSON)이나 예제를 **디자인 뷰어**로 엽니다. 단계 표시줄 없이 3D/TOP/BOTTOM/회로도, 시뮬레이션, HSIS, PCB 편집을 모두 씁니다.

### 데이터시트 HTML DB

`datasheets/db/<부품번호>.html` — 부품 하나에 페이지 하나로, 실제 데이터시트를 보고 정리한 HTML입니다(형식은 `datasheets/db/README.md`). `<article data-mpn data-mfr data-cat data-price data-status>` 안에 핵심 사양 `<dl>`, 절대 최대 정격 · 권장 동작 조건 · 핀 배치 · 응용 회로 · 패키지 · 설계 메모 절을 둡니다. `npm run build`가 `scripts/dsdb.mjs`로 페이지를 `src/parts/dsdb.js`에 묶어 앱에 넣고 `datasheets/db/index.json`을 만듭니다. `npm run dsdb:init`은 부품 DB(`src/parts/parts.js`)에 있지만 페이지가 없는 부품의 초안(`data-status="stub"`)을 만들어 줍니다. 지금 29페이지는 모두 초안이며, 실제 데이터시트 내용으로 채우고 `done`으로 바꾸면 됩니다. `data-price`가 2단계 회로 안의 가격 비교와 데이터시트 탭의 BOM 참고가에 쓰입니다(없으면 분류별 기본 단가).

## 화면 구성 — AI 코파일럿 분할 (v1.23)

- **왼쪽: 작업 공간** — 단계마다 보드(3D·TOP·BOTTOM·회로도), 시스템 다이어그램, 하우징 CAD, HSIS가 들어갑니다. 1·4단계와 HSIS의 옆 패널은 도우미 패널과 나란히 놓일 때 한 열로 쌓여 캔버스 폭을 지킵니다.
- **오른쪽: 도킹 패널** — **설계 도우미 · 정보 · 시뮬레이션** 탭. 머리의 **도우미** 버튼(또는 패널의 `›`)으로 접고 펴며, 경계선을 끌어 너비를 바꿉니다.
- **설계 도우미** — 단계마다 따로 있던 콘솔(시스템 CLI · 회로도 CLI · 배치·배선 CLI · Text-to-CAD)을 하나의 대화로 합쳤습니다. 입력은 **지금 단계**의 콘솔로 가고(머리의 선택 상자로 단계를 고정할 수 있음), 출력에는 어느 단계에서 나온 것인지 표시됩니다. 사용자의 말은 말풍선, Claude·버튼이 실행한 명령은 명령 칩, 결과는 카드(긴 결과는 접힘)로 나옵니다. 설계를 바꾼 실행 뒤에는 **[유지] / [되돌리기]** 카드가 붙어, 그 실행이 더한 단계만큼 정확히 되돌립니다(그 뒤 다른 변경이 있으면 Ctrl+Z 안내). 빠른 요청 칩은 단계마다 바뀌고, 결정론 모드에선 명령을, AI 모드에선 문장을 보냅니다. `` ` `` 키로 어디서든 입력창으로 갑니다. 결정론/AI, 대화 방식(자동·질문·작업), 모델 등급, 토큰(추정)은 도우미 머리에 있습니다.
- **고정 패널을 새 창으로** — 설계 도우미, 정보·시뮬레이션(도킹 패널의 ↗), 레이어·보드 요약, 1단계 프로젝트/선택 패널, 4단계 조건/형상 트리, HSIS 문서/신호 상세(패널 오른쪽 위 ↗)를 각각 브라우저 새 창으로 뗄 수 있습니다. 패널 자체가 옮겨 가므로 메인 창과 그대로 연동됩니다(보드에서 부품을 고르면 새 창의 정보 패널이 바로 바뀌고, 새 창의 도우미로 보낸 명령이 메인 보드를 바꿈). 새 창을 닫거나 **메인 창으로**를 누르면 원래 자리로 돌아오고, 도우미와 정보 패널이 모두 떨어져 나가면 도킹 패널 자리는 작업 공간이 씁니다. 브라우저가 새 창을 막으면(예: 임베드된 화면) 화면 위에 떠 있는 창으로 열리며, 제목 줄로 옮기고 모서리로 크기를 바꿉니다.

**단계 게이트**: 앞 단계 산출물이 없으면 다음 단계 산출물을 보여 주지 않습니다. 회로가 없으면 2·3·4단계, PCB가 배치되지 않았으면 4단계가 잠깁니다(단계 표시줄에 흐리게 표시). 회로만 만든 보드를 3D/TOP로 열면 배치 대신 PCB 설계 시작 카드가 나옵니다.

HSIS(HW/SW 인터페이스 사양)는 단계와 별도인 보조 도구입니다. 핀 맵은 항상 MCU를 기준으로 그립니다: 핀 기능 데이터가 있거나 MCU로 보이는 부품을 커넥터·메모리보다 먼저 고르고, HSIS 문서가 없는 보드(새 설계·불러온 보드)에는 다른 예제의 HSIS 대신 그 보드의 MCU 핀과 넷으로 HSIS 초안을 만듭니다.

브라우저에서 PCB 설계 파일을 바로 열어 3D와 TOP/BOTTOM 2D로 살펴보고, 간단한 전기·열 시뮬레이션까지 돌려보는 단일 HTML 도구입니다. ASPICE HSIS를 회로도·SW 설정과 대조하는 작업 공간도 들어 있습니다. 파일은 브라우저 안에서만 처리되며 서버로 전송되지 않습니다.

## 사용법

`dist/index.html`을 브라우저로 열고 **파일 불러오기**를 누르거나 파일을 끌어다 놓습니다. 3D 뷰(Three.js), zip 해제(JSZip), 엑셀 읽기(SheetJS)는 CDN에서 불러오므로 인터넷 연결이 필요합니다.

| 입력 | 표시되는 내용 |
|---|---|
| KiCad `.kicad_pcb` (v5–v10) | 동박·채워진 존·실크·외곽선·부품·핀 기능·넷 |
| KiCad `.kicad_sch` (v6 이상) | 회로도와 보드 연동 |
| Gerber RS-274X + Excellon (zip 가능) | 레이어 형상, 드릴. X2 속성이 있으면 넷·부품 |
| Pick-and-Place CSV/.pos | 부품 위치와 3D 바디 |
| BOM CSV | 값, 부품 번호, 설명 |
| IPC-D-356 | Gerber 패드·트랙의 넷 |
| 뷰어 JSON | 데이터 탭의 구조 참고 |

ODB++, IPC-2581, Altium/Eagle 원본 파일은 아직 읽지 못합니다.

## PCB 편집 (부품 배치 · 배선)

TOP/BOTTOM 보기에서 오른쪽 위 **PCB 편집**을 누르면 KiCad Pcbnew와 비슷한 도구로 보드를 고칩니다.

- **부품 배치**: 부품을 마우스로 끌어 옮기고(기준점이 격자에 맞춰짐), 고른 부품은 **방향키**로 격자만큼(Shift는 10배) 움직입니다. BOTTOM 보기에서는 화면 방향 그대로 움직입니다. **R** 회전 90°(Shift+R 반대), **F** 뒤집기(상단 ↔ 하단). 패드·드릴·실크스크린·부품 몸체·3D 모델이 함께 움직입니다. 격자 0.05–2.54 mm.
- **래츠네스트**: 넷마다 동박(트랙·비아·동박면)으로 이어진 묶음을 구하고, 아직 떨어진 묶음을 최소 신장 트리로 잇는 선을 실시간으로 보여 줍니다(끄는 중에도 갱신).
- **배선**: **X**로 시작할 패드·트랙을 누르고, 클릭할 때마다 직선 + 45° 꺾기로 트랙을 놓습니다(`/`로 꺾는 순서 바꾸기). 같은 넷 패드에 닿으면 끝나고, **V**는 비아를 넣고 다른 층으로 바꿉니다. 트랙 폭은 넷 종류별(신호 0.25, 전원 0.5 mm) 또는 직접 선택. **Del**로 트랙·비아 삭제, **Ctrl+Z / Ctrl+Y** 실행 취소·다시 실행.
- **DRC**: 다른 넷 동박 간격(0.15 mm)·단락, 구멍과 동박(0.25 mm), 부품 영역 겹침, 보드 밖·가장자리(0.3 mm)를 검사해 보드 위에 빨간 원으로 표시하고 목록에서 위치로 이동합니다. 예제 네 보드의 기존 단락·간격 문제를 고쳐 모두 DRC 0건입니다.
- **KiCad로 저장**: `.kicad_pcb`(KiCad 7 형식, 패드·넷·트랙·비아·동박면 외곽·실크·외곽선·고정 구멍)와 회로도 `.kicad_sch`, `.kicad_pro`를 zip 하나로 저장합니다. KiCad 7.0.11 `kicad-cli`로 열어 SVG·넷리스트를 뽑아 확인했습니다. 동박면은 외곽만 저장하므로 KiCad에서 채우기(B)를 다시 하세요.

## 보드 크기 · 회로도 기준 자동 배치 · CLI

PCB 편집 도구 막대의 **보드 W × H mm**, **회로도로 리셋·자동 배치**, **도우미**(또는 `` ` `` 키)로 씁니다. 명령은 오른쪽 설계 도우미(3단계 PCB)에 입력합니다. 버튼도 모두 같은 명령을 실행하므로 무엇을 했는지 도우미 대화에 남고, 한 번의 **Ctrl+Z**로 되돌립니다.

- **보드 크기**: 가로·세로·모서리 반지름을 바꿉니다. 왼쪽 아래 기준 또는 가운데 유지(부품·트랙을 함께 옮김). 모서리 근처 장착 구멍은 모서리를 따라가고, 동박면도 새 외곽에 맞춥니다. 사각형이 아닌 외곽은 비율로 늘립니다. 보드 밖으로 나간 부품을 알려 줍니다.
- **회로도로 리셋**: 트랙·비아·동박 영역을 지우고 넷리스트만 보고 처음부터 배치합니다. GND 동박면이 없으면 하단에 깝니다. 부품 역할(커넥터, MCU, 드라이버, 레귤레이터, 디커플링·벌크 캡, 크리스털, 발열·노이즈원·민감 부품)을 패키지·값·핀 기능·넷으로 판정한 뒤, 위치·90° 회전(옵션으로 하단 배치)을 담금질(simulated annealing)로 찾고 격자에 맞춰 겹침 없이 정리합니다.
- **배치 전략** (가중치만 다름)
  - `balanced` 균형: 배선 길이 · 디커플링 · 열 · 노이즈를 고르게
  - `thermal` 열 분산: 발열 부품(시뮬레이션 열 해석의 전력 사용)을 서로 멀리, 전해 캡·크리스털·아날로그 부품에서 떨어뜨림. 배선 시 노출 패드에 방열 비아
  - `noise` 노이즈 최소화: 디커플링 캡을 전원 핀 옆에, 스위칭 노드·DC-Link 루프를 짧게, 드라이버·FET를 MCU·크리스털·아날로그에서 멀리. 배선은 스위칭·전원 넷을 먼저, 하단 GND면을 덜 끊도록
  - `compact` 소형화: 배선 길이를 줄이고 가운데로 모음
  - 공통: 커넥터는 보드 가장자리(USB-C처럼 한쪽이 열린 커넥터는 열린 쪽이 가장자리로), 장착 구멍 피함, 넷 이름 라벨은 커넥터를 따라감
- **다층 기판**: `board layers 8`은 표준 스택업 S·GND·S·GND·PWR·S·GND·S(4층 S·GND·PWR·S, 6층 S·GND·S·PWR·GND·S, 10층도 지원)를 만듭니다. 내층 GND/전원 층은 플레인(넷 전면 동박)이 되고, 전원 플레인에는 핀이 가장 많은 로직 레일(+3V3 등, 모터·배터리 레일 제외, `--pwr 넷`으로 지정)이 들어갑니다. 플레인 넷의 기존 배선은 지우고 패드마다 비아로 플레인에 연결하며, 나머지 넷은 F.Cu · 내층 신호층 · B.Cu를 모두 써서 배선합니다(다층은 0.45/0.2 mm 비아 · 0.15 mm 간격). TOP 보기의 **내층 신호** 토글로 내층 트랙을 색으로 겹쳐 보고, 넷 정보에 층별 길이가, KiCad 저장에 In1.Cu…의 층·트랙·플레인 영역이 들어갑니다. `board stack`으로 층 구성과 유전체 두께를 봅니다. 열 해석은 외층 2장 + 써멀 비아 모델로 근사하고, 임피던스 해석의 기준면 거리는 내층 유전체 두께로 잡습니다.
- **보드 크기 최소화**: `board minimize`는 부품이 겹치지 않는 가장 작은 크기를 같은 가로세로 비율에서 촘촘한 쪽부터 찾아 다시 배치합니다(미세 피치 IC 주변에는 팬아웃 통로를 남김). `--route`면 그 크기에서 배선까지 해 보고, 미배선이 남으면 한 단계 큰 크기로 다시 시도해 가장 좋은 결과를 남깁니다(`--tries 3`). `--keep`(또는 `board fit`)은 지금 배치 그대로 외곽만 부품에 맞춥니다. 예: BLDC 컨트롤러 105 × 65 mm → 8층 56 × 35 mm(면적 71% 감소).
- **MCU 핀 재배정** `pinswap [--all] [--apply] [--route]`: 데이터시트 핀 기능이 맞는 핀 중 상대 부품에 가까운 핀을 추천하고, `--apply`면 보드 넷·회로도·HSIS를 함께 바꾸고 바뀐 넷의 배선을 지웁니다(한 번의 Ctrl+Z로 되돌림).
- **자동 배선**: 동박면·플레인 넷의 SMD 패드마다 비아 팬아웃(미세 피치 핀은 신호가 빠져나간 뒤) → 나머지 열린 넷을 격자 A*로 배선(IC 핀 앞 탈출 통로 예약, 미세 피치 핀으로 가는 전원선은 0.25 mm로 좁힘) → 막힌 넷은 근처 넷을 뜯어내고 다시 배선(rip-up & reroute, 결과가 나아질 때만 유지).
- **CLI 명령**: `help` · `status` · `board size 100 60 [--anchor center] [--corner 3]` · `board layers 8 [--pwr +3V3] [--route]` · `board stack` · `board minimize [--route] [--margin 1] [--keep]` · `pinswap [--apply]` · `strategies` · `reset --strategy thermal [--route] [--both]` · `place [--only U1,C3]` · `route [--signal 0.2 --power 0.3 --clear 0.2]` · `unroute` · `auto noise [--tries 3]`(리셋→배치→배선을 여러 시드로 돌려 가장 좋은 결과) · `lock U1` · `move U1 40 30 90` · `rotate` · `flip` · `drc` · `rats` · `report place|thermal|emc` · `undo` · `redo`. ↑↓ 이전 명령, Tab 자동 완성.
- **AI**: 명령이 아닌 문장(예: "열이 고르게 퍼지게 다시 배치하고 배선해줘", "보드를 8층기판으로 변경하고 사이즈를 최소화해줘")은 Claude가 위 명령을 도구로 골라 실행하고 결과 수치를 요약합니다(아티팩트에서 Claude 사용을 허용한 경우, 보는 사람의 사용량). 쓸 수 없으면 규칙으로 해석합니다(크기·층 수·최소화·리셋·전략·배선·리포트 낱말).
- 예제 결과(시드에 따라 다름): AURIX-364·MCU DC 모터는 보통 모든 넷이 배선되고 DRC 0건, BLDC·SENSE-32는 1–3개 넷이 남는 경우가 많아 `auto`가 시드를 바꿔 다시 시도합니다. 남은 넷은 직접 배선하거나 보드를 키우고 다시 실행하세요. 결과는 검토용 초안입니다(차동 쌍·길이 맞춤·임피던스 제어는 하지 않음).

## 새 회로 설계

머리의 **새 설계**로 엽니다. 프로젝트 이름과 요구사항(무엇을 만들지, 입력 전압, 쓸 부품)을 적고 **계획 세우기** → 블록을 고치고 → **회로 생성**하면 회로도·보드가 만들어져 뷰어에 열립니다. 결정론/AI는 다른 콘솔과 같은 스위치를 씁니다.

- **블록 라이브러리**(실제 부품): DC 전원 입력(커넥터 + SS14 역전압 보호 + SMAJ TVS + 벌크) · USB-C(5.1 kΩ CC, D+/D−) · LDO(AMS1117 3.3/5 V) · 벅 컨버터(TPS54331 + 10 µH SRN5040 + SS34 + 피드백·보상) · MCU(STM32F042K6U6 또는 AURIX TC364DP, 전원 핀 디커플링·리셋·부트·SWD/DAP 헤더) · 크리스털(20 MHz + 부하 캡) · CAN(TLE9251V, 스플릿 종단, PESD1CAN) · BLDC(DRV8313, 차지 펌프, VM 벌크, 홀 풀업·필터, 모터·홀 커넥터) · DC 모터(AO3400A, 게이트 R, 플라이백, 0.1 Ω 션트 + RC → ADC) · LED · 버튼 · SPI 플래시(W25Q32) · UART · I²C · 전압 감시
- **결정론 계획**: 요구사항 문장의 낱말(입력 전압, USB, BLDC/DC 모터, CAN, TC364, LED·버튼 개수, 플래시, UART, I²C, 전압 감시)로 블록을 고르고, 필요한 레일(CAN → 5 V, MCU → 3.3 V)을 LDO 단으로 만듭니다. 1단 LDO 손실이 0.7 W를 넘으면 벅 컨버터로 바꿉니다. 배치 전략도 정합니다(모터 → 열 분산, CAN·DC 모터 → 노이즈 최소화).
- **AI 계획**: Claude가 같은 명령(`add`·`set`·`remove`·`mcu`·`board`·`strategy`·`plan`)으로 블록을 고르고 경고(레일 없음, LDO 손실, 핀 부족)를 보며 고칩니다. 요구사항에 "생성"을 넣었을 때만 `generate`까지 실행합니다. 라이브러리에 없는 부품은 생성 후 회로도 CLI의 `add`로 더하라고 알려 줍니다.
- **MCU 핀 배정**: 블록이 요청한 역할(PWM·ADC·CAN·SPI·UART·I²C·USB·인터럽트·GPIO)을 MCU 핀 기능 DB로 배정합니다. 같은 주변장치(CAN TX/RX, SPI 3선, BLDC PWM 3개는 같은 타이머)로 묶고, SWD·크리스털·부트 핀은 비워 둡니다.
- **생성**(2단계): 부품 · 넷리스트 · 회로도를 만들고 회로 가이드라인 점검 결과를 표시합니다. 배치·배선은 하지 않습니다. 보드 크기 · 층 수 · 배치 전략 · 자동 배선 여부는 **PCB 조건**(`board 100 60 | auto | min`, `board layers 8`, `board route on|off`, `strategy`)으로 적어 두면 3단계 PCB 시작 카드에 채워집니다. 문장("8층으로, 크기 최소화")도 결정론 모드에서 이 명령으로 바뀝니다.
- **설계 CLI**: `plan` · `auto <요구사항>` · `blocks` · `add led --n 3 --color 빨강` · `set ldo2 vout 5` · `remove can6` · `mcu tc364` · `board 100 60 | auto | min` · `board layers 8` · `strategy noise` · `generate [--pcb]` · `undo`. 블록 카드에서 파라미터를 바로 고칠 수도 있습니다.
- 확인: 생성한 세 프로젝트(STM32 BLDC+CAN, TC364 CAN 노드, USB DC 모터)의 `.kicad_sch`를 KiCad 7 `kicad-cli`로 넷리스트를 뽑아 보드 넷과 비교해 모두 일치했습니다. 이 과정에서 KiCad 저장 시 넷 이름 라벨이 다른 넷의 교차점에 놓여 두 넷이 합쳐지던 문제를 고쳤습니다.

## 실행 방식 (결정론 / AI) · 설계 가이드라인

설계 도우미 머리에서 **결정론 / AI**를 고릅니다. 고른 방식은 모든 단계의 콘솔이 함께 쓰고 브라우저에 기억됩니다.

- **결정론**: 버튼·명령은 내장 알고리즘(담금질 배치, A* 배선, 규칙 점검)으로만 계산합니다. 문장은 낱말 규칙으로 명령으로 바꿉니다. Claude를 부르지 않습니다.
- **AI**: 문장과 빠른 버튼이 목표 문장으로 Claude에게 가고, Claude가 같은 명령을 도구로 골라 실행한 뒤 결과를 요약합니다. 모델 등급(빠름 · Haiku급 / 기본 · Sonnet급 / 고급 · Opus급)을 고릅니다. 명령어를 직접 치면 AI 모드에서도 그 명령만 실행합니다(`guide check`는 AI 검토가 붙음, `--det`로 끔).
- **대화 방식 (AI 모드)**: **자동**(기본) · **질문** · **작업**. 질문(QnA)은 설계를 바꾸지 않고 현재 상태와 조회 명령(`status` · `report` · `drc` · `rats` · `guide check` · `board stack` 등)만으로 답하고, 바꿀 일이 있으면 실행할 명령을 알려 줍니다. 작업(Agent)은 명령을 실행해 설계를 바꿉니다. 자동은 문장을 보고 고릅니다 — "왜 …?", "얼마나 …?", "설명/분석/검토해줘"는 질문, "…해줘/바꿔/추가" 같은 지시는 작업. 결정론 모드에서 질문을 치면 설계를 바꾸지 않고 상태만 보여 줍니다(예전에는 1단계 콘솔에서 질문이 새 아키텍처로 해석될 수 있었음). 모든 콘솔(시스템 다이어그램 · 회로도 · 배치·배선 · CAD)에 같은 스위치가 있습니다.
- **사용량 표시**: AI 실행마다 응답한 모델 등급(플랜 때문에 낮은 등급으로 바뀌면 그 사실), 라운드·명령 수, 입력·출력 토큰, 걸린 시간, 누적 사용량을 로그와 머리에 보여 줍니다. 아티팩트는 실제 토큰·크레딧 값을 받지 못하므로 토큰은 보낸·받은 글자로 **추정**한 값이고, 사용량은 보는 사람의 Claude 플랜 한도에서 차감됩니다.

**설계 가이드라인** (`guide`): PCB 12개 규칙(Datasheet 랜드 패턴·방열 패드·리턴 경로·Hot-loop·켈빈 션트·디커플링·Solid GND·TVS·차동 쌍·대전류 폭·3W·45°)과 회로 7개 규칙(IC 레일별 디커플링·레귤레이터 벌크 캡·크리스털 부하 캡·커넥터 TVS·CAN 종단·리셋 풀업·ERC)을 중요도(1–10)와 P0–P3 우선순위, 프리셋(표준 밸런스 · BLDC/인버터 · 전장 ECU · 고속 신호)으로 점검해 가중 준수율·최우선 미해결 건수·판정(우수/보통/위험)을 냅니다.
- 결정론 판정은 보드·회로도 데이터에서 계산합니다(예: 노출 패드 안 비아 수 대 권장 배열, 캡–전원 핀 거리, EMC Hot-loop 인덕턴스, 기준면 횡단, 커넥터 신호의 TVS, 차동 쌍 길이 차, 전원 트랙 폭, 3W 평행 구간, 직각 꺾임). 데이터로 정할 수 없는 부분(스텐실 개구율, 2단자 션트의 센스 인출 등)은 '수동 확인'으로 남깁니다.
- `guide set <규칙> pass|fail|na --note …`로 사람이나 AI가 판정하고(판정자 표시, `auto`로 되돌림), `guide preset motor`, `guide weight rt_3w 9`, `guide show <규칙>`, `guide check --all`(PCB+회로).
- AI 모드의 점검은 결정론 결과를 Claude가 검토해 근거가 있는 수동 항목만 판정하고, 개선 3가지를 실행할 명령과 함께 제안합니다(요청 없이 보드를 바꾸지 않음). 회로 점검은 빠진 부품을 `add C 100nF --pins +5V,GND --near U4` 같은 명령으로 제시합니다.

## 기구 CAD (보호 하우징 · Text-to-CAD)

상단 작업 공간 전환의 **기구 CAD**에서 보드를 감싸는 하우징을 설계합니다. 왼쪽은 설계 조건과 결과(카드·트레이드오프·경고), 가운데는 3D 보기와 **Text-to-CAD 콘솔**, 오른쪽은 형상 트리·치수·부품별 방열 경로·재질 비교·CAD 내보내기입니다.

**Text-to-CAD 콘솔** (`src/core/text2cad.js`)
- 명령: `set power|ip|vib|ta|tmax|tj|mat|tim <값|auto>` · `set wall|corner|stand|top|gap|split <mm|auto>` · `fillet|chamfer <top|bottom|vertical|all> <mm|off>` · `edit <F번호> --d|--w|--h|--u|--z|--side …` · `hole <면> --d <mm> [--u --z --n --pitch --label]` · `gland <면> [M16|M20|PG9…]` · `vent <면>` · `slot <면> --w --h` · `tabs <2|4|off> [--screw M5]` · `boss <x> <y>|center` · `rib x|y` · `fins <n> [--h]|off|auto` · `label "<글자>"` · `list` · `del <F번호|all>` · `reset` · `undo`/`redo` · `open`/`close` · `export zip|scad|stl` · `check` · `compare`. 면은 left right front back top bottom (W E S N T B), 벽 구멍의 `--u`는 벽 시작점에서의 거리, `--z`는 높이(보드 두께 중간면 = 0)입니다.
- 결정론 모드: 문장을 규칙으로 명령으로 바꿉니다. 예) "알루미늄 다이캐스팅으로 IP67, 진동 6G, 발열 18W" → `set mat adc12 → set ip IP67 → set vib 6 → set power 18`, "오른쪽 벽에 M16 케이블 글랜드 2개, 장착 탭 4개 M5, 커버에 "AURIX ECU" 각인" → `gland E M16 --n 2 → tabs 4 --screw M5 → label "AURIX ECU"`.
- AI 모드: Claude가 같은 명령을 도구로 하나씩 실행하고, 매 명령 뒤에 나오는 무게·온도·원가·경고를 보고 고칩니다. 내보내기는 사용자만 실행합니다. 모델 등급과 토큰(추정)을 표시합니다.
- 외곽 모서리 처리: `fillet`(둥근모따기 R) · `chamfer`(각모따기 C)를 커버 윗면 둘레(top), 바닥 둘레(bottom), 세로 모서리 4곳(vertical), 전부(all)에 줍니다. 문장도 됩니다 — "윗면 모서리 R3 둥근모따기" → `fillet top 3`, "바닥은 C1 모따기" → `chamfer bottom 1`, "네 모서리 라운드 5" → `fillet vertical 5`, 위치 없이 "둥근모따기 R2" → `fillet all 2`. ("모서리 R5"처럼 모따기 낱말이 없으면 예전처럼 세로 모서리 `set corner 5`.) 크기는 면에서 분할면까지 높이로 제한되며, 줄어들면 경고와 함께 실제 적용값(`적용된 모서리: 세로 R8 · 윗면 R4 · 바닥 C1.5`)을 출력합니다. R이 벽 두께보다 크면 안쪽도 같은 중심으로 둥글어집니다. 3D 보기(벽·모서리 조각·둘레 띠)와 SCAD(층별로 줄인 윤곽의 hull)에 모두 반영됩니다.
- 명령마다 결과 한 줄(재질 · 외형 · 무게 · PCB 온도 · 최고 Tj · 원가 · 조건 만족 여부)과 새 경고를 보여 주고, 실행 취소할 수 있습니다.
- 형상 점검: 커넥터 창과 겹침, 분할면을 가로지르는 구멍, 모서리·벽 높이 밖, 커버/바닥 구멍과 방열 페데스탈 겹침, IP54 이상에서 막지 않은 구멍(글랜드·벤트·플러그 필요)을 경고합니다.
- 내보내기: SCAD에 구멍·사각 구멍·글랜드·벤트·장착 탭·리브·각인·모서리 R이 실제 CSG로 들어가고(OpenSCAD 렌더링 확인), 보고서에 Text-to-CAD 명령 기록이 남습니다.
- PCB CLI의 `housing` 명령은 계산·비교만 하고, `housing show`는 기구 CAD 작업 공간을 엽니다.

**하우징 계산** (`src/core/housing.js`)

- 입력: 발열(W, 기본은 보드 부품 손실 합), 방수·방진 등급(IP54/65/67/69K), 진동(Grms), 주변 온도, PCB 한계 온도, 부품 Tj 한계, 재질(자동 또는 지정), 방열 패드(TIM, 자동 또는 지정).
- 후보 재질 6종(PC/ABS, PA66-GF30, SPCC 판금, A6063 압출, ADC12 다이캐스트, AZ91D 마그네슘)을 모두 계산하고, PCB 온도·부품 Tj·IP·진동 조건을 만족하는 것 중 가장 싼 것을 고릅니다.
- 부품별 방열 경로: 노출 패드·탭이 있는 부품은 패드와 주변 구리에 서멀 비아(Ø0.3, 1 mm 피치, 충전·캡핑) → TIM → 베이스 페데스탈, 없는 부품은 패키지 윗면 → TIM → 커버 페데스탈. TIM은 갭 패드 1.5/3.0/6.0 W/m·K와 디스펜싱 갭 필러 4.0 W/m·K 중 Tj 한계(여유 10 °C)를 맞추는 가장 싼 것을 고르고, 공차로 정한 BLT(윗면 0.8 mm, 아래 0.4 mm 이상)와 패드 두께(압축률 반영)를 냅니다. 보드만으로 충분히 식는 부품에는 페데스탈을 두지 않습니다. 방열 패드 넷이 접지가 아니면 절연형 TIM 경고를 냅니다.
- 방수 커넥터 관통부(예: AURIX 예제의 JAE MX23A12NF1): 슈라우드가 벽의 창(슈라우드 + 0.3 mm)을 지나고, 헤더 플랜지가 내벽에 FIPG/실리콘 패킹으로 실링됩니다. 그 쪽 벽은 플랜지 면에 맞춰 놓이고, 하우징 분할면은 창 아래로 내려가 창이 커버 안에 온전히 들어갑니다. 실링 폭, 슈라우드 돌출 길이, 하네스 플러그(MX23A12SF1) 착탈 공간도 확인합니다.
- 결과 카드: 재질·벽 두께, 방열 방식, 방열 패드(TIM) 선정, 커넥터 관통부·실링, 밀봉(가스켓/O-링·FIPG, 통기 벤트), 고정(스크루 보스 개수·규격·피치, PCB 지지점).
- 트레이드오프 막대: 비용, 무게, 열 여유, 진동 안전율. 부품별 방열 경로 표(경로·TIM·BLT·비아 수·K/W·Tj), 후보 비교표와 경고도 표시합니다.
- 진동: Steinberg 식으로 PCB 1차 고유진동수와 처짐을 구하고, 안전율 2 미만이면 가운데 지지점을 추가합니다.
- 3D 보기에 하우징(베이스·커버)을 겹쳐 보여주고 커버를 열 수 있습니다. 커넥터 위치에 개구부가 뚫리고, 방수 커넥터는 창 둘레 실링선과 결합 플러그 외형을 함께 그립니다. 페데스탈과 TIM(분홍)은 베이스·커버에 각각 붙습니다.
- 내보내기(zip): OpenSCAD 모델(.scad, 베이스·커버 페데스탈과 커넥터 창 포함), 베이스·커버 STL(참고용), 보고서(.md), 결과 JSON(부품별 방열 경로·TIM·비아·Tj).
- PCB CLI `housing check|compare|show|hide|open|close|export --p 18 --ip 67 --vib 6 --ta 40 --tmax 85 --tj 125 --mat adc12 --tim auto|pad15|pad30|gel40|pad60|none`. AI 모드에서는 계산 결과를 바탕으로 AI가 검토 의견을 덧붙입니다.

수치는 초기 설계용 근사입니다. 양산 설계 전에는 CFD·FEA와 시험으로 확인해야 합니다.

## 회로도 CLI · AI

2단계(전체 회로도 보기)에서 설계 도우미에 입력하면 회로도 콘솔로 갑니다(회로 편집 도구 막대의 **도우미** 또는 `` ` `` 키). 명령마다 회로도 실행 취소 한 단계이고, 보드는 `apply`(F8과 같음)를 해야 바뀝니다.

- 조회: `status` · `pages` · `page 2` · `parts U` · `pins U4 [--free] [--net +5V]` · `nets CAN` · `net +3V3` · `find C14`
- 편집: `add C 100nF --pins +5V,GND --near U4`(전원·GND 캡은 전원을 위로 세워 놓고, 핀 끝에 짧은 배선과 전원 심볼·넷 라벨을 붙임) · `connect U4.8 CAN_STB`(핀 이름도 됨: `U1.VEXT`) · `disconnect U4.8` · `nc U1.55` · `value R5 47k` · `fp C14 0402` · `rename` · `move` · `rotate` · `mirror` · `delete`
- 검사·반영: `erc` · `diff`(보드와 다른 점) · `apply` · `regen`(보드 넷리스트로 다시 생성) · `export`
- **AI**: "U4 전원 핀마다 100nF 디커플링 캡 달아줘", "CAN_STB에 4.7k 풀업 추가하고 보드에 반영해" 같은 문장은 Claude가 먼저 `pins`·`net`으로 실제 핀 번호와 넷 이름을 확인한 뒤 명령을 실행하고, `erc` 결과까지 요약합니다. `regen`처럼 편집을 버리는 명령은 사용자가 요청했을 때만 실행합니다. Claude를 쓸 수 없으면 ERC·반영·다른 점·상태 같은 낱말만 규칙으로 해석합니다.

## 회로도

보기 전환의 **회로도**로 회로도를 보고, **나란히**를 누르면 회로도와 보드(3D·TOP·BOTTOM)를 함께 봅니다. 한쪽에서 부품이나 넷을 고르면 다른 쪽에서도 같이 강조되고, 그 위치로 이동합니다(크로스 프로빙).

- **KiCad 회로도**: `.kicad_sch`(KiCad 6 이상)를 보드와 함께 불러오거나, 회로도 보기의 **회로도 불러오기**로 열린 보드에 붙입니다. 계층 시트는 시트 탭으로 나뉘고, 심볼 핀을 보드 패드에 맞춰 넷을 연결합니다.
- **자동 생성 회로도**: 회로도 파일이 없으면 보드 넷리스트로 **배선이 그려진** 회로도를 만듭니다.
  - **기능별 페이지**: IC·커넥터를 중심으로 수동 소자를 묶은 블록을 전원 · MCU · 모터 드라이버 · 통신 · 메모리 페이지로 나누고, 신호를 많이 주고받는 블록끼리는 A4 한 장에 들어가는 한 같은 페이지에 모읍니다. 큰 IC(64핀 초과)의 미사용 핀은 별도 "미사용 핀" 페이지에 NC 표시로 모읍니다.
  - **신호 흐름 배치**: 페이지의 중심 블록(MCU 등) 좌우로 연결된 블록을 열로 놓고, 마주 보는 핀 순서를 상대 핀 순서에 맞춰 배선이 꼬이지 않게 합니다. 풀업·직렬 저항·필터 캡은 연결된 핀 옆에 붙이고, 디커플링 캡은 블록 아래 줄에 둡니다.
  - **배선**: 같은 페이지 안의 신호 넷은 1.27 mm 격자 위 직교 배선(A* 미로 라우터)으로 핀과 핀을 잇습니다. 다른 넷과는 직각 교차만 허용하고, T 분기에는 접속점을 찍습니다. 전원 페이지에서는 레귤레이터 입·출력 레일도 배선으로 잇습니다.
  - **전원·접지**: IC 전원 핀은 위, 접지 핀은 아래에 두고 같은 레일 핀을 짧은 선으로 묶어 전원/접지 심볼 하나로 표시합니다.
  - **페이지 간 연결**: 다른 페이지로 이어지는 넷은 글로벌 라벨과 상대 페이지 번호 `[2]`로, 한 핀에만 붙은 넷은 넷 이름 라벨로 표시합니다.
- **회로 편집**: 회로도 보기의 **회로 편집**을 누르면 KiCad Eeschema와 같은 도구·단축키로 회로도를 고칩니다. 자동 생성 회로도와 불러온 `.kicad_sch` 모두 편집할 수 있고, 편집한 회로도는 보드와 함께 유지됩니다.
  - 도구: 선택(Esc) · 이동 M(연결 끊김) · 끌기 G(연결 유지) · 배선 W(`/`로 꺾는 방향, 핀·배선에 닿으면 끝) · 넷 라벨 L · 글로벌 라벨 Ctrl+L · 전원 심볼 P · 부품 추가 A(R·C·전해 C·L·FB·D·LED, 또는 회로도에 없는 보드 부품) · NC Q · 삭제 Del. 동작: 회전 R · 좌우 반전 X · 상하 반전 Y · 속성 E(참조·값·풋프린트) · 실행 취소 Ctrl+Z · 다시 실행 Ctrl+Y. 마우스로 부품을 끌면 G와 같이 배선이 따라옵니다.
  - 1.27 mm 격자에 맞추고, 끌기·회전·반전 때 핀에 붙은 배선은 다른 넷의 배선·핀·라벨에 닿지 않는 경로(한 번 또는 두 번 꺾기)로 다시 잇고, 핀 위의 전원 심볼·라벨·NC는 함께 옮깁니다. T 분기에는 접속점이 자동으로 찍힙니다.
  - **ERC**: 연결되지 않은 핀, 끝이 떠 있는 배선, 핀이 없는 라벨을 표시합니다.
  - **보드에 반영 (F8)**: Eeschema의 *Update PCB from Schematic*처럼 회로도 연결로 넷리스트를 만들어(라벨·전원 이름 → 보드의 기존 넷 이름 → `Net-(REF-PadN)`) 바뀐 핀 넷·값·새 부품을 목록으로 보여 주고 적용합니다. 새 부품은 풋프린트로 만들어 보드의 빈 자리(부품·구멍·다른 넷 동박이 없는 곳)에 놓고, 트랙·비아는 그대로 둡니다.
  - **.kicad_sch 저장**: KiCad 7 형식(버전 20230121, KiCad 7–10에서 열림)으로 저장합니다. 여러 페이지는 루트 시트 + 하위 시트 묶음(zip)이고, 큰 IC의 미사용 핀 페이지는 같은 부품의 다른 유닛, 배선만으로 이어진 넷에는 보드 넷 이름 라벨을 붙여 넷 이름을 유지합니다. 예제 세 보드는 KiCad 7.0.11 `kicad-cli`로 넷리스트를 뽑아 보드 넷과 핀 단위로 같은 것을 확인했습니다.
- HSIS 신호 상세에서 **회로도** 버튼을 누르면 해당 넷을 강조한 회로도로 이동합니다.

## 창 나누기와 새 창

- **크기 조절**: 왼쪽·오른쪽 패널 경계, 회로도와 보드 사이 경계, HSIS 패널 경계를 마우스로 끌어 크기를 바꿉니다. 경계를 더블클릭하면 기본값으로 돌아가고, 키보드 화살표(Shift로 크게)로도 조절할 수 있습니다. 크기는 브라우저에 저장됩니다.
- **새 창 (여러 보기 배치)**: 헤더의 **새 창** 버튼을 누르면 레이아웃 고르개가 열립니다.
  - 자주 쓰는 배치 **1×1 · 1×2 · 1×4 · 2×2** 버튼, 또는 표 삽입처럼 마우스를 올려 **최대 2행 × 4열**까지 칸 수를 고릅니다(방향키로도 이동).
  - 칸마다 **TOP · BOTTOM · 3D · 회로도**, 그리고 **HSIS 신호 표 · 핀 맵 · 추적성 · 검사 결과 · 신호 상세** 중 원하는 보기를 지정하고 **새 창 열기**를 누릅니다. 마지막 선택은 배치별로 기억됩니다.
  - **시뮬레이션 칸**(전압 강하 · 신호 무결성 · 열 분포 · 회로 동작)은 원래 창의 시뮬레이션 패널과 같은 설정·결과를 공유합니다. 칸에서 바로 계산을 실행할 수 있고, 기판 조건(동박 두께·유전체 등)은 원래 창 패널에서 바꿉니다.
  - TOP·BOTTOM 칸 머리의 **겹치기** 목록으로 시뮬레이션 결과를 보드 위에 겹칩니다. **자동**이면 같은 창의 첫 시뮬레이션 칸 결과(없으면 원래 창 시뮬레이션 패널의 탭)를 따르고, 범례와 마우스 값 표시가 칸 안에 나옵니다. 3D 칸의 겹치기는 원래 창 설정을 따릅니다.
  - HSIS 칸에서 신호(표 행, 핀 맵의 핀, 검사·추적성 칩)를 고르면 그 신호의 넷이 같은 창의 보드·회로도 칸과 원래 창에서 강조되고, 신호 상세 칸이 함께 바뀝니다. 반대로 보드·회로도에서 넷을 고르면 HSIS 신호 표에서 해당 행이 표시됩니다. HSIS 작업 공간의 필터와 선택도 새 창 HSIS 칸에 그대로 반영됩니다.
  - 새 창 안에서도 상단의 레이아웃 버튼으로 배치를 바꾸고, 칸 머리의 목록으로 보기를 바꿀 수 있습니다. 칸 사이 경계선을 끌면 행·열 크기가 바뀌고(더블클릭하면 균등), **모두 맞춤**으로 모든 칸을 다시 맞춥니다.
  - 3D 칸은 칸마다 카메라가 따로 있어 회전·이동·확대를 독립적으로 할 수 있고, 등각·위·아래 버튼을 제공합니다.
  - 어느 칸에서 부품·넷을 클릭해도 원래 창과 다른 모든 칸에 선택과 강조가 실시간으로 연동됩니다.
  - 보드 위 **새 창** 버튼과 회로도의 **새 창** 버튼은 현재 보기 한 칸(1×1)짜리 창을 바로 엽니다. 브라우저가 팝업을 막으면 화면 안에 떠 있는 창으로 열리며, 제목 줄로 옮기고 모서리로 크기를 조절합니다.

## 시뮬레이션

오른쪽 패널의 **시뮬레이션** 탭에서 실행합니다. 설계 초기 검토용 근사 계산입니다.

- **전원 경로**: 트랙·비아 저항망을 풀어 부하 핀 전압 강하, 배선 손실, IPC-2221 트랙 온도 상승을 계산합니다.
- **신호**: Hammerstad 마이크로스트립 식으로 특성 임피던스와 지연, 차동쌍 길이 차·스큐·차동 임피던스를 구합니다.
- **열**: 보드를 얇은 판으로 보고 FR-4·동박 면방향 전도와 양면 대류로 정상 상태 온도 분포를 풉니다.
- **EMC**: 레이아웃 기생 성분으로 모터 제어기 EMC/EMI 핵심 파라미터를 추정하고 판정합니다 (아래).
- **회로**: 넷리스트와 부품 값으로 MNA(수정 절점 해석) DC·과도 해석을 합니다. IC는 레귤레이터/정전류 부하 모델로 대체합니다. **N채널 MOSFET**(Level-1)과 **브러시 DC 모터**(권선 R·L·역기전력 + 회전자 관성·점성/쿨롱 마찰·부하 토크·기어비의 전기-기계 모델)를 지원하며, 모터 속도와 회전각을 시간에 따라 적분합니다. 크리스털·BJT·디지털 동작은 모델링하지 않습니다.

### 열 해석 (PCB 열해석 절차 반영)

시뮬레이션 패널의 **열** 탭은 PCB 열해석 표준 절차(① 적층 → ② 발열원 → ③ 경계 조건 → ④ 메싱·솔빙 → ⑤ Tj·핫스팟)를 위쪽 단계 표시로 보여 주고, 열해석 4대 파라미터 묶음으로 입력을 나눕니다.

- **① PCB 구조·재질**: 상·하 동박 두께(0.5/1/2/3 oz), 비아 도금 두께, FR-4 k<sub>z</sub>. 보드는 상단·하단 동박층 두 장(면방향: 구리 390 W/m·K × 두께 × 피복률 + FR-4 k<sub>xy</sub>)을 FR-4 수직 전도와 **써멀 비아**(보드의 비아·도금 홀마다 구리 배럴 전도)로 잇는 2층 판으로 풉니다.
- **② 부품 발열·열저항**: 부품별 P, θ<sub>JB</sub>, T<sub>j,max</sub>. 데이터시트 값이 있는 부품은 그 값을 씁니다(DRV8313 PWP θ<sub>JB</sub> 5.6 °C/W·T<sub>J</sub> 150 °C, AMS1117 θ<sub>JC</sub>(탭) 15 °C/W·125 °C, STM32F042 온도 등급 6 T<sub>J</sub> 105 °C). 나머지는 패키지 일반값(추정)이며 출처가 표시됩니다. 부품의 리드프레임·노출 패드가 발자국 안에서 열을 퍼뜨리도록 모델링합니다.
- **③ 방열 부자재·기구물**: "상부"를 체크한 부품은 θ<sub>JC</sub> → TIM(열전도율, 압축 두께 BLT) → 하우징 벽(ADC12·A6063·AZ91D·PC/ABS) → 하우징 표면 대류·복사의 두 번째 경로를 가지며, 정션 노드를 연립해 보드/하우징으로 나뉘는 열을 정확히 풉니다.
- **④ 환경·경계 조건**: 주변 온도 프리셋(25 상온 / 65 산업 / 85 차량 실내 / 105·125 엔진룸), 자연 대류(수직·수평 장착) 또는 강제 대류(풍속 → h), 방사율 ε(솔더마스크·흑색·무처리 금속)로 선형화 복사, **줄 히팅** I²R(넷 전류 입력 또는 전압 강하 해석의 트랙별 전류, 구리 저항 온도계수 0.00393 /°C 반영).
- **⑤ 결과**: 부품별 T<sub>j</sub>와 마진(T<sub>j,max</sub> − T<sub>j</sub>: 15 °C 이상 정상 · 0–15 주의 · 음수 초과), 보드 최고 온도, 대류/복사 방열 비율, 상·하단 층별 열 지도, 부품별 온도 상승 누적(확산·대류 / 수직(FR-4·비아) / 패키지), 써멀 비아 개수에 따른 T<sub>j</sub> 곡선(현재 해석값에 맞춘 집중 상수 근사), **실측 보정**(측정 T<sub>top</sub> + Ψ<sub>JT</sub>·P로 T<sub>j</sub> 역산, 해석 대비 오차).
- 초기 설계 탐색용 근사이며 양산 검증은 3D CFD/FEA와 IR 카메라·열전대 실측 보정을 병행해야 합니다 (JEDEC JESD51 · IPC-2152 · IPC-2221). AURIX TC364 예제는 12 V → 5 V 선형 레귤레이터 U2(0.84 W)가 핫스팟이며, 85 °C 환경에서는 T<sub>j,max</sub>를 넘고 다이캐스팅 하우징 상부 방열을 켜면 마진이 회복되는 것을 볼 수 있습니다.

### EMC/EMI 해석 (모터 제어기 파라미터)

시뮬레이션 패널의 **EMC** 탭은 모터 제어기 PCB의 EMC 4대 파라미터 묶음을 레이아웃에서 바로 추정하고, 맨 위에 요약 체크포인트 3가지(**L<sub>loop</sub> 최소화 · C<sub>p,heatsink</sub> 관리 · 켈빈 소스·고주파 ESL**)를 카드로 보여 줍니다. 판정 항목을 누르면 해당 경로(스위칭 노드, 커뮤테이션 루프, 크로스토크 쌍, 게이트 넷, ESL이 큰 캡, 기준면 슬롯 ✕)가 보드 위에 강조됩니다.

- **① 파워 스테이지**: VM·OUT 핀을 가진 드라이버(DRV8313 등)를 찾아 DC-Link 캡(VM–GND)마다 커뮤테이션 루프 인덕턴스 L<sub>loop</sub> = 배선(기준면 위 마이크로스트립 Z₀·지연) + 비아 0.2·h·(ln(4h/d)+1) + 캡 ESL(패키지별) + 패키지를 계산합니다. 턴오프 스파이크 ΔV = L·dI/dt, 바디 다이오드 역회복(I<sub>rr</sub> ≈ 2Q<sub>rr</sub>/t<sub>rr</sub>), 피크 전압 대 절대 최대 정격(부품 DB), 링잉 주파수 1/2π√(L·C<sub>oss</sub>)가 30–200 MHz 방사 대역에 드는지 봅니다. 개별 FET는 게이트 루프 L<sub>gate</sub>와 공통 소스 인덕턴스 L<sub>CSI</sub>(션트 공유 여부), 그라운드 바운스 L<sub>CSI</sub>·dI/dt를 냅니다.
- **② 스위칭 스펙트럼**: 사다리꼴 포락선(평탄 → 1/πτ부터 −20 dB/dec → 1/πt<sub>r</sub>부터 −40 dB/dec)으로 스위칭 노드 전압을 150 kHz–1 GHz에 그리고, 전도(LISN 25 Ω 공통 모드), 하네스 공통 모드 방사(Ott: E ≈ 1.257×10⁻⁶·f·L·I<sub>cm</sub>/r), 루프 차동 모드 방사(E ≈ 1.316×10⁻¹⁴·f²·A·I/r)를 추정합니다. t<sub>r</sub> 배수 비교와 사용자 한도선을 지원합니다(규격 한도는 넣지 않음). 스위칭 주파수는 HSIS PWM 타이밍에서 가져옵니다.
- **③ 크로스토크**: 가해선(상 출력 V<sub>bus</sub>/t<sub>r</sub>, PWM 제어선)과 같은 층 5 mm 이내로 나란한 피해선(HSIS 분류·넷 이름으로 아날로그/통신/디지털 입력)을 찾아 영상법으로 C<sub>m</sub>·L<sub>m</sub>을 구하고 유기 노이즈 C<sub>m</sub>·dV/dt·Z + L<sub>m</sub>·dI/dt를 허용치(ADC 4 LSB, 통신 0.2 V, VIL 30 %)와 비교합니다.
- **④ 수동 소자 기생**: 디커플링 캡마다 ESL + 실장 인덕턴스(GND 비아까지 인출선 + 비아)로 자기공진 f<sub>SRF</sub>와 100 MHz |Z|, VM 고주파 바이패스 MLCC 유무, EMI 필터(L/FB/CMC) 유무.
- **⑤ 시스템 결합**: 스위칭 노드 동박 면적과 TIM 두께·ε<sub>r</sub>·방열판 위치로 C<sub>p,heatsink</sub> = ε₀ε<sub>r</sub>A/d와 I<sub>cm</sub> = C<sub>p</sub>·dV/dt, GND 기준면을 끊는 반대층 트랙 위를 지나는 신호(슬롯 교차), 신호 리턴 루프 면적, 하네스 길이·실드 감쇠·측정 거리.
- 레이아웃 기하와 일반 패키지 값에 기반한 1차 추정(pre-compliance)입니다. t<sub>r</sub>/t<sub>f</sub>·C<sub>oss</sub>·Q<sub>rr</sub>·t<sub>rr</sub>는 데이터시트·실측 값을 넣어야 정확하며, 최종 판정은 3D 전자기 해석과 챔버 시험으로 확인해야 합니다. AURIX TC364 예제에서는 DC-Link 캡 C12가 DRV8313 VM 핀에서 16.5 mm 떨어져 L<sub>loop</sub> ≈ 15 nH, 링잉 ≈ 75 MHz(방사 대역), VM에 고주파 바이패스 MLCC가 없는 것이 드러납니다. 알루미늄 전해 C13(470 µF)은 저주파 리플 전류를 맡지만 ESL ≈ 6 nH·ESR 80 mΩ이라 루프 인덕턴스가 21.6 nH로 더 커서, 고주파 바이패스는 MLCC가 맡아야 한다는 점을 비교할 수 있습니다.

### 3D 재생 (LED 점등 · 모터 회전)

- 회로 해석 결과가 있으면 3D 보기에서 **LED가 흐르는 전류만큼 빛나고**(빛 번짐 포함), **DC 모터 출력축의 팬이 계산된 회전각대로 돕니다.**
- 과도 해석 후에는 3D 아래쪽 **재생 막대**로 재생/일시 정지, 시간 이동, 재생 속도(3·6·12·30초에 재생, 실제 속도)를 고릅니다. 모터 rpm·전류와 LED 전류가 함께 표시됩니다. 빠른 PWM은 화면 한 프레임 동안의 평균 전류로 밝기를 정해 실제 눈에 보이는 밝기처럼 보여줍니다.
- DC 동작점 결과는 정상 상태 밝기와 일정 속도 회전으로 보여줍니다. 회로 동작 패널의 **3D에서 재생/3D에서 보기** 버튼이나 펌웨어 편집기의 **3D에서 보기**으로 바로 이동합니다. 새 창의 3D 칸도 함께 움직입니다.

### 예제: MCU DC 모터 (MOTION-32 DEV)

파일 불러오기 창의 **예제: MCU DC 모터** 버튼(또는 왼쪽 패널의 예제 전환 버튼)으로 엽니다. DC 모터·LED·MCU를 한 보드에 담았습니다.

- **회로**: J1(Würth 61300211121) 5 V → AMS1117-3.3 LDO(U2) → STM32F042K6U6(U1, UFQFPN32). U1 **PA8(TIM1_CH1) PWM** → R1 → AO3400A(Q1) 로우사이드 스위치 → Mabuchi FA-130RA 모터(M1, Tamiya 70097 기어 1:58 팬), Vishay SS14 플라이백(D1). Q1 소스의 0.1 Ω 션트(R5, Yageo RL1206) 전압을 R6·C4 RC 필터로 평균내 **PB1(ADC_IN9)**로 읽습니다. LED는 Kingbright APT1608 시리즈로 전원(D2), 상태(D3, **PA4** GPIO), 구동 표시(D4) 세 개입니다.
- **펌웨어**: U1을 클릭하면 정보 패널에 **주요 파라미터**(PWM 주파수, 목표 듀티, 기동 지연, 소프트 스타트 시간, 전류 제한, LED 점멸 주기)가 나타나 바로 바꿀 수 있고, **코드 편집**으로 펌웨어 전체를 고칠 수 있습니다. 코드는 JavaScript 문법의 Arduino 스타일 API(`pinMode`, `digitalWrite`, `pwmInit`, `pwmWrite`, `analogRead`, `analogReadVoltage`, `millis`, `log`)를 씁니다. 코드 위쪽의 `const 이름 = 숫자; // 설명` 상수가 자동으로 파라미터 슬라이더가 됩니다.
- **코시뮬레이션**: **빌드 & 시뮬레이션**을 누르면 `setup()` 후 `loop(ms)`가 1 ms마다 회로 과도 해석과 함께 실행됩니다. 펌웨어가 ADC로 읽는 값은 그 순간의 회로 전압이고, 펌웨어가 정한 PWM 듀티·GPIO 값이 곧바로 회로에 반영됩니다. 기본 펌웨어는 소프트 스타트 중 모터 평균 전류가 제한값을 넘으면 듀티를 줄입니다.
- **결과**: 편집기 오른쪽에 PA8 듀티, PA4 출력, 모터 속도·평균 전류 그래프와 `log()` 출력이 나오고, 3D에서 모터 회전과 세 LED 점등이 재생됩니다(재생 막대에 현재 듀티 표시). 오류가 나면 해당 줄을 표시하고 그 줄로 이동할 수 있습니다. 무한 루프는 자동으로 중단됩니다.
- PWM 주파수를 높이면 계산 단계를 자동으로 늘립니다(최대 40,000 단계). 주파수가 아주 높으면 계산 시간이 길어집니다.

### 예제: MCU BLDC 3상 모터 (MOTION-32 BLDC)

**예제: MCU BLDC 3상** 버튼으로 엽니다. 12 V 입력 → LDO → STM32F042K6U6, MCU의 TIM1 핀 PA8·PA10·PA11(PWM)과 PA9·PA12·PA15(EN)가 TI **DRV8313PWPR**(HTSSOP-28, 실제 핀 배치)의 IN1~3·EN1~3를 구동하고, 드라이버 OUT3/OUT2/OUT1이 홀 센서 내장 BLDC 모터 **42BLF01**(MIKROE-4455, 4극쌍, 직결 팬)의 U·V·W 상을 돌립니다. 홀 신호 H1~H3는 PA6·PA7·PB0(내부 풀업)로, DRV8313 nFAULT(오픈 드레인, R10 풀업)는 PB3으로 들어갑니다. 차지 펌프 커패시터(C8 10 nF CPL–CPH, C9 100 nF VCP–VM)와 V3P3 디커플링(C10)도 데이터시트 권장대로 넣었습니다.

- **시뮬레이션 모델**: BLDC는 Y결선 3상 권선(R·L)과 사다리꼴 역기전력, 토크 = Σ kt·f(θe)·i, 관성·마찰을 시간 적분합니다. 홀 센서는 회전자 전기각으로 출력이 정해지는 푸시풀 출력, 드라이버는 상별로 EN·IN에 따라 VM/GND로 스위칭하는 RDS(on) 0.24 Ω(DRV8313 typ) 하프브리지와 바디 다이오드입니다.
- **펌웨어**: `LOOP_PERIOD_US = 50`으로 제어 루프를 50 µs마다(PWM 2 kHz) 돌려 홀 코드 → 6스텝 정류표(STEP)로 상단 PWM 상·하단 ON 상·개방 상을 정하고, 소프트 스타트, 회전 방향(DIRECTION), nFAULT 차단, 홀로 잰 속도 로그, 기계 1회전마다 토글하는 상태 LED를 구현합니다. 기본값으로 약 2,600 rpm까지 가속합니다.

### HSIS 연동

세 예제 보드마다 자기 HSIS(엑셀 형식)와 AUTOSAR Port ARXML 예제가 있어, 보드를 바꾸면 HSIS 작업 공간도 그 보드의 사양으로 바뀝니다(직접 불러온 HSIS는 유지). MCU 예제에서는 기존 검사(핀↔넷, HW 연결, 풀업, SW 설정, 추적성)에 더해 **펌웨어 대조**를 합니다.

- 펌웨어 `setup()`이 출력으로 설정한 핀과 코드에서 읽는 핀(`digitalRead`/`analogRead`)을 HSIS의 포트·방향과 비교합니다(FW_DIR, FW_IN, FW_UNDOC, FW_UNUSED).
- `analogRead`하는 핀에 HSIS의 아날로그/ADC 기능이 있는지(FW_ADC), PWM 주파수가 HSIS 타이밍 열과 같은지(FW_FREQ) 확인합니다. 예를 들어 펌웨어 파라미터 PWM_FREQ_HZ를 바꾸면 해당 HSIS 신호가 곧바로 경고로 바뀝니다.
- HSIS 신호 상세에 **펌웨어** 단계가 추가되어 그 핀을 펌웨어가 어떻게 쓰는지 보여 주고, 펌웨어 편집기 결과에도 HSIS 대조 요약이 나옵니다.
- 예제마다 일부러 넣은 지적 사항이 있습니다: DC 모터 예제는 LED_STATUS의 테스트 ID 누락·ARXML 초기값 불일치, BLDC 예제는 NFAULT 요구사항 누락·HALL2 ARXML 방향 오류.

## 실제 부품과 데이터시트

세 예제 보드는 가능한 한 실제 판매되는 부품으로 구성했습니다. 부품 번호·풋프린트·핀 배치는 제조사 데이터시트를 따릅니다.

| 부품 | 쓰인 곳 | 비고 |
|---|---|---|
| ST STM32F042K6U6 (UFQFPN32) | 세 보드 MCU | 핀 번호·대체 기능(TIM1, ADC_IN, USB) 데이터시트 기준. SENSE-32는 크리스털 없는 USB(HSI48+CRS)로 바꿔 Y1 제거 |
| TI DRV8313PWPR (HTSSOP-28) | BLDC 드라이버 | 28핀 + 써멀 패드, INx/ENx 논리, nFAULT, 차지 펌프 |
| Winbond W25Q32JVSSIQ | SENSE-32 플래시 | SOIC-8 |
| AMS1117-3.3, AOS AO3400A, Vishay SS14 | 전원·스위칭 | |
| Mabuchi FA-130RA / Tamiya 70097 | DC 모터 | 모델 R·kt·J는 공개 사양에서 산출 |
| 42BLF01 (MIKROE-4455) | BLDC 모터 | 정격 사양 기준, R·L은 추정값 |
| Infineon TC364DP-64F300F (TQFP-144) | AURIX TC364 예제 MCU | 핀 번호·포트 기능은 TC36x 데이터시트 기준 |
| Infineon TLE9251VSJ, Abracon ABM8 20 MHz, AMS1117-5.0 | AURIX TC364 예제 | CAN FD 트랜시버(VIO 3.3 V), 크리스털, 5 V LDO |
| JAE MX23A12NF1 / MX23A12SF1 | AURIX TC364 예제 J1 | 2.5 mm 피치 2열 12핀 직각 방수 헤더, 3 A/핀, −40…125 °C, 결합부 실 링·전선 그로밋. 외형 30.5 / 26.5 / 12.5 / 23.5 mm, 실장 높이 18.3 mm는 JAE 표 값이며 슈라우드·플랜지 세부 치수와 PCB 패턴은 근사(도면 SJ100917로 확인 필요) |
| Panasonic EEE-FK1E471P (FK 케이스 G, ø10 × 10.2) | AURIX TC364 예제 C13 | VM 벌크 알루미늄 전해 470 µF 25 V · 랜드 패턴 a 4.6/b 4.1/c 2.0 mm · ESR 80 mΩ·리플 850 mA(유통사 기재) · 극성(+ 패드 1) 실크·3D·회로도 심볼 |
| Kingbright APT1608, Omron B3FS-1000P, Würth 613002/613004/613008, GCT USB4105-GF-A | LED·스위치·커넥터 | USB4105 풋프린트는 단순화 |
| Samsung CL/Murata GRM 커패시터, Yageo RC0603/RL1206 저항 | 수동 소자 | 값으로 정확한 부품 번호 생성 |

- **보기**: 부품을 클릭하면 정보 카드에 제조사, 주요 사양, 데이터시트(PDF)·제품 페이지·Octopart 링크가 나옵니다. 정보 패널의 **데이터** 탭 위쪽에 보드 전체 부품 데이터시트 목록이 있습니다. 데이터베이스에 없는 부품 번호는 검색 링크를 보여 줍니다.
- **저장**: `datasheets/README.md`와 `datasheets/manifest.json`에 부품별 데이터시트 URL 목록이 있습니다. `npm run datasheets:download`(= `node scripts/datasheets.mjs --download`)를 실행하면 PDF를 `datasheets/pdf/`에 내려받고, 뷰어를 로컬 파일로 열면 정보 카드에 로컬 사본 링크도 나옵니다.
- 부품 데이터는 `src/parts/parts.js`에 있습니다. 새 부품을 추가한 뒤 `npm run datasheets`로 목록을 다시 만듭니다.

## HSIS 핀 추천과 MCAL 설정

HSIS 작업 공간의 **핀 추천** 탭은 HSIS의 신호마다 MCU 데이터시트의 핀 기능(ALT/AF)과 상대 IC 핀 기능을 맞춰 MCU 핀을 추천합니다. **MCAL 설정** 탭은 그 배정으로 AUTOSAR 설정 파일과 초기화 코드를 만듭니다.

- **지원 MCU**: Infineon AURIX TC364DP (TQFP-144), ST STM32F042K6U6 (UFQFPN32). 핀 기능 데이터는 `src/parts/mcu-pins.js`에 있습니다.
  - TC364DP: TC36x 데이터시트 V1.1의 포트 기능 표에서 P00·P02·P10·P11·P13·P14.0–2를 넣었습니다. 나머지 포트(P14.3 이후, P15, P20–P23, P33)는 아직 기능 표가 없어 GPIO로만 추천합니다. AN0–AN31 → EVADC Gx CHy 대응은 TC3xx 관례(G = n/8, CH = n mod 8)를 따랐습니다.
  - STM32F042K6U6: 데이터시트 Table 13–15의 AF0–AF7을 그대로 넣었습니다.
- **상대 IC 핀**: DRV8313(IN = PWM, EN = GPIO, nFAULT = 인터럽트), W25Q32(SPI), TLE9251V(CAN TX/RX, STB)는 핀마다 MCU에 필요한 기능을 알고 있습니다. 그 밖의 부품은 HSIS의 핀 기능·방향 열로 판단합니다.
- **추천 방식**:
  1. HSIS 핀 기능·방향과 상대 핀에서 필요한 역할(PWM, 캡처, ADC, SPI, CAN, UART, I2C, 인터럽트, GPIO)을 정합니다.
  2. 그 역할이 가능한 MCU 핀만 후보로 둡니다. 전원·디버그(JTAG/SWD)·EVR 핀은 빼고, 부트 설정(HWCFG) 핀은 감점합니다.
  3. SPI·CAN·UART·I2C는 같은 주변장치 인스턴스로, 홀 캡처는 같은 타이머로 묶습니다. 타이머·ADC 채널과 인터럽트 라인은 겹치지 않게 합니다.
  4. 보드에서 상대 핀까지 거리와, 다른 신호가 필요로 하는 드문 기능을 빼앗는 정도를 비용으로 삼아 헝가리안 매칭으로 고릅니다. 버스 묶음끼리는 처리 순서를 모두 시험해 합이 가장 작은 조합을 씁니다.
- **두 가지 범위**: "빈 핀·오류만"은 맞게 배정된 핀은 두고 빈 핀과 기능이 맞지 않는 핀만 추천합니다. "전체 다시 배정"은 모든 신호를 다시 배치합니다.
- **적용**: 고른 추천을 적용하면 HSIS의 MCU 핀·포트·핀 기능이 바뀌고, 보드에서 MCU 패드가 신호 넷에 연결됩니다. 아직 배선되지 않은 연결은 TOP 보기에 점선으로 나옵니다. 적용 취소와 갱신된 HSIS CSV 내려받기를 지원합니다. 대안 핀 버튼으로 추천을 직접 바꿀 수 있습니다.
- **자동 배선**: 핀 추천 탭의 "자동 배선" 버튼은 HSIS 신호 중 아직 동박으로 이어지지 않은 넷(적용한 추천 포함)을 2층으로 배선합니다. 0.1 mm 격자(가장 촘촘한 패드 피치에 맞춤)에서 다른 넷의 패드·트랙·비아·구멍과 보드 가장자리(0.4 mm)를 트랙 폭·간격만큼 피해 A* 탐색으로 경로를 찾고, 층을 바꿀 때 비아(0.6/0.3 mm)를 넣습니다. 짧은 넷부터 그리고, 실패한 넷은 앞으로 옮겨 최대 3번 다시 시도해 가장 좋은 결과를 남깁니다. 신호·전원 트랙 폭과 간격을 바꿀 수 있고, 전원 넷(GND·동박면 넷 제외)을 포함할 수 있습니다. 결과는 보드의 트랙·비아로 들어가 TOP/BOTTOM/3D와 시뮬레이션에 반영되며, 실제 형상으로 간격을 다시 검사해 위반 건수를 보여 줍니다. "자동 배선 지우기"로 되돌립니다. 차동 쌍·길이 맞춤·임피던스는 다루지 않으므로 검토용 초안으로 쓰세요. AURIX-364 예제는 추천 적용 뒤 25개 넷이 모두 간격 위반 없이 배선됩니다.
- **MCAL 설정 출력**:
  - `*_Mcal.arxml`: AUTOSAR ECUC 값(Port, Dio, Pwm, Adc, Icu, Spi, Can). PortPinId는 패키지 핀 번호이고, PortPinMode는 TC364는 ALT1–ALT7/GPIO, STM32는 AF0–AF7/DIO로 적습니다. "이 ARXML로 HSIS 검사"를 누르면 HSIS 검사기로 바로 대조합니다.
  - MCAL C 설정: `Port_Cfg.h`, `Port_PBcfg.c`(TC3xx `Pn_IOCR`·`OMR`·`PDISC` 값, STM32 `MODER`·`OTYPER`·`PUPDR`·`AFR`·`ODR` 값), `Dio_Cfg.h`, `Pwm_Cfg.h`/`Pwm_PBcfg.c`, `Adc_Cfg.h`, `Icu_Cfg.h`, `Spi_Cfg.h`, `Can_Cfg.h`. MCAL 관례를 따른 예시라 벤더 MCAL 구조체와 1:1로 같지는 않습니다.
  - STM32 HAL/LL: `mcal_hal_init.c`(GPIO, TIM PWM·입력 캡처, ADC, SPI, UART, I2C, CAN 초기화), `mcal_ll_gpio.c`. STM32 보드에서만 만듭니다.
  - 모두 내려받기는 폴더별로 묶은 .zip입니다.
- **예제: AURIX TC364** (`src/app/sample-tc364.js`, AURIX-364 INV): TC364DP, DRV8313, TLE9251V, W25Q32, ECU 커넥터 J1(JAE MX23A12NF1 방수 2 × 6 직각 헤더: 1–3 홀 H1–H3, 4 홀 5 V, 5–6 GND, 7–9 모터 W·V·U, 10 CANL, 11 CANH, 12 KL30 +12 V — 하네스 측 MX23A12SF1), 디버그 UART, 배터리 전압 분압을 배치하고 전원만 배선한 "배치 단계" 보드입니다. HSIS에는 미배정 신호가 대부분이고, IN_W를 아날로그 전용 핀(AN11)에 둔 오류와 CAN을 멀리 있는 CAN00에 둔 사례가 일부러 들어 있습니다. 전원부는 단순화했습니다(코어 VDD는 내부 EVR로 가정).

## HSIS 기반 테스트 케이스 (SWE.6 · SYS.4)

HSIS 작업 공간의 **테스트 케이스** 탭은 HSIS에서 ASPICE 두 프로세스의 시험 케이스를 **따로** 만들고, 수준마다 엑셀(.xlsx)이나 CSV로 따로 내려받습니다. 두 수준의 경계는 **측정 방식과 검증 대상의 계층**입니다(심사 시 중복 지적 방지).

| HSI 도메인 | SYS.4 (SYSITS) — 물리 장비로 실측 | SWE.6 (SWQT) — 디버거·HIL·XCP, SW 관점만 |
|---|---|---|
| 1. 아날로그 입력 | 커넥터 전압 → 분압 → MCU 핀 전압, RC 필터 지연, HW-SW 물리값 정합 | ADC 원시값 경계(BVA, 변환식으로 경계 ±1 LSB 계산), 디바운스, 히스테리시스 |
| 2. 디지털 & PWM | PWM 주파수·Duty·슬루율·Dead-time, 신호 레벨·풀업, 전원 인가·리셋 중 Glitch 부재 | 설정 레지스터·초기 요청값(TC3xx `Pn_IOCR.PCx`, STM32 `MODER`·`AFR`), 출력 요청 → 레지스터 갱신, Duty 상하한 Clamping, 입력 디바운스·상태 |
| 3. 안전 & 인터럽트 | 고장 핀 에지 → 출력 차단 물리 지연(FTTI), 단선·단락 결함 주입 | 인터럽트 → Safe State 상태 머신, 래치 유지, DTC 기록, 타당성 진단 |
| 4. 통신 | SPI 클럭·CS Setup/Hold, CAN 우성·열성 전압·Sample Point·종단 저항 | Timeout, CRC, Alive Counter, Bus-off·재시도·고장 진단 |
| 5. 전원 & PMIC | 전원 레일·리플, 클럭·리셋 파형, IG OFF 후 전원 유지 시간, 워치독 리셋 핀 파형 | 클럭·PLL 상태 로직, 리셋 원인 판별, 워치독 Open Window 피딩, Shutdown(NvM 저장) 시퀀스 |
| 6. MCU 리소스 | 최대 부하 장시간 러닝(리셋·과열 부재) | Map 기반 RAM/Flash, 스택 수위·오버플로, MPU 불법 접근 Trap, CPU 부하·WCET |

- SWE.6 케이스에는 오실로스코프·멀티미터·파워 서플라이 계측이 들어가지 않습니다(테스트로 확인). 입력은 HIL이나 결과 버퍼 스텁으로 주입하고 결과는 디버거·XCP로 봅니다.
- SYS.4는 S1 전원·클럭·리셋 → S2 통신 → S3 I/O → S4 기능 체인·안전·내구 순서의 통합 전략으로 정렬하고, 같은 상대 부품에 모이는 신호는 기능 체인으로 함께 실측합니다.
- **필수 검증 항목**: 수준별 체크리스트가 위 도메인별 필수 항목이 HSIS 신호마다 있는지와 요구사항 추적성을 보여 줍니다.
- **내보내기 시트**: 테스트 케이스(ID, 수준, 검증 도메인, 통합 단계, 분류, 제목, HSIS ID, 신호, 요구사항 ID, ASIL, 우선순위, 시험 기법, 측정 수단, 환경, 사전 조건, 절차, 기대 결과, 합격 기준, 신호 경로), 필수 검증 항목, 추적성, 문서 정보, SYS.4는 통합 전략 시트 추가.
- 디바운스 시간·히스테리시스·FTTI·워치독 윈도우·진단 임계값은 HSIS에 없는 값이라 케이스에 "SW/안전 요구사항 값"으로 표시합니다. 생성 규칙은 `src/hsis/testgen.js`에 있습니다.

## HSIS (HW/SW 인터페이스 사양)

헤더의 **HSIS** 탭은 ASPICE HSIS 산출물을 보드와 SW 설정에 대조해 보는 작업 공간입니다. 처음에는 내장 예제 보드에 맞춘 예제 HSIS가 열립니다.

- **입력**: HSIS 엑셀(.xlsx)·CSV, AUTOSAR Port 설정(.arxml). 머리글 이름으로 열을 찾습니다(ID, 신호명, MCU 핀, 포트, 핀 기능, 방향, 초기값, 풀업/풀다운, 회로도 넷, HW 연결, SW 모듈, SW 설정 ID, API, 요구사항 ID, 테스트 ID, ASIL, 상태 등, 영문 머리글도 인식). `문서 정보` 시트가 있으면 문서 ID·버전·MCU 참조를 읽습니다.
- **화면**: 신호 표, MCU 핀 맵(풋프린트 패드 배치 그대로), 요구사항 → HSIS → 테스트 추적성, 검사 결과, 핀 추천, MCAL 설정, 신호별 HW → MCU → SW → 추적 경로와 보드 미리보기.
- **검사**: MCU 핀 ↔ 회로도 넷, 핀 이름, HW 연결 부품·핀, 외부 풀업·풀다운 저항값, 핀 중복, HSIS에 없는 연결 핀, ARXML PortPin의 핀 번호·방향·초기값, 요구사항·테스트 누락. 결과는 CSV로 복사할 수 있습니다.
- **예제**: `examples/SENSE-32_HSIS.xlsx`, `examples/SENSE-32_Port.arxml`. BOOT0 미연결, 아직 레이아웃에 없는 VBUS_MON, ARXML의 I2C1_SDA 핀 번호 불일치 같은 검사 대상이 일부러 들어 있습니다. ARXML 예제의 PortPinId는 MCU 패키지 핀 번호를 씁니다.

## 개발

```sh
npm run build   # src/ → dist/index.html (외부 의존성 없음, Node 18+)
npm test        # 파서·회로도·시뮬레이션·HSIS 테스트
npm run examples  # examples/ 다시 만들기 (python3 + openpyxl 필요)
npm run dsdb      # datasheets/db/*.html → src/parts/dsdb.js (build가 먼저 실행)
npm run dsdb:init # 페이지가 없는 부품의 데이터시트 초안 만들기
```

| 경로 | 내용 |
|---|---|
| `src/core/pcb-core.js` | 파서(KiCad, Gerber, Excellon, CSV, IPC-D-356)와 공통 보드 모델 |
| `src/sch/sch.js` | KiCad 회로도 파서, 연결성, 보드 넷 매핑, 자동 생성 회로도 |
| `src/sim/sim.js` | 전압 강하, 신호 무결성, 열, MNA 회로 해석 엔진 |
| `src/app/viewer.js` | 2D/3D 렌더러, 선택·검색, 파일 불러오기 UI |
| `src/app/simui.js` | 시뮬레이션 패널과 보드 오버레이 (빌드 시 viewer.js에 삽입) |
| `src/app/sample-mcu.js` | MCU DC 모터·BLDC 3상 예제 보드와 기본 펌웨어 |
| `src/fw/fw.js` | MCU 펌웨어 런타임 (파라미터 추출, 샌드박스, 회로와 1 ms 코시뮬레이션) |
| `src/app/fwui.js` | 펌웨어 파라미터 카드와 코드 편집기 (빌드 시 viewer.js에 삽입) |
| `src/app/sample.js` | 내장 예제 보드 (뷰어 JSON 형식) |
| `src/parts/parts.js` | 실제 부품 데이터베이스(제조사, 사양, 데이터시트 링크) |
| `scripts/datasheets.mjs` | 데이터시트 목록 생성·PDF 내려받기 |
| `datasheets/db/`, `scripts/dsdb.mjs` | 데이터시트 HTML DB(부품당 한 페이지)와 번들러 → `src/parts/dsdb.js` |
| `src/app/modeui.js`, `src/app/dsui.js` | 첫 화면·단계/뷰어 모드, 데이터시트 탭 (빌드 시 viewer.js에 삽입) |
| `src/parts/mcu-pins.js` | MCU 핀 기능 DB (TC364DP, STM32F042K6U6)와 상대 IC 핀 역할 |
| `src/hsis/pinrec.js` | HSIS 기반 핀 배정 추천 (역할 판정, 주변장치 묶음, 헝가리안 매칭, 적용) |
| `src/hsis/mcal.js` | MCAL 설정 생성 (ECUC ARXML, C 설정, STM32 HAL/LL) |
| `src/route/autoroute.js` | 2층 격자 자동 배선 (A*, 비아, 다중 시도, 핀 탈출 예약, rip-up & reroute, 간격 검사) |
| `src/core/pcbedit.js` | 부품 이동·회전·뒤집기, 래츠네스트, DRC, 보드 크기 변경, .kicad_pcb 저장 |
| `src/core/autoplace.js` | 부품 역할 판정, 전략별 자동 배치(담금질 + 정리), 배치 지표, GND 팬아웃 |
| `src/app/pcbcli.js` | 배치·배선 CLI 콘솔과 Claude 연동 (빌드 시 viewer.js에 삽입) |
| `src/app/schcli.js` | 회로도 CLI 콘솔과 Claude 연동 (빌드 시 viewer.js에 삽입) |
| `src/app/copilot.js` | 설계 도우미(단계 콘솔을 한 대화로, 유지/되돌리기 카드), 오른쪽 도킹 패널, 고정 패널 새 창 연동 (빌드 시 viewer.js에 삽입) |
| `src/app/aimode.js` | 결정론/AI 실행 방식, Claude 도구 실행·모델·토큰(추정) 표시, 콘솔의 guide 명령 |
| `src/core/newproj.js` | 새 설계: 블록 라이브러리, 요구사항 → 계획, 전원 트리·손실 점검, MCU 핀 배정, 보드 스펙 |
| `src/app/newui.js` | 새 설계 창과 설계 CLI (빌드 시 viewer.js에 삽입) |
| `src/core/housing.js` | 하우징 설계: 재질·IP·진동 조건, 열 저항망, Steinberg 진동, 스크루·가스켓, OpenSCAD 출력 |
| `src/core/hwarch.js` | HW 아키텍처 블록 다이어그램: 요구사항 → 기능 블록·인터페이스(부품 미정), 편집, 띠 배치 SVG, 회로 계획으로 변환 |
| `src/app/iconui.js` | 기능 아이콘 세트와 선택자 → 아이콘 적용 |
| `src/app/nextui.js` | 지표 띠, 전체 보기 캔버스, 변경 요청 영향, 리비전 원장, 분해·부품 띠 (빌드 시 viewer.js에 삽입) |
| `src/core/revlog.js`, `src/app/revui.js` | 리비전 스냅샷(객체 그래프 인코더)·비교 엔진, 자동 기록·IndexedDB 저장·비교 화면·복원·이력 JSON 내보내기/불러오기 |
| `src/core/sysdiag.js` | 시스템 다이어그램: 설계 계획/보드 → 블록·전원 레일·MCU 신호·외부 연결, 5단 배치, SVG |
| `src/core/text2cad.js` | Text-to-CAD: 하우징 CAD 명령 언어와 한국어/영어 문장 → 명령 해석 |
| `src/app/mechui.js` | 기구 CAD 작업 공간(조건·형상 트리·3D·Text-to-CAD 콘솔·AI), STL/SCAD/zip 내보내기, PCB CLI `housing` (빌드 시 viewer.js에 삽입) |
| `src/core/guide.js` | PCB·회로 설계 가이드라인 규칙, 프리셋, 우선순위, 자동 판정과 준수율 |
| `src/app/sample-tc364.js` | AURIX TC364 예제 보드 |
| `src/hsis/testgen.js` | HSIS 기반 SWE.6(SWQT)·SYS.4(SYSIT) 테스트 케이스 생성, 필수 검증 체크리스트 |
| `src/hsis/hsis.js` | HSIS 열 매핑, ARXML Port 파서, 일관성 검사, 추적성 |
| `src/hsis/sample-hsis.js` | 예제 HSIS와 ARXML |
| `src/app/hsisui.js` | HSIS 작업 공간 UI (빌드 시 viewer.js에 삽입) |
| `src/app/schui.js` | 회로도 보기, 나란히 보기, 크로스 프로빙 (빌드 시 viewer.js에 삽입) |
| `src/app/popui.js` | 여러 보기 새 창(격자 레이아웃·3D·HSIS·시뮬레이션 칸)·떠 있는 창·레이아웃 고르개, 패널 크기 조절 (빌드 시 viewer.js에 삽입) |
| `src/app/body.html`, `src/styles/` | 마크업과 스타일 |

## v1.51.1
- 회로(2단계) 화면에서 부품 기호나 핀을 클릭하면 회로도 위에 부품 정보 카드가 뜹니다: 값·설명·풋프린트·부품 번호·데이터시트 주요 사양과 링크, 전체 핀→넷 표(클릭한 핀 강조). 오른쪽 설계 도우미 탭은 그대로 둡니다. 빈 곳이나 넷을 클릭하거나 ✕로 닫습니다.

## v1.51.2
- 첫 화면의 신규 설계·기존 프로젝트·예제 버튼: 처리 중 오류가 나도 화면은 다음 단계로 넘어가고, 오류는 알림으로 보여 줍니다.
- 시작 오류 표시: 페이지 실행 중 잡히지 않은 오류가 나면 화면 아래 빨간 알림으로 첫 오류 문구를 보여 줍니다(눌러서 닫기).

## v1.52.0 넷 폭 자연어·배수 지정
- `width <넷> x2` / `2배` / `+50%` / `-20%`: 현재 배선된 가장 넓은 트랙 폭(없으면 지정 폭 → 기본/IPC 폭)을 기준으로 배수를 적용.
- `--apply`: 그 넷의 자동 트랙·비아만 지우고 새 폭으로 그 넷만 다시 배선.
- 넷 이름을 느슨하게 찾음: `12V` → `+12V`, 대소문자·`_`·`-` 무시, 유일한 부분 일치. 못 찾으면 후보를 보여 줌.
- 결정론 모드 문장 규칙: "12V라인의 폭을 2배로 확장해" → `width +12V x2 --apply`, "VIN_RAW 폭 50% 넓혀줘" → x1.5, "두/세 배", 수치 없이 "넓혀/두껍게" → x1.5, "얇게/좁게" → x0.75, "N mm" → 직접 지정. 확장·적용 동사가 있고 이미 배선된 넷이면 다시 배선까지.

## v1.53.0 하우징 STEP 내보내기
- 4단계 기구 CAD에 [STEP] 버튼 · `export step`: 베이스·커버를 STEP(AP214) 솔리드 B-rep으로 내보냄(zip). `export zip`(CAD 내보내기)에도 STEP 포함.
- `src/core/stepw.js`(STEPW): 삼각형 메시 → 꼭짓점 용접 → 동일 평면 연결 삼각형을 외곽+구멍 루프의 평면 ADVANCED_FACE로 합침 → 면끼리 모서리·꼭짓점 공유 → MANIFOLD_SOLID_BREP/CLOSED_SHELL. 영면적(공선) 삼각형과 T-접합(구멍 모서리를 가로지르는 캡 삼각형)을 다각형 모서리 분할로 처리. 열린 메시(개구부 표시 판)는 건너뜀.
- 검증: OpenCascade(CadQuery)로 DCM-10A 시안 A~D·IP67·글랜드·벤트·홀 변형 모두 유효 솔리드(invalid 0), 체적·면 수 정상. SolidCraft·Fusion·SolidWorks·FreeCAD에서 바디로 열림.
- 한계: 화면 형상 기반이라 보스·받침·벽이 겹친 별도 바디(CAD에서 결합) · 원통은 다각 면 · 사용자 개구부(hole/slot)는 벽에는 잘려 있으나 상·하판은 미절단(json features 좌표 참고) · 설계 이력 없음(치수 수정은 면 편집).
- 벽의 겹치는 커넥터 창은 하나로 합쳐 캡 삼각분할 오류를 막음(3D 표시도 동일).

## v1.54.0 진행 표시(로딩 UI)
- 화면 맨 위 3 px 진행 막대 + 아래 가운데 상태 카드(스피너 · 지금 하는 일 · n/m · % · 경과 시간 · 중지). 길이를 모르는 작업은 움직이는 줄, 아는 작업은 채워지는 막대.
- 자동 연결: PCB·회로·회로도·기구 콘솔이 바쁠 때(명령 연속 실행은 한 작업으로 묶음) · 진행 중 문구("배선 중… 12/59", "막힌 넷 다시 배선 2/16 (완료 58/59)", "Claude가 생각하는 중…", "… 읽는 중…")를 카드에 그대로 표시하고 n/m을 막대로.
- 직접 연결: 회로 안 생성, PCB 설계 시작(단계 n/m), 보고서·엑셀·이미지 내보내기, 하우징 CAD·STEP 내보내기.
- 애니메이션은 transform만 써서 자동 배선·STEP처럼 화면을 잠시 멈추는 계산 중에도 움직임. 중지 버튼은 콘솔의 중지와 같음. 알림(toast)은 카드 위로 올라감. 모션 줄이기 설정을 따름.

## v1.54.1 중지·진행 표시 수정
- 1단계(시스템 다이어그램)에서 질문·부품 선택 카드가 답을 기다리는 동안 진행 카드가 "회로 설계 진행 중…"으로 돌던 문제: 답을 기다리는 동안에는 진행 막대·카드를 숨김. 1단계 작업 이름은 "시스템 다이어그램 작성".
- 중지가 끝나지 않던 문제: 중지(도우미 · 진행 카드)가 열린 질문 카드를 닫고(답 없음), 이후 질문은 바로 건너뛰며, 1단계 흐름은 단계마다 중지를 확인해 바로 끝냄("중지했습니다" 안내). 부품 후보 고르기도 중지 시 기본값을 채우지 않고 멈춤.
- 자동 배선을 중지하면 결과 줄에 "중지함"을 표시.

## v1.55.0 미배선 자동 개선 (fix · autofix)
- `fix`: 미배선이 남으면 비용이 적은 순서로 스스로 시도하고, 다 배선되면(미배선 0 · DRC 0) 멈춤. 매 시도는 같은 시작 상태에서 출발(누적 안 됨), 점수(미배선×1000 + DRC×50 + 면적비×10 + 층×4)가 가장 좋은 결과를 남기고 되돌리기 한 번으로 원상복구.
  1) 전부 지우고 다시 배선(짧은 넷 먼저) 2) 다른 시드로 재배치 ×2 3) 다른 전략(balanced/thermal) 4) 보드 10·20·35·50% 키움(가운데 기준, --maxgrow 로 한도) 5) 층 늘림 2→4→6(크기 유지, +20% 키움 함께; --maxlayers) 6) --pinswap: MCU 핀 재배정(회로 변경이라 기본 꺼짐). 모양 보드(원형 등)는 키우기 단계를 건너뜀.
- `autofix on|off`(기본 켬, 저장됨): 배선을 한 명령(route · reset --route · auto · board minimize --route · PCB 설계 시작) 뒤 미배선이 남으면 fix를 자동 실행.
- 문장: "미배선 해결해줘", "배선 안 된 거 알아서 고쳐", "크기는 유지하고 미배선 없애줘"(--no-grow), "핀 재배정해서라도"(--pinswap), "2배까지"(--maxgrow 2).
- AI 모드: 미배선이 남으면 조언 대신 fix를 실행하도록 안내. 진행 카드에 fix 단계 n/12 표시.
- 확인: DCM-10A를 2층으로 바꾸고 board minimize --route → 84×54.5 mm 미배선 3 → autofix 10단계째(4층 + 20%, 100.8×65.4 mm) 미배선 0 · DRC 0.

## v1.55.1 fix 보완
- 미연결을 래츠네스트로 셈(GND·동박면 넷에서 플레인에 못 닿은 패드 포함) — 요약의 "미배선 0"과 화면의 래츠네스트 수가 어긋나던 문제.
- 재배치 뒤 GND 동박면을 다시 깖(빠지면 미연결이 수백 개로 보였음).
- 점수: (미연결 + DRC) ×1000 + 면적 증가 ×400(100%%당) + 추가 층 ×150 — DRC 위반이 미연결만큼 무겁고, 보드를 키우거나 층을 늘리려면 문제를 하나 이상 없애야 채택.
- 마무리 단계: 가장 좋은 결과에서 남은 넷만 더 깊게(탐색 확장 4~8배) 다시 배선.
- PCB 작업이 실행 중일 때 들어온 새 PCB 명령은 실행하지 않고 안내(두 작업이 동시에 보드를 고쳐 깨지는 것 방지).
- 확인: DCM-10A 2층 최소화(81×52.5 mm) 미연결 45~48 → 0~2(DRC 0), 6층 155×100 미연결 1 → 확대 없이 유지.

## v1.56.0 PathFinder 협상 배선
- 자동 배선 3단계 구조: ① 순차 A*(우선순위·짧은 넷 먼저) ② 막힌 넷 rip-up ③ 남은 미배선이 있으면 PathFinder(McMurchie & Ebeling 1995, 협상 기반 혼잡 라우팅).
- PathFinder(`AUTOROUTE.jobPF`): 이미 깔린 배선을 출발점으로, 미배선 넷을 혼잡을 뚫고(겹침 허용) 배선 → 다른 넷과 셀을 공유하는 넷만 매 라운드 다시 배선. 비용 = 기본 × (1 + 이력) × (1 + pres × 다른 넷 점유 수), pres는 라운드마다 ×1.6, 과점유 셀의 이력 +0.35. 최대 14라운드·90 s. 끝에 충돌 없는 경로만 커밋하고 정확 형상 DRC로 검사, 위반·충돌 경로는 빼고 순차로 한 번 더. 자원 = 중심선 셀, 점유 = 폭/2 + 간격 + 신호폭/2 반경 halo.
- 동박면(GND·전원 플레인) 넷도 배선 대상: 동박면에 닿지 못한 섬(비아 자리가 없던 상단 GND 패드 등)은 가장 가까운 동박면 연결까지 트랙으로 잇는다(`groups()` — 동박면에 닿은 섬은 한 그룹). 래츠네스트 수와 미배선 수가 일치.
- `route --no-pf | --pf-rounds N | --pf-time s`. 진행 카드에 라운드/충돌/미배선 표시.
- 확인: DCM-10A 2층 81×52.5 mm(이전엔 4층 + 20% 확대가 필요) — 순차+rip-up 미배선 18 → PathFinder 1 → 재실행 0 · 래츠네스트 0 · DRC 0. 샘플 BLDC 축소 보드 미배선 1 → 0(3라운드 0.5 s). 테스트 130개.

## v1.56.1 층별 선호 방향 비용 (옵션)
- `route --dir N`: 신호층을 위에서부터 수평·수직으로 번갈아 선호 방향으로 두고 역방향 이동에 N배, 대각선 √N배 비용(상용 EDA의 Wrong-way 페널티). 순차·rip-up·PathFinder 모두 적용.
- 기본은 끔. DCM-10A 실측(같은 배치에서 unroute → route): 6층 155×100 — 끔: 미연결 0 · 비아 153 / 1.5: 미연결 1 · 비아 183 / 2: 미연결 7 · 비아 189 / 3: 미연결 1 · 비아 243. 2층 78×50.5 — 끔: 미연결 6 · 비아 249 / 1.5: 미연결 0 · 비아 310 / 2: 미연결 2 · 비아 342. 샘플 보드(MCU·BLDC·TC364 2·4·6층)도 비아 30~70% 증가, 미배선 변화 없음. → 격자 라우터에서는 방향 강제가 비아를 늘려 혼잡을 키우므로, 비아 감축(사후 최적화)과 함께일 때만 의미가 있음. 2층 고밀도 보드에서 미배선이 남을 때 `--dir 1.5`를 시도할 가치는 있음.

## v1.57.0 사후 최적화 (gloss)
- `gloss [--passes 1] [--via 3] [--all]` / `AUTOROUTE.gloss`: 비아가 있는 넷을 하나씩 뜯어, 다른 넷은 모두 고정한 채 비아 비용을 3배로 올려 다시 깔고, 비아가 줄거나(같으면 트랙이 짧아지면) 채택. 길이 1.6배+3 mm 초과·DRC 증가·연결 끊김이면 되돌림. 60 s 한도.
- `route` 끝에 자동 실행(--no-gloss 로 끔). fix 는 중간 단계에선 건너뛰고 채택한 결과에 한 번.
- 실측 DCM-10A: 6층 155×100 비아 153 → 122(-20%, 27 s) · 2층 78×50.5 비아 270 → 208(-23%, 26 s), 트랙 길이 ±1%, DRC 0 유지. 샘플 TC364 2층 비아 31 → 20.

## v1.58.0 다핀 넷 MST/Steiner 순서 · 구멍 간격
- 다핀 넷: 그룹 간 최단 거리로 최소 신장 트리를 만들어 짧은 간선부터 2핀 연결로 배선(`mstEdges`). 기존 트랙 중간에 붙을 수 있어 결과는 Steiner 트리 근사. 이전 "가장 작은 그룹 → 나머지 전체" 방식은 `route --no-mst`.
- 실측 DCM-10A(같은 배치, unroute → route --no-gloss): 6층 — 미연결 2 → 0 · 비아 160 → 148 · 트랙 +3% · 22 → 16 s. 2층 78×50.5 — 미연결 10 → 8 · 비아 285 → 299 · 트랙 +2.7%. 샘플 보드 ±4% 이내. → 기본 켬.
- 라우터가 비도금 구멍에서 0.2 mm만 띄워 DRC(0.25 mm) 위반이 가끔 나던 문제: 구멍 halo를 0.25 mm로.

## v1.58.1 기본값 정리
- 실측에서 효과가 분명한 두 가지만 기본 적용: PathFinder 협상 배선(v1.56.0) · 사후 최적화 gloss(v1.57.0).
- 층별 선호 방향(`--dir N`)과 다핀 넷 MST 순서(`--mst`)는 기본 끔, 옵션으로만 유지. 구멍 간격 0.25 mm 수정은 유지.

## v1.59.0 회로 생성 전 점검(1단계 → 2단계 게이트)
- `HWARCH.check(A)`: ✕ 구현(impl) 없는 블록(회로에서 빠짐) · ✕ MCU/전원 블록 없음 · △ 전원 레일 미연결 · △ MCU 미연결(io·comm) · △ 고립 블록. 항목마다 고치는 명령을 붙이고, 구현 없는 블록은 이름·기능에서 종류를 추측(`implGuess`: 스텝 모터 → hbridge, LDO → ldo, 센싱 → vmon …).
- [다음: 회로 생성]을 누르면 먼저 점검 결과를 보여 주고 질문 카드로 고름: 추천 구현 자동 지정 후 진행 · 그대로 진행(구현 없는 블록 제외) · 1단계에서 직접 고치기. 1단계 콘솔 `check [--fix]`.
- 규칙 다이어그램의 디버그 헤더에 VCC_MCU 전원 링크 추가(점검에서 드러난 누락).

## v1.59.1 오류 띠 축소
- 시작 오류 알림을 화면 위 한 줄 띠(최대 3줄 스크롤 · 복사 · 닫기)로 바꿔 첫 화면 버튼을 가리지 않게 함(휴대폰에서 긴 오류 문구가 버튼을 덮던 문제). 같은 오류는 한 번만.
- 앱 스크립트가 끝까지 실행되지 못해 첫 화면 핸들러가 없을 때 버튼을 누르면 그 사실을 띠로 안내.

## v1.59.2 첫 화면 버튼 불능 수정
- 원인: 오른쪽 도크를 "정보"/"데이터시트" 탭으로 둔 채 닫으면 그 설정이 저장되고, 다음에 열 때 보드가 없는 첫 화면에서 정보 패널을 그리다 `BD.comps` 에서 예외(TypeError: Cannot read properties of null) → 같은 스크립트 블록의 뒤쪽(첫 화면 버튼 핸들러)이 실행되지 않음. 깨끗한 브라우저에서는 재현되지 않던 이유.
- 수정: 보드가 없을 때 정보 패널·부품/넷 필터가 빈 상태를 그리고, 시작 시 도크 탭 복원은 실패해도 도우미 탭으로 넘어감. 재현 테스트(저장된 dockTab=info/sim/ds)로 확인.

## v1.60.0 시스템 다이어그램 창 · 패널 너비
- 가운데 다이어그램 창(#sysDia)도 [새 창] 버튼(제목 줄 왼쪽)으로 별도 창에 띄울 수 있음(메인 창과 연동 · [메인 창으로]로 복귀). 띄우면 메인 화면은 왼쪽·오른쪽 패널이 반반으로 넓어짐.
- 1단계 왼쪽 패널(프로젝트·HW 블록)과 오른쪽 패널(선택) 사이 경계를 끌어 너비 조절(더블클릭 = 기본값, 키보드 ←→). 4단계 기구 설계 왼쪽 패널도 같이. 저장됨.
- v1.59.1의 첫 화면 보조 핸들러가 정상 상태에서도 "앱 스크립트가 끝까지 실행되지 않아…" 띠를 띄우던 오탐 수정(전역 준비 플래그로 판정).

## v1.61.0 블록별 주요 소자 후보 순위·선택
- `src/core/partrank.js`(PARTRANK): 회로 구현 종류별 대표 부품 후보(pwr_in·ldo·buck·supervisor·can·mcu·gdrv3·hbridge·bldc·dcmotor·hs_switch·vmon·flash·uart·i2c·usb_in, 종류당 3~6개)에 사양(전류·입력 전압·내압·패키지·CAN-FD)·등급(AEC-Q100/Q101)·ASIL·참고 단가·추천 이유. 제품 프로필 후보는 먼저 오고 같은 MPN이면 사양을 합침.
- `rank(block, ctx)`: 요구 전류·전압·CAN-FD 미달은 ✕ 표시(뒤로), 점수 = 사양 여유 + ASIL(MCU·감시·게이트 드라이버·차단 스위치·안전 태그 블록만) + 차량용 등급(ECU 요구 시) + 핀 데이터 보유 + 단가(가격 우선 가중) + 기능(기능·확장 우선) + 제품 표준 후보.
- 1단계 블록을 누르면 선택 패널 맨 위에 후보 카드 목록(순위 · MPN · 제조사 · 단가 · 사양 · 등급/ASIL/핀 데이터 배지 · 이유). 카드를 누르면 그 부품으로 지정(핀 없으면 데이터시트 PDF 안내), [해제]로 라이브러리 기본. 순위 기준 선택: 균형·가격·기능·확장성. 콘솔 `cands [블록] [순위|MPN]`.

## v1.62.0 KiCad 심볼 라이브러리 → 핀 데이터
- `src/core/kicadlib.js`(KICADLIB): KiCad 5 `.lib`(+`.dcm` 설명·데이터시트 링크, ALIAS) · KiCad 6–8 `.kicad_sym`(S-식, 유닛 하위 심볼, extends 상속) → 부품 레코드 {핀 번호·이름·종류(in/out/bidir/power_in…), 풋프린트, 패키지, 설명, 데이터시트}.
- 부품 라이브러리에 출처 "KiCad" 추가(IndexedDB 저장). [가져오기 (CSV/Excel · KiCad 심볼)]에 파일을 넣으면 심볼 전체가 핀 데이터로 들어감(회사 라이브러리·KiCad 공식 라이브러리). 핀 없는 내장 레코드는 KiCad 핀을 물려받음(출처 표시).
- `scripts/kicadpins.mjs <dir>`: 앱이 이름을 아는 부품(후보·프로필·내장 DB·DSDB 159종)을 KiCad 라이브러리에서 찾아 `src/parts/kicadpins.js`로 내장(11.0 KB). 이번 빌드는 KiCad 5 공식 라이브러리(16,917 심볼)에서 24종 매칭(정확 10 · 접두 11 · 계열 3).
- 매칭 안전장치: 부품 번호의 패키지 코드(DCY→SOT-223, DBV/DBZ→SOT-23, D/SN→SOIC, PW→TSSOP, RGE/RNX…→QFN 등)가 KiCad 풋프린트와 어긋나면 버림. 단서가 없으면 계열 전체 핀 배열이 같고 KiCad 이름의 접미사가 부품 번호에 있을 때만 채택(LMR33630AQRNXRQ1 ≠ LMR33630ADDA). 계열 일치는 "패키지 확인" 표시, 후보 점수 가산도 낮게.
- 후보 카드 배지 "핀 · KiCad"/"핀 · KiCad 계열" — 핀이 있는 후보는 고르면 PDF 없이 바로 회로 구현.
- KiCad 6–8 라이브러리(신형 차량용 부품 다수)는 GitLab에 있어 이 빌드 환경에서는 받지 못함 → 사용자가 .kicad_sym 파일을 가져오면 됨.

## v1.62.1 KiCad 10 Interface_CAN_LIN 반영
- 사용자 KiCad 10.0 `Interface_CAN_LIN.kicad_sym`(형식 버전 20251024, 심볼 98개)을 그대로 읽음 — 형식 변경 없음.
- `scripts/kicadpins.mjs`가 여러 폴더를 받음(앞 폴더 우선 → KiCad 10을 KiCad 5보다 먼저).
- CAN 후보에 차량용 CAN-FD 4종 추가(KiCad 10 핀 포함): TJA1042T/3 · TJA1049T/3 · TCAN1043-Q1(슬립·INH·WAKE, SOIC-14) · TJA1145T/FD(부분 네트워킹·SPI). CAN-FD 요구 시 1~5위가 모두 핀 데이터를 가진 차량용 부품. 내장 표 28종(정확 13).

## v1.63.0 KiCad 10 전원·구동 라이브러리 반영
- 사용자 KiCad 10.0 라이브러리 9개(Regulator_Linear/Switching/Controller/Current/SwitchedCapacitor, Power_Supervisor, Power_Management, Driver_FET, Driver_Motor — 심볼 3,600여 개) 반영. 내장 핀 표 28 → 40종(정확 16).
- 매칭 보완: 풋프린트가 빈 심볼은 허용 풋프린트 필터(ki_fp_filters · $FPLIST)로 패키지 확인 · 계열 이름은 원래 부품 번호에서 구분자까지(TPS3823-33 → TPS3823) · 전압 코드는 계열 이름 바로 뒤(TLV1117LV33 → TLV1117-33, ADJ는 감점) · QFN/SON 코드(DRV 등)를 SOIC 단서보다 먼저.
- 후보 추가(핀 포함): LDO — UA78M33/05-Q1 · TLV76733/50-Q1 · MCP1799 3.3/5 V · TPS7B8133-Q1(WSON, KiCad에 있는 패키지로 변경) / 역접속 — LM74701-Q1 / CAN — TCAN4551-Q1(SPI CAN-FD 컨트롤러+트랜시버).
- LDO·벅 후보에 출력 전압(vout) — 블록이 요구하는 레일 전압과 다르면 ✕("출력 5 V ≠ 요구 3.3 V"). 5 V에서 공급받는 2단 3.3 V LDO는 배터리 입력 전압 검사 제외.
- KiCad 공식 라이브러리에 없는 것: 차량용 게이트 드라이버(DRV83xx · TLE9180 · L9908 · GD3000), 스마트 스위치(BTS7008 · VN7050 · TPS1H100), 안전 PMIC(TLF35584 · TPS65381), TPS54331, NCV8664 → 데이터시트 PDF 또는 제조사 KiCad 심볼 필요.

## v1.64.0 Allegro MicroSystems 후보
- KiCad 심볼 이름의 소문자 x(온도 등급 등 자유 문자, 예: `ACS724xLCTR-20AB`)를 한 글자 와일드카드로 매칭 → `ACS724LLCTR-20AB-T`.
- 후보 추가(KiCad 핀 포함): 전류 감시 — ACS724/ACS725(±20 A 홀 센서, AEC-Q100) · ACS711(과전류 FAULT) · ACS712 / H-브리지 — A4950K(3.5 A) · A4953(2 A) · A4954(2 A, 보호 내장) / 3상 — AMT49413(BLDC 컨트롤러+게이트 드라이버) / 벅 — A4403(46 V 3 A). 내장 핀 표 40 → 49종.
- 기존 A4919(3상 게이트 드라이버) · A4964(BLDC 컨트롤러)는 KiCad 공식 라이브러리에 없음 → Allegro 제조사 심볼 또는 데이터시트 PDF 필요.

## v1.64.1 Allegro A4911 · A4918
- 3상 게이트 드라이버 후보 추가: A4911KJPTR-T-1 · A4918KJPTR-1A-3-T(3.3 V 로직, 5 V는 -1A-5-T). 둘 다 AEC-Q100 · ASIL D(SEooC) · SPI 진단 · 전류 센스 앰프 ×3 · LQFP-48(QFN-48 EV도 있음). A4918은 4.5 V까지 동작(크랭킹)과 100% PWM 차지펌프가 추가된 후속품.
- KiCad 공식 라이브러리에 둘 다 없음 → `datasheets/pins.json`(데이터시트에서 옮긴 핀 표)을 새로 두고 `scripts/kicadpins.mjs`가 KPINS에 `l:'datasheet'`로 합침(후보 카드에 "데이터시트"로 표시). A4911은 Allegro 데이터시트 LQFP-48 핀 배치로 입력. A4918은 공개 데이터시트가 요약본이라 핀 배치가 없어 핀 데이터 없음 — 전체 데이터시트를 받으면 같은 파일에 추가.

## v1.65.0 MCU 후보 확대 (Infineon AURIX · NXP · TI)
- MCU 후보 6 → 28종. Infineon AURIX(TriCore) 8: TC233LP · TC334LP · TC364DP · TC275TP · TC375TP · TC377TX · TC387QP · TC397XX / NXP 10: S32K311 · S32K312 · S32K342 · S32K344 · S32K358 · S32K142 · S32K144 · S32K146 · S32K148 · MPC5744P / TI 8: TMS570LS0432 · TMS570LS1224 · TMS570LS3137 · TMS570LC4357 · AM2634-Q1 · TMS320F280039C-Q1 · TMS320F280049C-Q1 · MSPM0G3507-Q1 / ST 2.
- S32K344 설명 수정(4 MB · 160 MHz · HLQFP-172).
- 기능 태그(`spec.feat`: fd · eth · flexray · sent · motor)와 요구 문장 대조: 이더넷·FlexRay·SENT·CAN-FD를 요구하는데 없는 MCU는 ✕("이더넷 미지원"), 모터·인버터·DC-DC 요구에는 모터 제어 타이머(GTM · CLA · HRPWM) 가점.
- 후보 카드: 제조사 칩 필터(제조사가 3곳 이상일 때) · "전체 N개 보기"(기본 상위 6개).
- 핀 데이터는 여전히 TC364DP · STM32F042만 있음(KiCad 공식 라이브러리에 차량용 MCU 없음).

## v1.66.0 Dadu 애플리케이션 프로필
- 제품 프로필 `dadu`(요구사항에 "Dadu"/"다두") 추가 + 새 프로젝트 템플릿 "Dadu ECU". 블록 13개: 배터리 입력 KL30 · PMIC(5 V · 3.3 V · 워치독) · 홀 센서 전원 9 V · AURIX TC364 · CAN-FD 트랜시버/버스 · 3상 게이트 드라이버 · MOSFET 6개 브리지 · 홀 센서 IF ×3 · 상전류/VBAT 감시 · PCB 온도 센서 · 디버그 · 모터/홀 커넥터. 준비 점검 오류 0.
- 질문 5개: 상전류 등급(20/40/80 A) · 홀 9 V 전원의 크랭킹 유지(LDO / 벅부스트) · CAN-FD 데이터 속도(2/5 Mbps, 중재 500 kbps) · 안전 등급(QM/B/D) · NTC 개수(1/2).
- 회로 생성: LDO가 3.3/5 V 외 전압이면 LM317(SOT-223, 40 V 입력) + 240 Ω/R2 분압(E24, 9 V → 1.5 kΩ = 9.06 V) · 드롭아웃 부족 경고. 3상 블록 `hallv` 매개변수 — 홀 커넥터를 그 레일(+9V)에 연결하고, 5 V 초과면 홀 입력마다 1 kΩ 직렬 + BAT54S 클램프(GND·3.3 V) + 커넥터 측 1 nF.
- 새 블록 종류 `ntc`(보드 온도): NTC 10 kΩ + 10 kΩ 풀업(3.3 V) + 100 nF → ADC. "온도 센서 · NTC · PCB 온도" 문구로 자동 추정.
- 홀 센서 IF 블록은 홀 입력이 있는 3상 블록에 포함(→ gate 회로에 포함)으로 표시. 준비 점검도 이 판단(markVia)을 먼저 적용.
- 부품 후보: 가변 LDO(TPS7B86-Q1 · LM317) — 3.3/5 V 고정 LDO는 9 V 레일에 ✕ · NTC(Murata NCU18 차량용 · NCP18 · TI TMP235-Q1 · TDK) · 3상 게이트 드라이버 프로필 후보에 A4911/A4918. 수동 부품의 AEC-Q200도 차량용 등급으로 인정.

## v1.66.1 Infineon 듀얼 / 하프브리지 MOSFET
- 40 V MOSFET 후보(EPS · Dadu 인버터 블록) 맨 앞에 추가: IAUC60N04S6N050H(하프브리지 — 상·하 FET 2개 내장, 40 V · 60 A · SSO8 5×6, AEC-Q101), IPG20N04S4L-07(듀얼 독립 N-MOSFET, 40 V · 20 A · 7.2 mΩ · TDSON-8). 6-브리지를 패키지 3개로 구성.
- 회로 생성은 아직 단일 FET(DPAK) ×6으로 그림 — 듀얼/하프브리지 핀 배치를 데이터시트로 확인한 뒤 회로 블록에 반영 예정.

## v1.66.2 듀얼/하프브리지 MOSFET 데이터시트 사양
- Infineon 공식 데이터시트로 확인한 값 반영: IAUC60N04S6N050H — RDS(on) 5.0 mΩ max(10 V, 30 A) · 60 A · Qg 13 nC typ · VGS(th) 2.2/2.6/3.0 V · PG-TDSON-8-57 · 마킹 6N04N050. IPG20N04S4L-07 — 7.2 mΩ(10 V) / 9.2 mΩ(4.5 V) max · 20 A · Qg 39 nC typ · VGS(th) 1.2/1.7/2.2 V(로직 레벨) · PG-TDSON-8 · 마킹 4N04L07.
- 핀 배치는 데이터시트 안에서 그림으로만 있어 텍스트로 확인 불가 → 회로 생성(단일 FET ×6)은 그대로. PDF를 첨부받으면 그림을 직접 보고 반영.

## v1.67.0 2-FET 패키지(하프브리지 · 듀얼)로 6-브리지 회로 생성
- 첨부 데이터시트(IAUC60N04S6N050H Rev 1.1 · Rev 1.0, IPG20N04S4L-07 Rev 1.01) 1쪽 핀 그림과 8쪽 외형·풋프린트를 직접 확인해 반영.
  - IAUC60N04S6N050H(하프브리지): 1 G(하이사이드) · 2,3 Phase · 4 G(로우사이드) · 5,6 ground · 7,8 battery. 바닥 패드: battery(핀 7·8 쪽, 하이사이드 드레인) · phase(핀 2·3과 연결, 로우사이드 드레인).
  - IPG20N04S4L-07(듀얼 독립): 1 S1 · 2 G1 · 3 S2 · 4 G2 · 5,6 D2 · 7,8 D1. FET1 = 하이사이드(D1 = VM, S1 = 상), FET2 = 로우사이드(D2 = 상, S2 = 션트).
- 3상 블록 매개변수 `fet`(single · IAUC60N04S6N050H · IPG20N04S4L-07): 상마다 2-FET 패키지 1개(전류가 정격을 넘으면 병렬), 게이트 저항·풀다운은 그대로. 정격 66 % 초과 시 방열 경고, 상마다 3개 이상 병렬이면 더 큰 정격 권장.
- 풋프린트 `TDSON-8-2FET`(5 × 6 mm, 리드 8 + 바닥 패드 2(9 · 10)). 핀 표는 `datasheets/pins.json`.
- Dadu 질문 추가: MOSFET 6-브리지 패키지(하프브리지 ×3 / 듀얼 ×3 / 단일 ×6).

## v1.68.0 패키지 축소
- 회로 계획에 `shrink` 단계(0 해제 · 1 표준 · 2 최대). 콘솔: `shrink 1` / `shrink 2` / `shrink 0` / `shrink`(결과 보기), 또는 "패키지 축소", "최대로 축소", "축소 해제".
- 핀 배치가 확인된 대체만 교체하고, 나머지는 남긴 이유와 함께 보고:
  - 칩 저항: 0805·1206 → 0603(표준), 0603 → 0402(최대) — 소비 전력 50 % 경감 기준. Yageo RC 계열 부품 번호 유지.
  - MLCC: 0805·1206·1210 → 0603, 0603 → 0402 — 정격 전압 ≥ 2 × 레일(배터리 측 9 V 이상 레일은 ≥ 50 V). 대체 부품 표(Samsung CL05/CL10)에 있는 값만. 1 µF 이상을 줄이면 DC 바이어스 경고.
  - 션트 2512 → 2010(≤ 0.37 W) / 1206(≤ 0.12 W).
  - LDO SOT-223 → TLV75533 SOT-23-5(입력 ≤ 5.5 V, ≤ 400 mA) · TPS7B8133/8150-Q1 WSON-6(40 V 입력, ≤ 120 mA) — 핀은 KiCad 10 심볼 그대로, EN은 입력에 연결, 손실 × θJA ≤ 40 °C일 때만.
  - 3상 · H-브리지 MOSFET: DPAK ×2 → IAUC60N04S6N050H 하프브리지(상전류 ≤ 60 A, VM × 2.5 ≤ 40 V).
  - 다이오드(SMA), SOIC IC 등은 더 작은 패키지의 핀 데이터가 없어 유지 — 데이터시트를 받으면 같은 방식으로 추가.
- 결과: 교체 목록 · 줄어든 부품 면적 · 유지 목록과 이유. 보드 자동 크기도 줄어듦(예: CAN 센서 노드 80 × 50 → 75 × 45 mm, Dadu 165 × 105 → 155 × 95 mm).

## v1.69.0 PCB 기능 영역(플로어플랜) 1차
- 신규 설계로 만든 보드는 부품마다 기능 그룹을 회로 블록에서 자동으로 정함: 입력·보호 · 전원부 · MCU부 · 통신 · 파워스테이지 · 센싱(파워스테이지 블록 안의 전류 앰프·홀 입력 필터는 센싱).
- 자동 플로어플랜(그룹별 부품 면적 비율로 세로 띠, 모든 영역이 보드 가장자리에 닿게):
  - 모터 구동형: [통신 / 입력] [전원부] [MCU / 센싱] [파워스테이지 — 오른쪽 가장자리]
  - 일반형: [통신 / 입력] [전원부] [MCU / 센싱]
- 자동 배치(어닐링)에 "자기 영역 밖" 벌점 + 처음 배치를 영역 안에서 시작. 보드 크기를 바꾸면 영역도 비율대로 따라감.
- 2D 보기에 영역을 색 사각형과 이름으로 표시(레이어 패널 "기능 영역"으로 끄기).
- PCB 콘솔 `zone`: 영역별 크기 · 부품 수 · 사용률 · 영역 밖 부품. `zone auto [motor|general]` 다시 나누기 · `zone hard|soft` · `zone off|on`. "영역 보여줘", "영역 나눠줘", "영역 강제", "영역 끄기"도 됨. 바꾼 뒤 `reset`으로 다시 배치.
- 예: Dadu — 영역 밖 부품 2~5 % 이내, 게이트 드라이버·MOSFET은 모두 파워스테이지 영역.

## v1.70.0 전류 기반 배선 · 파워스테이지 · 8층
- 전류 추정: 회로 생성이 기록한 단계 전류(B.netCurrent)를 하한으로, GND 귀환 = 최대 공급/모터상 전류, 1 A 이상 "신호" 넷(션트 노드)은 모터상으로 분류.
- 모터 보드 기본 2 oz · ΔT 20 °C. `route`는 신규 설계 보드에서 IPC-2221 필요 폭을 기본 적용(`--no-iw`로 끔).
- 상전류 15 A 초과면 입력·모터 단자를 7.62 mm 피치 2 · 3핀(패드 4.2 mm, 드릴 1.9 mm)으로 — 5.08 mm 피치는 패드 사이 목이 좁아 20 A를 못 지남. 품번은 지정 필요로 표시.
- 파워스테이지 매크로 배치(2-FET 패키지): 모터 단자 오른쪽 가장자리, FET 열이 단자를 향함, 션트는 FET 위, 입력 단자·역접속 FET는 아래 가장자리. 상 출력 코리도는 다른 부품 금지(keepout).
- 모터형 플로어플랜: [통신 / MCU] [전원 / 센싱] [파워스테이지 / 입력].
- 배선 순서(빠르게):
  1. 전력 패드에 비아(via-in-pad)를 먼저 박아 평면 · 아래층으로 전류 분산.
  2. 전력 넷을 가는 선으로 위·아래층만 먼저 배선 → 게이트·션트 등 파워스테이지 넷 → 나머지(협상 배선은 8라운드 · 30 s 상한).
  3. 전력 넷 주변 코리도는 다른 넷 비용 6×(위·아래층).
  4. 위·아래층 전력 동박 채우기 + 층간 스티칭 비아 → 단자 사이 유효 폭 = 위 + 아래 측정(BD.powerReport).
- 8층 스택: 신호 · GND · 신호 · GND · 전원(+12V) · 신호 · 전원(+3V3) · 신호 — 모터 공급이 평면을 쓰면 마지막 GND 내층을 로직 레일 평면으로.
- 결과(Dadu 100 × 65 mm · 8층, 배선 63 s): PH_U 6.7 · PH_V 9.7 · PH_W 9.4 · VIN_RAW 20.2 mm (필요 6.14 mm, 모두 ✓) · DRC 0 · 미배선 XTAL1 1개.

## v1.70.1 남은 미배선 해결
- 동박 연결 판정 정확화: 사각형끼리(채우기 조각 · 패드)는 꼭짓점만 보던 근사 대신 분리축 판정 — 십자로 겹친 조각을 "끊김"으로 보던 가짜 미연결선과, DRC에서 놓칠 수 있던 사각형 겹침 단락을 함께 고침.
- 고립 동박 제거: 전력 동박 채우기 뒤 패드에 닿지 않는 조각(평면 넷은 비아도 없는 조각)과 그 스티칭 비아를 지움 — 리포트에 "고립 동박 N조각 제거".
- 크리스털 배치: 어닐링 뒤 크리스털을 MCU XTAL 핀 바깥 바로 앞(패드가 핀을 향하게), 부하 커패시터를 그 뒤 양옆에 놓고 합법화 — MCU 반대편에 놓여 XTAL 선이 25 mm가 되던 문제.
- 미세 피치 핀 탈출: 끝까지 남은 전원 클래스 넷(VDD 등)은 신호 폭(0.2 mm)으로 한 번 더 배선 — 0.5 mm 피치 핀에서 0.3 mm 전원 트랙이 빠져나오지 못하던 문제. 결과가 나빠지면 되돌림.
- 결과(Dadu 100 × 65 mm · 8층, 2회 연속): 미연결 0 · DRC 0 · 배선 58~63 s · 모터 상 · 입력 모두 20 A 폭 ✓.

## v1.71.0 예제: Dadu 8층 (배선 완료)
- 앱의 예제 목록(불러오기 화면 · 머리 보드 선택의 "보드 추가" · 시스템 연결의 예제 추가)에 **Dadu 8층 (배선 완료)** 추가 — 100 × 65 mm · 8층, 배치 · 배선 · 전력 동박까지 끝난 보드(미연결 0 · DRC 0, PH_U 9.78 · PH_V 9.59 · PH_W 9.72 · VIN_RAW 19.05 mm ≥ 필요 6.14 mm). 1단계 블록 다이어그램 · 2단계 회로도도 함께 열림.
- 보드 스냅샷(`BOARDSNAP.save / apply`): 부품 · 넷 · 풋프린트는 같은 계획으로 회로 생성기가 다시 만들고, 스냅샷은 레이아웃만(층 수 · 부품 위치/회전/면 · 트랙 · 경로 · 채우기 사각형 · 비아 · 전력 리포트) µm 정수로 담음 — 약 300 KB.
- 속도: 넷 연결 판정이 동박 조각이 많을 때 2 mm 격자로 이웃끼리만 비교(래츠네스트 ~2배), DRC는 같은 넷 쌍을 먼저 건너뜀(~2배). 예제 불러오기 약 2.7 s.
- 저장소 `examples/dadu-8L/`: 같은 보드의 KiCad 파일과 위/아래층 화면.

## v1.72.0 양면 배치로 보드 최소화
- `board minimize --both --route`가 다층 파워스테이지 보드에서 깨끗하게 끝나도록:
  - 파워스테이지 · 입력 영역 부품은 위층 고정, 그 영역 아래층에는 부품 금지(아래층이 상 · 공급 전류 동박).
  - 그 영역 아래층은 다른 넷이 지나가면 비용 6× — 구동 넷을 먼저 까는 첫 단계에도 적용(신호선 하나가 상 동박을 두 동강 내던 문제).
  - 다층 + 파워스테이지 보드는 배선 전에 아래층 GND 동박면을 빼서, 아래층 부품 GND 패드도 처음부터 평면 비아를 받음.
  - 팬아웃: 비아를 놓기 전 정확한 간격 검사(격자 오차로 0.13 mm가 되던 DRC), 자리가 없으면 패드 안 비아, 마지막에 반경 4 mm로 한 번 더.
  - 짧은 미연결(≤ 4 mm)은 같은 층 직선 · ㄱ자 트랙으로 잇기(간격 검사 통과할 때만).
  - 결과 판정 = 미연결(평면 · 동박 포함) + DRC + 전류 폭 부족. 같은 크기에서 다른 배치 시드로 한 번 더(`--seeds 2`) 해 본 뒤 키움, 배선 시도 기본 4회(`--tries`).
  - 가장 좋은 결과로 되돌릴 때 전력 폭 리포트도 함께 되돌림.
- 결과(Dadu 8층): 100 × 65 → **85 × 55 mm**(면적 28 % 감소), 아래층 부품 48개, 미연결 0 · DRC 0 · 상 · 입력 전류 폭 모두 충족. 80.5 × 52.5 mm는 매번 1~3건 부족.
- 앱 예제 **Dadu 8층 양면 85 × 55** 추가 · 보드 스냅샷이 보드 크기 · 외곽 · 장착 구멍도 저장.

## v1.73.0 3상 인버터 게이트 드라이버 선택 (A4911 · A4918)
- `gdrv3`에 `--driver IR2104 | A4911 | A4918`. Allegro 드라이버는 칩 하나로 FET 6개 구동 — 등록된 핀 표(datasheets/pins.json)에서 핀 이름으로 연결: GHx/GLx/Sx/Cx/LSSx, VBB·VBRG(VM), VREG 22 µF, CP1–CP2 470 nF, 부트스트랩 470 nF ×3(추정 — CBOOT ≥ 20·QG/ΔV로 확인), 내장 센스 앰프 ×3(CSxP=션트, CSxM=GND, CSxO→RC→ADC, 외부 INA181 제거, 션트 ≤ 60 mV), SPI(QSPI) · STRn · ENABLE(10 kΩ 풀다운) · RESETn · DIAG(10 kΩ 풀업) · PWM ×6(같은 타이머 그룹 pwm6). 센스 출력 0.3~4.8 V라 3.3 V ADC면 경고.
- A4918은 핀 표가 없어 IR2104 ×3으로 대신 만들고 경고(전체 데이터시트 필요).
- 부품 후보에서 A4911/A4918을 고르면 gdrv3를 지정 부품으로 바꾸지 않고 드라이버만 바꿈(FET·션트 유지). AI 모드 지시문에 같은 내용.
- 풋프린트 생성기: QFP 노출 패드(LQFP-48-1EP → 리드 48 + 패드 49), 패키지 이름의 피치(P0.5mm) · 본체 · EP 크기 사용 — 이전엔 49핀을 52로 올려 번호가 어긋남.
- `scripts/pcbrun.cjs --param gdrv3.driver=A4911`.
- 알려진 문제: Dadu 4층 양면 85 × 55에서 A4911 배선이 아직 미연결 9~20개(게이트 배선 집중 · +5V/+3V3가 고전류 넷으로 잡힘) — 다음 작업.
- 6층: 모터 공급이 전원 평면이면 두 번째 GND 내층을 로직 레일(+3V3) 평면으로(8층과 같은 규칙, 이전엔 8층 이상만) — 스택 신호 · GND · 신호 · +12V · +3V3 · 신호. A4911 · 6층 양면 90 × 60: 미연결 4 · PH_W 5.29 mm(필요 6.14).

## v1.73.1 A4911 전체 데이터시트 반영 (A4911-1 Rev. 11)
- 핀 표: 단자 표와 48핀 + PAD 모두 일치 확인(pins.json에 출처 기록).
- 부트스트랩: "Bootstrap Capacitor Selection" CBOOT = 20 × QGATE / VBOOT — FET 최대 Qg(IAUC60N04S6N050H 17 nC · IPG20N04S4L-07 50 nC, 미상 60 nC) × 병렬 수, VBOOT = VREG 기본 8 V, ×1.5 여유 → 다음 표준값(Dadu 68 nF), 25 V.
- VREG: CREG ≥ 40 × CBOOT(정현파 구동) 그리고 데이터시트 특성 조건 22 µF 이상, 세라믹 25 V.
- 센스 앰프: CSxO는 OOS 기준 → OOS도 MCU ADC에 연결. 3.3 V ADC면 초기화에서 SAO = 11(VOOS 1.5 V) · 이득 20으로 0.7~2.3 V(±20 A, 2 mΩ) — 경고에 계산값 표시.
- A4911 센스 입력 켈빈 연결(데이터시트 레이아웃 권장 — CSxP/CSxM 독립 · 길이 맞춤): CSxM을 상별 넷 `PH_x_SNSM`으로 분리하고 0 Ω 넷 타이를 션트 GND 패드 바깥 옆에 고정(파워스테이지 매크로). 이전엔 CSxM을 GND에 붙여 0.5 mm 피치 핀에 비아 자리가 없어 미연결.
- A4911 · 8층 양면 결과: 85 × 55 미연결 2 · PH_W 5.49 mm, 90 × 60 미연결 3 · 전류 폭 모두 ✓ · DRC 0.
- A4911 저속 핀 분리: CSxP(`PH_x_SNSP`) · LSSx(`PH_x_LSS`)도 0 Ω 넷 타이로 션트 노드에서 독립 연결(데이터시트: CSxP/CSxM 독립 · LSSx는 로우사이드 소스에서 독립). 20 A 션트 노드는 FET · 션트에만 닿아, 전력 넷을 먼저 깔 때 A4911 핀 줄을 막지 않음. GND 핀(6 · 9)은 노출 패드로 몸체 아래 짧은 트랙(데이터시트: GND 두 핀과 패드를 칩 가까이에서 연결).
- 결과(8층 양면): 85 × 55 미연결 3 · DRC 0 · 전류 폭 모두 ✓, 90 × 60 미연결 4.
- 고정된 단일 칩 게이트 드라이버의 전용 핀 넷(부트스트랩 · RC 필터 · VREG · 차지펌프 · 풀업, 수동 부품 하나만 연결)은 배치 가중치 8 — 반대쪽 20 A 상 넷에 끌려 FET 옆(드라이버에서 25 mm)으로 가던 문제.
- 결과(A4911 · 8층 양면 90 × 60): 시드 1 미연결 1(PH_U_SNSP) · DRC 0 · 상/입력 폭 9.86 mm 이상, 시드 31677 미연결 1 · 시드 7920 미연결 1(PH_VREG).
- CSxP · LSSx 넷 타이도 A4911 핀 옆으로 끌어옴(가중치 8, 0 Ω 포함) — 넷 타이에서 션트까지는 전류가 없는 켈빈 선이라 측정점은 션트 패드 그대로. 결과(90 × 60, 시드 6개): 미연결 0~3, 시드 31677 미연결 0이나 PH_V 4.81 mm, 시드 47515 미연결 1(PWM 입력) · 전류 폭 모두 ✓.

## v1.74.0 Dadu 기본 게이트 드라이버 → A4911
- Dadu 제품 프로필의 3상 게이트 드라이버 블록이 `gdrv3 --driver A4911`로 시작(부품 후보도 A4911 · A4918이 먼저). IR2104로 하려면 `impl gate gdrv3 --driver IR2104`.
- 앱 예제 **Dadu A4911 · 8층 양면 90 × 60** 추가(DRC 0 · 상/입력 폭 충족 · 남은 연결 1곳 PH_INL_U U4.9 → U7.19는 KiCad에서 수작업 — `examples/dadu-8L-a4911/README.md`).
- 보드 스냅샷 메타에 드라이버 기록(`meta.driver`) — 이전 예제(8층 100 × 65 · 양면 85 × 55)는 IR2104로 그대로 복원.
- `scripts/pcbrun.cjs`로 IR2104 시작점을 재현하려면 `--param gdrv3.driver=IR2104`.

## v1.74.1 회로도에서 부품을 누르면 데이터시트
- 2단계 회로도(및 보드와 나란히 보기)에서 부품 심볼을 누르면 오른쪽 **데이터시트** 탭이 그 부품으로 열림(`dsOpen(ref)`).
- 정리된 데이터시트 페이지(datasheets/db)가 있으면 그 페이지, 없으면 라이브러리 정보(제목 · 제조사 · 패키지 · 제조사 PDF 링크 · 주요 사양 · 핀 표 · 핀 출처).
- 아래에 **이 회로에서의 연결**: 누른 부품의 핀 번호 · 이름 · 넷, 같은 부품 번호를 쓰는 참조 목록.

## v1.75.0 전원 토폴로지 (IC별 · 유닛별)
- 1단계 시스템 다이어그램에 **전원 토폴로지** 탭(콘솔 `power [ic|unit]`). 위 → 아래로 입력 → 레일 → 레귤레이터 / 보호 FET → 하위 레일, 레일마다 합계 전류 · 전력과 부하 목록.
- **IC별**: 레일에서 전류를 쓰는 IC(전형 전류), 모터 브리지(0.7 × 상전류), 커넥터(외부 부하, 미추정). **유닛별**: 같은 부하를 시스템 블록(아키텍처 블록 이름, 없으면 기능 영역)으로 묶고 유닛 합계 전력.
- 레귤레이터: 입력 전류 · 손실 · 효율 — LDO (Vin − Vout) · Iout, 벅 Pout · (1/0.88 − 1). 벅 출력은 스위치 노드 → 인덕터 → 레일로 찾음. 같은 전압 두 레일 사이 FET/다이오드는 보호 · 스위치. 게이트 · 감지 넷(VIN_PG 등)은 레일에서 제외. CAN 트랜시버는 VCC(높은 레일)에서.
- 보드가 없으면 회로 계획으로 만든(배치 전) 보드로 계산. 전류 추정표에 LM317 · LM1084 · TPS7B8x 등 LDO 추가.
- 예(Dadu): KL30 → Q1 역접속 보호 → +12V(모터 14 A · A4911) → TPS54331 벅 +5V(CAN) → AMS1117 +3V3(TC364 · 감시) / LM317 +9V(홀 센서, 외부), 입력 약 171 W · 레귤레이터 손실 약 1.0 W.

## v1.76.0 입력단 옵션 — IGN(KL15) · 저전압 차단 · 로드덤프
- `pwr_in` 블록 새 파라미터 (`set pwr_in <키> <값>` 또는 말로 "IGN 추가", "저전압 차단 6V", "로드덤프 보호")
  - `ign 1`: IGN 단자(HDR-1x2) → 양방향 TVS → 33 kΩ / 10 kΩ 분압(12 V → 2.8 V) → 10 nF 필터 → BAT54S 클램프(GND · +3V3) → `IGN_DET`(MCU irq 입력, TC364는 ERU 핀으로 배정 → 웨이크업)
  - `uvlo auto | <정지 V>`: 입력 레일에서 도는 TPS54331 벅의 EN 풀업 대신 분압. TI 식 Ren1 = (Vstart − Vstop) / 3 µA, Ren2 = 1.25 V / ((Vstop − 1.25) / Ren1 + 4 µA), E96 반올림. auto = 12 V계 6.0 V 정지 / 7.0 V 재시작(332 kΩ / 68.1 kΩ), 24 V계 0.6·Vin 정지 / +2 V 재시작. 정지 ≤ 3.5 V 또는 재시작 ≥ Vin이면 경고 후 풀업 유지
  - `tvs loaddump`: 입력 TVS를 SMBJ26CA(12 V계 · 36CA 24 V계 · 58CA)로, 역전압 보호 앞단 `VIN_RAW`에 둠. 양방향이라 역접속에도 도통 안 함. ISO 16750-2 중앙 억제(Test B) 로드덤프 전제 — 미억제면 SM8S급 필요
- 요구사항 문장에 IGN · KL15 · 점화 / 저전압 · 약전압 · UVLO (뒤에 숫자 V면 정지 전압) / 로드덤프가 있으면, 해당 파라미터가 기본값일 때 회로 생성에서 자동으로 켬(계획 자체는 바꾸지 않음)
- FPGEN에 실제 SMB(DO-214AA) · SMC 풋프린트 추가(이전엔 SMA로 대체)

## v1.77.0 안전 메커니즘 — 안전 목표(SG)별 · 블록별 보기
- 시스템 다이어그램의 **안전 메커니즘** 탭 (`safety map [sg|block]`). SG별(감지 → 판단 → 구동·차단 흐름 카드)과 블록별(행 = 블록, 열 = SG, 마지막 열 = 보호 회로 · 다른 목표용) 전환. [엑셀 저장]은 SG별 메커니즘 · 블록×SG 두 시트
- `src/core/safemech.js` (`SAFEMECH`): 블록 역할 판정(위치 센서 · 전류·전압 감시 · 온도 · 센서 · 게이트 드라이버 · 파워 스테이지 · 출력 스위치 · MCU · 전원 감시·SBC · 센서 전원 · 전원 입력 · 통신)과 역할별 메커니즘 카탈로그
  - 분류: 범위·타당성 · 리던던시·교차 비교 · 전류 감시 · 리드백·진단 · 전원 감시 · 외부 감시 · MCU HW · MCU SW · 통신 · 차단·세이프 스테이트 · 보호 회로
  - 예: 홀 코드 범위(000·111) · 전이 순서 · 속도 타당성 / 상전류 영점·포화 · Σi ≈ 0 · 션트 vs VDS(이종) · HW 과전류 / NTC open·short · 변화율 · 열 모델 비교 / A4911 DIAG · SPI 진단 리드백 · ENABLE 차단 · 차단 경로 기동 테스트 / 락스텝 · ECC · 클럭 · SMU / PFM 워치독 · BIST · ADC 자가 진단 · 이중 저장 · MPU 파티셔닝 · 세이프 스테이트 절차 / E2E · 타임아웃
  - 회로를 보고 적용: 드라이버 품번(A4911/A4918 SPI · VDS), 락스텝 MCU(TC3xx 등), 감시 IC 이름, UVLO · 로드덤프 · IGN 옵션. 필요한 넷이 없으면 "회로 추가 필요"(예: 9 V 홀 센서 전원 감시 ADC)
- SG 매핑: SG 경로 블록 × SG 종류(actuation · thermal · data …)에 맞는 메커니즘. SG ASIL보다 높은 등급에서 필요한 것은 흐리게(선택). 블록별 최단 검출 중 최악 + 최단 반응 vs FTTI, 블록 DC(최댓값, 전형값) vs ASIL 목표(A 60 · B 90 · C 97 · D 99 %), 메커니즘 없는 블록 경고
- Dadu 기본 안전 목표(`sg defaults dadu`): SG1 의도하지 않은 구동·역회전 B/100 ms, SG2 과전류·과열 화재 B/500 ms, SG3 상태 잘못 보고 A/1000 ms

## v1.77.1 설명서 갱신 · 전원 토폴로지 · set 명령 수정
- docs/manual.html을 v1.77 기준으로 갱신: 새로 바뀐 점 · 부품 후보 순위 · 전원 토폴로지 · 안전 메커니즘 · 회로 생성 전 점검 · 데이터시트 보기 · 모터 구동/A4911 · 입력단 옵션 · 패키지 축소 · 대전류 보드(전류 폭 · 파워스테이지 · 영역 · 8층 · 양면) · fix/PathFinder/gloss · Dadu 예제 3종 · STEP · KiCad 심볼 · 명령어 요약 · FAQ. 그림 10장 추가(docs/img).
- 전원 토폴로지: 신규 설계 중 열려 있던 다른 보드(예제)가 아니라 지금 회로 계획으로 그림(부품 구성 보기와 같은 규칙).
- `set <블록> <키> <값>`: 회로 블록 종류 이름을 그대로 먼저 찾음(`gdrv3`가 끝 숫자를 잘라 `gdrv`로 찾던 문제), HW 블록 ID(`set gate driver A4911`)도 받음.

## v1.78.0 열해석 — 회로 손실 자동 입력 · 내층 동박 확산
- 회로 생성기가 계산한 부품 손실(`ctx.part … P`)이 보드 부품(`c.P`)으로 넘어감 → 열해석 부품 전력이 처음부터 채워짐(② 머리 "회로 손실 N개 자동", [회로 손실로 채우기]). 출처: FET 전도 손실(정격 상전류 기준) · 레귤레이터(LDO (Vin−Vout)·I, 벅 효율 88 %) · 션트 I²R · 인덕터 · 다이오드 · IC 전형값(MCU · 드라이버 · 트랜시버).
- 버그: 부품 추가가 `buck` 정보를 버려 벅 손실이 0이던 문제(TPS54331 → 0.28 W).
- 하프브리지 · 듀얼 2-FET 패키지 손실: 한 레그의 상 · 하 FET는 번갈아 도통하므로 FET 하나 전도 손실 × 1.1(데드타임 · 스위칭) — 이전 ×2는 과대.
- 내층 동박: 내층마다 피복률(평면 = 인셋 보드 면적 − 다른 넷 비아 · 도금 홀 안티패드, 내층 신호 = 트랙)을 구하고 k_Cu · 두께 · 피복률을 가까운 외층의 면방향 전도에 더함(`SIM.thermalSolve2` grid.inT / inB). ① PCB 구조에 내층 두께(기본 1 oz)와 포함 여부. 외층 동박 기본값은 보드 동박 무게(모터 보드 2 oz).
- 확인(Dadu A4911 8층 90 × 60, 자연대류 · 25 °C · 하우징 없음, 12.5 W): 내층 제외 최고 169.8 °C → 포함 122.7 °C. 최고 Tj는 역전압 P-FET Q1(SQD50P04 · 20 A에서 3.6 W) 194 °C.

## v1.79.0 전류 프로파일 → 과도 열해석
- 열 탭 ⑤ **전류 프로파일 (시나리오 과도 해석)**: 줄마다 `시간 s, 상전류 A, 듀티 %`(직선 보간, 같은 시간 근처 두 줄 = 계단). 시나리오 예: 기동 → 정격 → 정지 · 정격 연속 10분 · 피크 연속 10분 · 정격 → 구속 5 s → 차단 · 펌프 반복(30 s ON / 30 s OFF × 5). 격자 70 / 100 / 140칸.
- 손실 스케일: 회로 생성기가 부품에 손실 종류를 표시(`lk`) — 상전류(브리지 FET · 2-FET 패키지 · 상 션트 · DC 모터 FET) ×(I/I0)², 배터리 전류(역전압 FET) ×(I·D/100/I0)², 그 밖 고정(MCU · 레귤레이터 · 게이트 드라이버 · 트랜시버). FET 0.02 W는 고정. I0 = 모터 블록 전류(B.lossI0). 표시 없는 보드는 설명으로 추정.
- `SIM.thermalTransient`: 정상 해석과 같은 2-시트 회로망(내층 포함) + 열용량(FR-4 ρc 2.0 MJ/m³K · 구리 3.45 MJ/m³K × 외층 · 내층 두께 × 피복률), 후진 오일러 · 매 단계 복사 재선형화 · 이전 해로 CG 웜스타트. 시간 간격은 변화점에서 20 ms로 시작해 1.3배씩(최대 전체/260).
- 정션: 보드 자리 온도 + θJB·P(t)를 1차 지연 τ = θJB × 패키지 열용량(본체 체적 × 2.0 MJ/m³K)으로 추종. 상부 방열(TIM · 하우징) 부품은 열용량을 가진 정션 노드.
- 결과: 최고 Tj(부품 · 시점) · 최소 마진 · Tjmax 초과 시간 · 보드 최고 · 발열 에너지, 시간 그래프(상위 5개 Tj · 보드 최고 · Tjmax 선 · 상전류/듀티 띠), 부품 표, CSV.
- 확인(Dadu A4911 8층, Ta 25 °C, 자연대류): 피크 연속 10분 Q1 192.8 °C(정상 해석 194 °C에 수렴) · 기동(20 A · 3 s) → 정격(10 A · 60 %) → 정지 최고 Q1 76.6 °C @ 3 s · 구속 5 s Q1 107.8 °C · 펌프 반복 Q1 80.7 °C. 계산 5–10 s.

## v1.80.0 상시 / 피크 전류 — 시스템 설계 질문 · 회로 · PCB 패턴 · 비아
- 모터 블록(`gdrv3` · `hbridge`) 파라미터: `i` 상시(연속) 전류 · `ipk` 피크(기동 · 구속 · 과부하, auto = 상시, `x2` · `x4`도 됨) · `tpk` 피크 지속 시간 s(기본 2).
  - 손실 · 발열 · 상시 패턴 폭은 `i`, MOSFET 정격(피크 > 연속 정격이면 SOA 확인 경고) · 션트 값(피크에서 앰프 범위: A4911 60 mV · INA181 45 mV) · 단자(피크 > 30 A 또는 상시 > 15 A면 7.62 mm) · 피크 패턴 폭은 `ipk`/`tpk`.
  - 회로가 넷마다 상시 전류(`B.netCurrent`)와 피크(`B.netPeak` {I, t})를 기록 — 상 · 션트 · VM · 입력 · GND 귀환.
- 시스템 설계: Dadu 질문이 "상시 상전류"(10 / 20 / 40 / 80 A) · "피크 상전류"(상시와 같음 · ×2 · ×4 또는 숫자) · "피크 지속"(2 / 10 / 30 s 또는 숫자)로. 일반 모터 설계는 요구사항에 상시 · 피크가 없으면 "모터 전류" 질문(상시 10 A · 피크 40 A 2초 등). 문장 해석: "상시 · 연속 · 정격 N A", "피크 · 최대 · 기동 · 구속 N A", "N초 · N s · N ms"(`NEWPROJ.motorCurrents`). AI 지시문에도 세 값.
- 패턴 폭(`CURRENT.needWidth`): 상시 IPC-2221 폭(ΔT 20 °C, 모터 보드 2 oz)과, 상시 온도 상승 + 피크 동안의 온도 상승 ≤ 피크 한도(기본 40 °C)를 만족하는 폭 중 큰 값. 피크 상승 `peakRise` = I²ρt / (A · (A·ρc_Cu + w·δ·ρc_FR4)), δ = √(π·α·t)/2(FR-4로 스며드는 유효 깊이, 보드 두께 절반 상한) — 측면 확산 · 대류 무시(보수적). 예(2 oz): 상시 10 A만 2.36 mm, + 피크 40 A 2 s → 4.44 mm, 10 s → 7.6 mm, 30 s → 12.8 mm, 40 A 연속 → 16 mm.
- 전력 동박 보고서(`route` · `report`): 넷마다 상시 · 피크 끝 온도 상승. 새로 **내층 평면**(단면 ≈ 보드 짧은 변 ½ × 층 수, 내층 IPC)과 **단자 비아** 검사 — 전류 경로 부품(브리지 · 역전압 FET · 션트 · 전력 단자)마다 2.5 mm 안 비아가 층을 바꾸는 몫(위 + 아래 동박이면 아래 몫, 평면 넷은 위층 경로가 있으면 ½)을 나눔. 비아 상시는 IPC 트랙식(π·드릴 × 도금 25 µm), 피크는 양 끝이 동박에 붙은 짧은 막대(ΔT = I²ρL²/(8kA²), 열 시정수 수 ms). 관통 리드 단자는 리드가 전류를 나름. 부족한 단자에는 0.6/0.3 mm 비아를 그 넷의 동박 안에 더 박고(`stitchLayers` rects · 같은 층 → 평면) 다시 검사.
- 전력 패드 안 비아 0.45/0.2 → 0.6/0.3 mm(피치 1.1 mm).
- 동박 채움 조각 합집합으로 비아 자리 판정(이전엔 조각 하나에 비아가 통째로 들어가야 해서 잘게 채운 동박에 비아를 못 넣었음).
- 패키지 축소: 션트는 상시 손실과 함께 피크 전력이 단시간 과부하(정격 × 2.5, 5 s 이내) 안일 때만 줄임 — 10 A / 40 A 2 s면 1206이 아니라 2010.
- 과도 열해석 시나리오가 피크 전류 · 지속 시간을 씀(기동 피크 → 상시 · 구속 피크 → 차단 · 상시 중 피크 반복).

## v1.80.1 미세 피치 핀 탈출 순서
- 원인 분석(Dadu 10 A / 40 A 시드 23): 필요 폭이 6.14 → 4.44 mm로 줄어도 배선 공간은 그대로 — 전력 트랙은 원래 3 mm 상한으로 깔리고 나머지 폭은 배선 뒤 동박 채움이 메움. 남은 미연결 두 곳은 전력과 무관: PH_SDO(A4911 SDO ↔ TC364 P11.3, 둘 다 0.5 mm 피치)는 SCK · SDI 사이 핀이라 이웃이 먼저 배선되며 양쪽 핀 앞을 막아 트랙 · 비아 0, PH_V_LG는 파워스테이지 안 혼잡.
- `route` 순서: 같은 등급(전력 · 고속 · 아날로그 · 일반) 안에서 미세 피치 행(≤ 0.66 mm, 패드 8개 이상)의 연속 신호 핀 구간 깊이(구간 끝 0, 한 칸 안쪽 1 …)가 큰 넷부터 → 가운데 핀이 먼저 곧게 탈출(`cliFineDepth`). 로그 "미세 피치 핀 탈출 순서: 가운데 핀부터 N개 넷".
- 결과(같은 설정): 시드 23 미연결 2 → 1, 시드 11 미연결 5 → 0 · DRC 0 · 폭 · 비아 · 평면 통과 → 예제 **Dadu A4911 상시 10 A · 피크 40 A**를 이 보드로 교체(손 배선 없음). 시드 3 · 99 · 47515는 3–5로 시드에 따라 갈림.

## v1.81.0 진단 임계값 — 부품 공차로 HW 진단 임계 산출
- 안전 메커니즘 탭 세 번째 보기 **진단 임계값**(`safety thr`, 엑셀 저장에 "진단 임계값" 시트). `src/core/diagthr.js`(DIAGTHR).
- 회로에 실제 있는 부품으로 측정 체인을 만들고 공차를 겹침: 저항 초기 공차(Yageo RC…F = 1 %, 설명의 "(1 %)", 없으면 기본) + TCR × 온도 범위, NTC R25 · B 공차, 션트 공차 · TCR, A4911 센스 앰프(게인 ±1.6 % · 드리프트 30 ppm/°C, 오프셋 ±1 mV / ±75 mV · 드리프트 — 데이터시트), ADC TUE, VAREF(+3V3 LDO ±2 %, NTC처럼 비율 측정이면 상쇄), 비교기 · 감시 IC 임계 범위.
- 계산: 최악 조합(EVA, 모든 파라미터 모서리) + RSS. 정상 범위(정상 동작 중 읽힐 수 있는 값) 밖에 여유(기본 5 %)를 두고 권장 임계값, 그 임계에서 실제로 판정되는 범위, 여유와 조언.
- 대상: VBAT UV/OV(분압 → ADC, 풀스케일 넘으면 하단 저항 E24 추천) · NTC 디레이팅/정지(설정 = 한계 − 최악 오차, ADC 코드) · NTC 단선/단락(ADC 범위) · 상전류 SW 과전류(영점 보정 매 PWM / 기동 1회 선택, CSA 출력이 ADC 안인지) · Σi ≈ 0 임계 · A4911 OCT(VOCT = (n+1)·0.3 V, IOCT = VOCT/(Rs·Av), 피크 위 최소 n) · VDS 단락(VTH/VTL n × 50 mV, RDS(on) −40 °C 전형 × 0.75 ~ 150 °C 최대 × 1.75, 오프셋 ±150/300 mV) · MCU 전원 UV(TPS3823 vs LDO · MCU 최소) · 외부 워치독(tWD vs 가장 짧은 FTTI) · 입력 UVLO(TPS54331 EN 분압 재시작 · 정지 범위) · IGN 켜짐/꺼짐 보장 전압(분압 + CMOS VIH/VIL, 상단 저항 추천) · A4911 VREG/부트스트랩 UV · 과열.
- 사양 출처 표시: DS(A4911-1 Rev. 11 · Murata NCP18XH103F03RB) / 가정(TPS3823 · TPS54331 범위 · TC3xx TUE ±4 LSB · CMOS 임계 · RDS 온도 계수) — 가정값은 데이터시트 최소/최대로 바꿔야 함. 화면 위 칸에서 온도 범위 · 저항 공차 · TCR · 션트 공차 · 여유 · 정상 VBAT · 보드 온도 한계 · ADC TUE를 바꾸면 다시 계산.
- Dadu A4911 10 A / 40 A 결과: SW 과전류 44.8 A(판정 41.9–47.7 A) · OCT = 3(51.6–74.5 A) · VTH/VTL 0.55 V(46–228 A, 단락 보호 전용) · NTC 디레이팅 97.3 °C / 정지 116.5 °C 설정 · Σi 임계 5.9 A. 점검 4: VBAT OV 판정이 ADC 풀스케일 18.3 V에 닿음(하단 22k → 16k) · IGN 켜짐 보장 10.4 V > 9 V(상단 33k → 24k) · 외부 워치독 1.1–2.3 s ≫ FTTI 100 ms · TPS3823 하한(가정)이 MCU 최소보다 낮을 수 있음.
- 예제 보드 복원 시 스냅샷의 모터 스테이지 설정(드라이버 · 피크)을 블록 다이어그램에도 넣음 — 이후 편집으로 회로를 다시 만들어도 유지.

## v1.82.0 ELD only 제품 프로필 — Dadu 기반 솔레노이드 H-브리지 (A4911)

- 제품 프로필 `eld` (`PRODUCTS.T.eld`, 감지 `eld` · `eld only` — `dadu`가 같이 적혀도 ELD가 먼저): pin(12 V · IGN · 3핀 입력) · sbc · mcu(TC364) · canbus · canx · gate(hbridge, A4911) · inv(MOSFET ×4) · isense(VBAT 감시) · ptemp(NTC 1개) · dbg · conn. 홀 · 센서 전원 블록 없음.
- 질문: 상시 전류(7/10/15 A) · 피크(20 A · 숫자 입력) · 피크 시간(2 · 0.5 · 10 s · 숫자) · FET 패키지 · CAN-FD 속도 · 안전 등급. 후보: 게이트 드라이버 A4911 · IR2104S · DRV8702-Q1 · DRV8703-Q1 · A3941 · TLE7182EM.
- `pwr_in` 새 파라미터 `conn`: `sep`(기존: 전원 2핀 + IGN 2핀) · `combo`(ign=1일 때 BAT · IGN · GND 3핀 하나, 전류 등급 단자 TERM-3).
- `hbridge` 새 파라미터 `driver`(IR2104 · A4911 · A4918), `load`(motor · solenoid), `out`(출력 단자 이름). A4911이면 `allegro3`가 A·B 레그만 쓰고(레그별 션트 · 켈빈 넷 타이 · 센스 앰프 ×2), 미사용 C 레그는 HC · LC · SC · LSSC · CS3P/M → GND, GHC · GLC 개방, CC에 100 nF(노드 고정). 데이터시트: POR · 전송 오류 · 과열 외 모든 진단은 마스크 가능 → VC · CHO · CLO · OC3 마스크 안내.
- 안전 목표 기본값 `SGARCH.defaults('eld')`: SG1 의도하지 않은 체결·해제(B, 100 ms) · SG2 과전류·과열(B, 500 ms) · SG3 상태 오보고(A, 1 s). 세 목표 모두 FTTI 안.
- 진단 임계값: H-브리지(션트 2개)는 3상 합 Σi 비교를 만들지 않고 제목을 "레그(부하) 전류"로. 나머지(CSA 범위 · OCT · VDS · NTC · IGN)는 A4911 그대로.
- 시스템 설계 템플릿 칩 "ELD only" 추가. 부품 후보에서 A4911/IR2104를 고르면 hbridge 드라이버도 바뀜.
- 예제 `eld6` (`src/app/sample-eld6.js`, 열기 화면 "예제: ELD only (A4911 H-브리지)", `examples/eld-6L-a4911-7A20A/`): 6층 80 × 55 mm, 시드 1 — 미연결 0 · DRC 0 · 전력 폭 · 비아 · 평면 모두 통과.
- 배치 수정: 전력단 매크로(2-FET 패키지)가 입력 단자 · 역접속 FET · 모터 단자를 장착 구멍 위에 놓던 문제 — 겹치면 영역 안 · 다른 매크로 부품과 겹치지 않는 가장 짧은 x/y 이동으로 비킴. 맨 위 션트 위로 2.5 mm를 비워(`shRoom`) GND 비아 자리를 남김.
- 전력 패드 안 비아: 같은 넷의 작은 팬아웃 비아(0.45/0.2)가 이미 패드 안에 있으면 그 자리를 0.6/0.3으로 키움(그 비아에 붙은 트랙은 그대로 연결), 피치 1.1 → 0.9 mm(1.8 mm 패드에 2개).

## v1.83.0 ECU 커넥터 하나 — Molex MX150 방수 직각 PCB 헤더

- `pwr_in --conn ecu`: 회로를 다 만든 뒤 외부 커넥터(전원 입력 · IGN · 부하 출력(hbridge · gdrv3 · dcmotor · bldc) · CAN)를 차량용 ECU 커넥터 하나로 합침 (`ecuConnector`).
- 부품: Molex MX150 방수 직각 헤더 2열(34830 계열), 맞물림 피치 3.50 mm, 1.5 mm 단자, 접점당 최대 정상 전류 15 A, IP67/IP69K, −40…125 °C (Molex MX150 선택 가이드). 상대: MX150 2열 리셉터클 33472 계열.
- 접점 수: 신호마다 max(1, ⌈상시 / (15 A × 0.8)⌉, ⌈피크 / 15 A⌉) 병렬 → 합계 이상인 표준 크기(4 · 6 · 8 · 12 · 16 · 20). ELD(7 A / 20 A): BAT ×2 · GND ×2 · ELD+ ×2 · ELD− ×2 · IGN · CAN_H · CAN_L · NC = 2×6.
- 품번 `0348301201`은 계열 규칙(0348300801 = 8핀)으로 추정. 풋프린트 `MX150-2x<n>-RA`는 가정 치수(3.50 mm 격자, 구멍 1.4 mm, 패드 2.3 mm, 몸체 깊이 22 mm) — 출도 전 Molex 34830 도면으로 확인.
- ELD only 프로필 기본값이 `conn: 'ecu'`로 바뀜(3핀 + 2핀 따로는 `conn: 'combo'`).
- 핀 배치: 열(안쪽 + 바깥 핀) 단위 — 병렬 접점이 필요한 전력 신호는 한 열을 통째로(다른 넷이 사이에 없음), 단일 신호는 둘씩, CAN_H/CAN_L은 한 열. 열 순서: 전원 · GND → 작은 신호 → 부하 출력(전력단 쪽 끝).
- 배치 매크로(ECU 커넥터): 커넥터를 전력단 영역 아래 가장자리에 몸체(맞물림 면)를 보드 끝으로, 접점은 가로로; 브리지 열은 그 위, 부하 열 바로 왼쪽에 세워 위상 패드가 위로 올라가는 부하 동박을 향함(가장 오른쪽 부하 열의 FET가 맨 위). 역접속 FET는 BAT 열 바로 위. 드라이버는 열 왼쪽, 다른 매크로 부품과 겹치면 위아래로 비키고 자리가 없으면 어닐러에 맡김.
- 예제 `eld6`을 ECU 커넥터 판으로 다시 만듦(6층 80 × 55, 시드 2): 미연결 0 · DRC 0 · 전력 폭 HB_A 5.38 / HB_B 3.68 / BAT 15.6 mm(필요 2.3) · 비아 · 평면 통과.

## v1.84.0 회로 → PCB 다음 버튼 · 빠른 배치·배선 / 원안대로 배치·배선

- 2단계 회로도 화면 오른쪽 아래에 **[다음: PCB 설계 →]** (시스템 다이어그램의 [다음: 회로 생성 →]과 같은 자리 · 모양). 회로가 있고 회로 안 고르기 중이 아닐 때만 보이고, 누르면 3단계로 가서 PCB 설계 시작 창이 열림(이미 배치된 보드면 [PCB로 →]).
- 3단계 PCB 설계 시작 창의 버튼 두 개:
  - **빠른 배치·배선**: 같은 조건에 배치 반복 절반(`--effort 0.5`), 배선 rip-up 3회 · 협상 배선 4라운드 · 20초 · 사후 최적화 생략(`--rounds 3 --pf-rounds 4 --pf-time 20 --no-gloss`). 크기 '최소화'는 반복 배치가 많아 '자동'으로 대신. ELD 80 × 55 6층 시드 3개: 배선 단계 11.9 s + 협상 3.1 s (원안 41.7 + 12.6 + 사후 최적화 38.8 s) · 전체 85–115 s (원안 130–150 s) · 미배선 0–2.
  - **원안대로 배치·배선**: 창의 조건 그대로 전체 품질(기존 [PCB 설계 시작]).

## v1.85.0 배선 속도 — 고정 비용 · 막힌 핀 조기 판정 · 사후 최적화 선택

ELD 80 × 55 6층(넷 62) 헤드리스 기준 route 67 s → 14 s(같은 결과: 미연결 0 · DRC 0). 앱(UI 갱신 포함) 3개 병렬 실행 130–150 s → 38–46 s.

| 원인 | 전 | 후 | 조치 |
|---|---|---|---|
| `prepare()`의 가장자리 띠(edgeBand) | 10.5 s | ~0 | 모서리 R 외곽(점 수십 개)에서 전 셀 × 전 변 segDist를 하던 것을 변마다 그 변 주변 셀만 방문 |
| 실패한 A* 탐색 (막힌 핀) | 13 s (실패 32회 × 60만 셀) | 3 s | 탐색 전 양쪽 끝에서 4,000셀 플러드로 닫힌 영역인지 확인(`sealLim`) — 닫혀 있으면 즉시 실패 |
| 전력 폭 측정 `bottleneck` | 14.9 s | 0.2 s | 격자 0.1 → 0.2 mm, 넷·층마다 하던 `prepare`를 한 번(`bottleneckPrep`, `o.P`)으로 |
| 사후 최적화 gloss | 17.8 s | 0 (선택) | route는 기본 생략, `route --gloss` 또는 `gloss` 명령 · 도우미 칩 [비아 줄이기]. PCB 시작 창 [원안대로]는 포함, [빠른]은 생략 |
| 평면 스티치 비아 `stitchLayers` | 4 s | 1.2 s | 격자 0.2 mm |

- 2단 격자(미세 피치 주변 0.1 · 그 밖 2셀 보폭)도 넣었으나(`coarse:true`, 실험) 이 보드에서는 실패 탐색이 지배적이라 이득이 없고 미배선이 1개 늘어 기본 꺼짐.
- 남은 시간: 배선 6.5 s(rip-up 라운드마다 `prepare` 재도장 ≈ 0.5 s) · 래츠네스트 · DRC · 전력 동박.

## v1.86.0 병렬 처리 (Web Worker) · 증분 그리드

- **증분 그리드 `prepareFast`**: rip-up 라운드와 사후 최적화가 매번 보드 전체를 다시 도장하던 것을, 고정 요소(패드 · 외곽 · 구멍 · 고정 동박 · 팬아웃 비아 · 핀 레인 · 탈출 링 · 회랑)는 한 번만 그려 두고(`cache`) 자동 배선 동박만 다시 칠함. 사후 최적화 17.8 → 3.4 s, 배선 6.5 → 4.3 s (ELD 6층).
- **워커**: 페이지의 `script[data-w]`(pcb-core · autoroute · pcbedit)를 Blob으로 묶어 Web Worker를 만듦. `AUTOROUTE.pack/unpack`이 보드를 순환 참조 없는 평면 복사본으로 넘기고, `prepare({region})`이 워커의 탐색을 띠 안으로 가둠(밖 셀 전부 막음) — 워커끼리 충돌할 수 없음.
  - 띠 나누기 `wkRegions`: 넷 패드 + 1.5 mm가 통째로 들어가는 쪽이 가장 많아지는 자리에서 세로/가로로 잘라 K개까지. 띠에 들어가는 넷은 워커, 걸치는 넷은 본 스레드.
  - `route --par N|auto`: 일반 신호(아날로그 · 디지털)만 워커에서 먼저, 전원 · 고속과 전역 넷은 이어서 본 스레드에서 rip-up 포함. **기본 꺼짐** — 재서 보니 남은 배선 시간은 보드를 가로지르는 어려운 넷(순차적 rip-up)이 지배해 2워커로 이득이 없음(11.7 → 12.5 s).
  - `gloss --par`: 띠 안 넷은 워커(탐색 상한 12만), 전역 넷은 본 스레드. 코어 4개 이상이면 자동. 2코어 시험기에서는 동률(8.5 s).
- 워커를 만들 수 없는 환경(CSP 등)이면 건너뛰고 순차로 진행.

## v1.86.1 미세 피치 IC 주변 팬아웃 띠 2.3 mm

- 배치 정렬(legalise)에서 ≤ 0.65 mm 피치 IC와 다른 부품 사이 최소 간격 1.3 → **2.3 mm** (다층 보드; 2층은 1.3 유지). 디커플링 캡처럼 짝지어진 부품은 1.3 mm. 핀 열 양쪽에 탈출 트랙과 비아 자리가 남아 핀이 갇히지 않게.
- ELD 80 × 55 6층 시드 1–6 미배선 합계 6 → 2 (시드 1: 4 → 0). 어닐링 비용에도 같은 띠를 넣어 봤으나 전체 배치가 흐트러져 더 나빠(7/3/1) 정렬 단계에만 둠.
- Dadu 90 × 60 8층(A4911 · 10/40 A)은 시드 11·12에서 아직 4–6개 미배선 — 드라이버와 FET 열 사이에 게이트 저항 12개가 1.5 mm 간격으로 쌓여 게이트 선 12개가 그 사이를 지나야 하는 혼잡이 원인(띠와 무관). 다음 과제: 게이트 저항을 FET 쪽에 레그별로 붙이는 매크로 배치.

## v1.87.0 WebAssembly 배선 커널

- `src/route/kernel.c` → `scripts/build-wasm.sh`(clang wasm32 + wasm-ld, libc 없음) → `src/route/kernel.b64.js`(base64, 커밋됨 — 앱 빌드·테스트에 C 툴체인 불필요). 페이지 로드 때 비동기 컴파일, 워커에도 같은 모듈(`data-w`).
- 그리드마다 `WebAssembly.Memory` 하나를 갖고 그 안에 occT · occV · esc · avoid · 가장자리 띠 · A* 스크래치(gs · par · stamp · dir) · src/tgt 비트맵 · PathFinder 배열 · 인덱스 힙을 둠. JS 쪽은 같은 메모리 위의 typed-array 뷰를 보므로 병목 폭 측정 · 스티치 · PF 기록 등 나머지 코드는 그대로. 메모리는 풀(최대 3개)로 재사용(`releaseGrid`).
- 커널 둘: `astar`(막힌 핀 플러드 포함, 인덱스 이진 힙 — 중복 push 없음) · `paint`(캡슐 · 회전 사각형 후광). JS 판과 같은 비용식, 같은 결과(ELD: 32/32 · 1876.7 mm · 비아 255, JS 1876.8 · 255).
- 효과(ELD 6층 헤드리스 route): 동박 칠하기 4.3 → 0.4 s, A* 2.6 → 2.1 s(V8가 이미 빠름), 전체 11.7 → 7.0 s. 앱 3개 동시 실행 36–46 → 19–25 s. 저녁 시작 시점 130–150 s 대비 약 6배.
- WebAssembly가 없거나 CSP로 막히면(`AUTOROUTE.WASM.err`) JS 커널로 자동 — route 결과 첫 줄에 "WebAssembly 커널 / JS 커널" 표시. `route --wasm 0`은 없음(`AUTOROUTE.WASM.on=false`로 끔).

## v1.88.0 배치·배선을 백그라운드(Web Worker)에서 — "페이지 응답 없음" 해결

- 원인: `reset`(어닐링 2–7 s) · `route`(여러 초) · `gloss`가 메인 스레드를 통째로 점유 — 화면 이동 · 확대가 멈추고 브라우저가 "응답 없음"을 띄움. 배선 중간의 `cliTick`(80 ms 양보)은 있었지만 배치와 전력 후처리 · DRC · 래츠네스트는 통짜 블록.
- 구조: 콘솔의 배치 · 배선 · 사후 최적화 파이프라인을 `src/route/routejob.js`(ROUTEJOB)로 옮김 — UI 없이 `(B, a, ui)`만 받음. `pcbcli.js`의 `cliPlace / cliRoute / cliGloss`는 얇은 래퍼(`cliJob`): 실행 취소 스냅샷 · 진행 줄 · 화면 갱신만 하고, 일은 **한 개의 상주 워커**(`CLI.jobW`, 코어 스크립트 + WebAssembly를 한 번만 컴파일, 그리드 메모리 풀 유지)에 맡김.
  - 보드 → 워커: `ROUTEJOB.boardToJSON`(순환 참조 · 함수 제외, 넷 클래스 표 동봉) → `boardFromJSON`(패드 프림을 부품 패드 객체에 다시 연결 — 이걸 빠뜨리면 부품을 옮겨도 동박 패드가 안 따라와 단락 수백 건).
  - 워커 → 보드: `BOARDSNAP.save/apply`(배치 · 트랙 · 비아 · 동박 채움 · **동박면(pour)도 포함**하도록 확장 · 전력 리포트) + zones · _avoid · _nb · 래츠네스트 · DRC 목록.
  - [중지]: 워커 종료 → 보드는 작업 전 상태로 복원. 워커를 못 만들면 같은 코드를 이 탭에서 실행(`--inline`으로 강제).
- 끝난 뒤 메인 스레드가 다시 2 s를 쓰던 것도 정리: 래츠네스트 · DRC는 워커가 보낸 결과를 한 번 재사용(`PE.fresh`), 가이드라인 점검은 그 DRC를 받아 씀(`GUIDE.evaluate({drc})`), 배치 · 배선은 넷리스트를 안 바꾸므로 회로도(`SV.data`)를 버리지 않음.
- 측정(ELD 6층 reset+route 중 50 ms 간격으로 메인 스레드 지연 샘플링): 최대 끊김 3.2 s → **0.4 s**, 1 s 넘는 끊김 3회 → 0회. 결과는 동일(시드 1–3 미배선 0/0/1).
- 잡은 버그: 작업 인자의 열원 표를 `power`로 넘겨 `route --power`(전원 트랙 폭) 옵션과 이름이 겹침 → 폭이 NaN(`pwrMap`으로 변경).

## v1.88.1 열 해석 3D 표시

- 원인: 3D 보드 텍스처에는 열 지도가 그려지고 있었지만, 주황 색상표가 3D의 구리색과 같고 조명이 색을 씻어 내 온도 차가 보이지 않았음. 부품 본체는 원래 재질 그대로라 열 지도를 가림.
- 열 지도 색상표를 열화상 카메라식(파랑 → 청록 → 초록 → 노랑 → 주황 → 빨강, `HEAT`)으로. 눈금은 주변 온도가 아니라 보드 최저 온도부터 보드 · 부품 접합 최고 온도까지(보드가 주변 온도 근처에 가지 않아 한 색으로 칠해지던 문제).
- 3D: 열 해석 표시 중에는 보드 면이 자체 발광(emissive)으로 조명에 덜 씻기고, 부품 본체는 자기 온도(접합 온도, 없으면 아래 보드 최고 온도) 색으로 칠함. 표시를 끄면 원래 재질로 복원.

## v1.89.0 데이터시트 DB 업데이트

- 앱이 이름을 쓰는 부품 249종(내장 DB · KiCad 핀 · 회로 생성 후보 · 제품 프로필 · ELD 보드)을 제조사 데이터시트(또는 그 사본)를 읽어 다시 정리: **done 206 · stub 50** (이전: stub 29). 페이지마다 실제로 읽은 문서 URL(`data-src`)과 판(revision)을 적음. stub에는 빠진 항목과 이유(원문 PDF 접근 불가, 긴 MCU 데이터시트의 전기적 특성 장이 웹 추출 범위 밖 등)를 남김.
- 계열 페이지: `data-alias`(글롭)로 한 페이지가 여러 주문 코드에 연결 — 예: Yageo RC_L 저항 전체 → RC0402, MBRA340T3G/NRVBA340T3G, LM1117-Q1 주문 코드.
- 생성기: 값만 있던 칩 R/C · 션트 · 다이오드에 주문 가능한 기본 MPN(Yageo RC_L · Samsung CL · TDK CGA · Vishay WSLP). ELD 보드 45종 전부 데이터시트 탭 연결(이전 11종).
- 데이터시트에서 옮긴 핀 표 104종을 `datasheets/pins.json` → KPINS에 합침(`kicadpins.mjs --merge-only`, KiCad 일치분 유지; 2핀 수동 부품 · 핀 이름이 모호한 표는 제외).
- 대조 중 찾은 라이브러리 오류 수정: SS34(실제 SMC)를 SMA 풋프린트에 쓰던 캐치 다이오드 → MBRA340T3G(ASIL이면 NRVBA340T3G) · 존재하지 않는 TLV1117LV33/50QDCYRQ1 → LM111733/50QDCYRQ1 · 존재하지 않는 NVTR4502NT1G 자동 교체 제거(안내로) · SS14 대체 NRVB140SF(SOD-123FL, 핀 호환 아님) → NRVBA140T3G(SMA) · IAUC100N04S6N008 → IAUC120N04S6N008 · TPD2E2U06DBZR → TPD2E2U06QDBZRQ1 · GCM32ER71E226KE15L → GCM32EC71E226KE36L · SMAJ15A-Q 제조사 Bourns · 1210 2.2 µF → CGA6M3X7R1H225K200AB(AEC-Q200).
- 나머지 확인 필요 항목 213건(주문 코드 불완전 52 · 등급 · 수명 44 · 설명 오류 37 · 패키지 · 핀 32 · MPN 오류 14 등)은 `datasheets/REVIEW.md`.
- 검증: 독립 점검 16페이지 · 약 140개 값 — 원문 대비 옮겨 적기 오류 0, 오래된 판 사본에서 온 값 7개(TPS54331DR · AD8418A, 현재 판으로 수정), AEC 등급 누락 2개(TLE9251VSJ · TLE4998S8, 추가).

## v1.89.1 다이오드 방향

- 문제: 생성기의 다이오드는 1번 핀 = 애노드였고, KiCad · 데이터시트 핀 표(KPINS · PARTLIB)는 1번 = 캐소드라 규약이 섞여 있었음. 실크에는 캐소드 표시가 없어(LED는 막대가 애노드 쪽에 그려짐) 조립 방향을 알 수 없었음.
- 규약 통일: 극성이 있는 2단자 다이오드는 **1번 = 캐소드(K), 2번 = 애노드(A)** — 생성기의 제너 · 역전압 쇼트키 · 입력 TVS · 캐치 쇼트키 · 부트스트랩 · 플라이백 다이오드 6곳의 핀과 pinNames를 바꿈(넷 연결은 그대로). 양방향 TVS(A1/A2)는 그대로.
- 실크: 다이오드 · LED마다 캐소드 패드 옆에 캐소드 막대를 그림 — pinNames의 K(없으면 1번 패드) 기준이라 예제 보드나 가져온 보드도 맞게 표시. 양방향 TVS에는 그리지 않음. 3D 본체의 캐소드 띠도 같은 기준.
- 배선이 끝난 예제(ELD 6층, Dadu 8층 4종)는 바뀐 다이오드를 180° 돌려 같은 넷이 같은 자리에 오게 함 — DRC · 미배선 수 변화 없음.
- 테스트: `diode-polarity` — 생성기 다이오드의 1번이 K이고 실크 막대가 캐소드 패드 쪽에 있는지.

## v1.89.2 부품 후보 사양 바로잡기

- 데이터시트 대조 결과를 후보 DB(`PARTRANK.C`, 제품 프로필 후보)에 반영 — 순위 계산이 이 숫자로 걸러냄:
  - TPS7B8133QDRVRQ1: 300 mA → **150 mA**, Iq 2.4 → 1.9 µA, 입력 3–40 V. 200 mA 이상 3.3 V 레일에서는 후보에서 빠짐.
  - TPS54331QDRQ1 · A4403 · MP2451 · MP1584: "벅" → **비동기 벅(외부 캐치 쇼트키)**. LMR33630은 동기 벅.
  - TLF4277-2LD: "400 mA LDO+벅" → **300 mA 가변 LDO 5–12 V + 부하 전류 모니터**, 벅 목록에서 LDO 목록으로 이동.
  - TLE9471ES: "SBC · LDO" → **VCC1 5 V 500 mA 벅(외부 인덕터) + VCC2 100 mA LDO**. 같은 목록의 L9788(엔진 제어 IC) · TCAN4550-Q1(SPI CAN-FD 컨트롤러, MCU 전원용 아님) 설명도 수정.
- 순위: 후보마다 필요한 외부 전력 부품(`ext`: 인덕터 · 캐치 쇼트키 — 없으면 설명에서 추정, `PARTRANK.extOf`)을 이유에 표시하고 BOM 비용만큼 약간 감점. 현재 벅 회로(TPS54331)와 핀 호환인 부품은 "바로 교체"로 가점.
- 후보 선택: TPS54331 계열을 고르면 벅 블록의 `part` 파라미터로 그대로 교체(인덕터 · 캐치 쇼트키 · 보상 유지). 외부 인덕터 · 다이오드가 필요한 다른 전원 IC는 부품 하나만 넣는 `impl part`로 만들지 않고 기록만(불완전한 회로 방지).
- 테스트: `partrank-specs`.

## v1.89.3 후보 부품 주문 코드

- 후보 DB(`PARTRANK.C` · 제품 프로필 후보)에서 계열 이름 · 기본 번호로만 적혀 있던 50종을 **실제 주문 코드**로(제조사 또는 공인 유통사 목록에서 확인, 우리 데이터시트 페이지의 패키지와 맞춤, 차량용 변형이 있으면 그것). 예: TCAN1043-Q1 → TCAN1043GDRQ1(5 Mbps G형), TPS1H100-Q1 → TPS1H100BQPWPRQ1(전류 센스 B형), AS5147P-Q1 → AS5147P-HTST(홀 센서, -Q1은 없는 번호), GD3000 → MC33GD3000EPR2, MC12XS6 → MC08XS6421DEKR2(4채널), MSPM0G3507-Q1 → M0G3507QPMRQ1. 원래 이름은 `family`에 남김.
- 존재하지 않던 번호: DRV8353RS-Q1(DRV8353은 차량용 없음) → **DRV8343SPHPRQ1**(DRV8343S-Q1, 5.5–60 V, HTQFP-48 — 핀 배치가 달라 새 데이터시트 페이지 · 핀 표) · FS600R10A6P2 → **FS400R07A1E3BOSA1**(HybridPACK 1).
- 패키지 · 사양 바로잡기: A4964 TSSOP-28 → LQFP-32, FS26 QFN-48 → LQFP-48, GD3000 LQFP-32 → QFN-56, MX25L6433F 200 mil SOP, UA78M33(드롭아웃 2 V, LDO 아님), TC334LP ASIL D, SPC560P50 ASIL 표기 삭제 등.
- 생성기 기본 부품: TPS3823DBVR(없는 번호) → TPS3823-33DBVR, BZT52C12 → BZT52C12Q-7-F(AEC-Q101), SS14 → SS14HE3_A/H, EEE-FK1V471P → EEE-FK1V471SP.
- 데이터시트 탭: 계열 페이지에 주문 코드를 `data-alias`로 연결(48 페이지), 핀 표도 주문 코드 이름으로 복사(35종) — 후보를 골라도 페이지 · 핀이 그대로 연결됨. 확인: 후보 194종 전부 데이터시트 페이지 연결.
- 차량용 변형이 없는 후보(ISO224 · STGAP3S · MAX22531 · TLI4971 · NXH006P120 · MX25L6433F 등)는 등급 없음으로 두어 차량용 순위에서 감점.

## v1.89.4 크기 최소화 · 미배선 개선 · 열 해석의 화면 멈춤

- 측정(ELD 4층 80 × 55, 50 ms 타이머로 메인 스레드 끊김 측정): `fix` 최대 끊김 **15–16 s → 1 s 미만**, `board minimize --route` → 0.6 s(마지막 한 번 갱신), `report thermal` 1.2 s → **0**.
- 원인: 배선 · 배치는 이미 워커였지만, 그 사이 메인 스레드가 결과마다 래츠네스트(2–5 s) · DRC(1–2 s)를 다시 계산 — `fix`의 점수 계산, 매 단계의 `cliAfter`, 단계 표시줄(`nxMetrics` → 가이드라인 점검)이 반복.
  - 워커가 보낸 래츠네스트 · DRC를 보드 서명(`revSig`)과 함께 보관(`CLI.jobMetric`) — 점수 · 편집 화면 · 단계 표시줄이 같은 보드면 그대로 씀(`cliMetricNow`).
  - `fix` · `minimize` 진행 중에는 중간 보드의 전체 재검사를 건너뛰고 끝에서 한 번. 작업 중 단계 표시줄은 직전 값을 유지하고 끝나면 다시 그림.
  - `board minimize`의 크기별 배치(어닐링)를 워커 작업(`minsize`)으로.
  - 열 해석: 준비 · 색 지도는 이 탭, 열 네트워크 풀이(`SIM.thermalSolve2`)는 워커(`runTHAsync`) — [열 해석 실행] · `report thermal`. 결과는 동기 계산과 같음(Tmax 동일 확인).
- 같이 잡은 버그: `fix`가 "개선안 없음 (처음 상태 유지)"라고 하고도 보드가 망가짐(예: Dadu A4911 8층 예제 미연결 1 → 499, DRC 0 → 1596). `board size … --anchor center`가 트랙 · 비아 객체를 제자리에서 옮겨, 그 전에 찍은 스냅샷(실행 취소 · fix의 시작 상태)까지 함께 움직였음 → 이동은 복사본으로(copy-on-write). 수정 후 같은 예제 `fix` 뒤 미연결 1 · DRC 0 유지.
- 테스트: 크기 변경 후에도 이전 트랙 · 비아 객체가 그대로인지.

## v1.90.0 데이터시트 DB를 구조화 레코드로 — 한 곳에서 관리

- 원본이 `datasheets/records/<부품>.json`(258개)으로 바뀌었습니다. 페이지 HTML(`datasheets/db/*.html`)은 `node scripts/dsdb.mjs`가 레코드에서 만듭니다. 기존 258 페이지를 그대로 옮겼고 보이는 글자는 원래 페이지와 같습니다(전수 비교 0건 차이).
- 스키마 · 렌더러 · 검사기 `src/parts/dsrec.js`(`DSREC`):
  - 핵심 사양은 `dl`, 표는 `{head, rows}`, 나머지는 `html` 블록으로 둡니다.
  - 상태는 `stub` · `done` · `verified`(+ `verify` 날짜 · 메모) 가운데 하나입니다.
  - 알려진 문제는 `issues`, 생성기 값은 `key`에 둡니다.
- 빌드 때 검사:
  - 오류(빌드 중단): 절대 최대 정격 · 권장 동작 조건에서 최소 > 최대, 핀 번호 중복, 잘못된 status · price · vin.
  - 경고: `key`의 전류 · 전압 · 패키지가 페이지에 없음. 패키지 이름은 SO-8 = SOIC-8 = 8-pin SOICN처럼 맞춰 비교합니다.
- 회로 생성기 후보 사양은 한 곳에만 있습니다. `partrank.js`의 `spec` · `grade` · `ext` 123건을 각 부품 레코드의 `key`로 옮겼습니다. 빌드가 이를 `src/parts/dskey.js`(`DSKEY`)로 묶고, `PARTRANK`가 거기서 읽습니다.
  - 옮기기 전과 후의 후보 데이터는 의도한 수정 말고는 같습니다.
  - 데이터시트 숫자가 아닌 설계 선택은 `basis`에 근거를 적습니다(이상 다이오드 컨트롤러의 20 A = 외부 FET 기준 등).
- 교차 검사로 찾아 고친 생성기 값:
  - L9908 패키지 TQFP-64 → TQFP-48
  - TLE4972 TISON-8 → PG-TDSO-16
  - VND7050AJ PowerSSO-24 → PowerSSO-16
  - VN7050AJ · VND7050AJ 내압 41 → 40 V(과도 전원 최대)
- `datasheets/REVIEW.md`에서 "반영"이 아닌 154건(130 부품)을 각 레코드의 `issues`로 넣었습니다. 페이지 위 빨간 칸 "알려진 문제"로 보입니다.
- 독립 점검한 16 페이지를 `verified`로 표시했습니다(2026-10-29, 원문 대조). 데이터시트 탭에서는 목록에 `DB ✓`, 페이지에 "재확인" 배지로 보입니다.
- 앱 번들 `dsdb.js`는 페이지 HTML 대신 레코드를 담고, 페이지는 열 때 그립니다(1.4 MB → 0.95 MB).
- 테스트(`test/dsrec.test.mjs`):
  - 모든 레코드가 검사를 통과하고, 번들이 최신이며, 페이지가 레코드에서 렌더된 것인지 확인합니다.
  - 모든 후보 사양이 레코드에서 오는지 확인합니다.
  - 검사기가 잘못된 데이터를 잡는지 확인합니다.

## v1.91.0 PADS 회로도 내보내기 · 가져오기 (+ v1.90.0 앱 시작 오류 수정)

- **v1.90.0 수정**: 데이터시트 탭에 새로 넣은 `dsHTML` 이름이 `viewer.js`의 같은 이름 함수와 겹쳐, 앱 본체 스크립트가 시작하지 못했습니다.
  - 이름을 `dsRecHTML`로 바꿨습니다.
  - 같은 실수를 막기 위해 `test/dist-scripts.test.mjs`를 더했습니다. 빌드한 `dist/index.html`의 모든 인라인 스크립트를 컴파일해 중복 선언을 잡습니다.
- `src/sch/pads.js`(`PADSSCH`)를 새로 만들었습니다. 레코드 배치는 실제 PADS Logic V9.x ASCII 내보내기 파일과 같습니다.
- `toLogic(sheets)` — **PADS Logic ASCII**(.txt, `*PADS-LOGIC-V9.0*`):
  - `*SCH*` · `*FIELDS*`, 그리고 시트마다 `*SHT*` · `*CAE*` · `*TEXT*` · `*LINES*` · `*CAEDECAL*` · `*PARTTYPE*` · `*PART*` · `*BUSSES*` · `*OFFPAGE REFS*` · `*TIEDOTS*` · `*CONNECTION*` · `*NETNAMES*`를 씁니다.
  - 심볼: 화면에 그린 모양을 그대로 CAEDECAL로 씁니다(같은 모양은 하나로 합침). 핀은 `T`/`P` 줄로, 길이별 핀 데칼은 `PVPIN<mil>`로 씁니다.
  - 여러 유닛으로 그린 부품은 GATE가 여럿인 PARTTYPE 하나가 되고, 배치 이름은 `U1-A`, `U1-B`입니다.
  - 전원 · 접지 심볼은 `$PWR_SYMS` / `$GND_SYMS` 오프페이지로, 넷 라벨은 `$OSR_SYMS` 오프페이지로 씁니다. 이름은 `*NETNAMES*`에 넣습니다.
  - 배선은 핀 · 오프페이지 · 타이 닷 사이 선분(`REF.PIN @@@D0 n 0` + 꼭짓점)으로 씁니다. T 분기와 접점에는 타이 닷을 넣습니다.
  - 단위는 mil, y는 위로 커집니다(시트 크기 A4 … E 중 맞는 것).
  - PADS가 읽는 ASCII만 씁니다: µ → u, Ω 생략, 한글 설명은 뺍니다.
- `toNetlist(sheets)` — PADS Layout용 **PADS 넷리스트**(.asc, `*PADS-PCB*` · `*PART*` · `*NET*` · `*SIGNAL*`).
- `parseLogic(text)` — PADS Logic ASCII를 뷰어 회로도 모델로 읽습니다.
  - CAEDECAL(그래픽 · 핀 방향 · 핀 데칼 길이), PARTTYPE(`GATE` · 옛 `G:` · `CONN`), PART를 읽습니다. PART의 15번째 칸은 데칼 변형(H / H-OP / V …)이고, 게이트는 참조 이름의 `-A` / `-B`로 정합니다.
  - 회전 · 반전, OFFPAGE(전원 · 접지 심볼 · 글로벌 라벨), TIEDOTS(접점), CONNECTION(배선)도 읽습니다.
  - 이름 있는 신호에 오프페이지가 없으면 로컬 라벨로 이름을 남깁니다. TEXT와 LINES(도면 테두리)도 읽습니다.
- 앱 연결:
  - 내보내기 창에 "회로도 (CAD 교환)"을 더했습니다: PADS Logic(.txt) · PADS 넷리스트(.asc) · 둘 다(zip) · KiCad.
  - 회로도 콘솔 명령은 `export pads` · `export pads-net` · `export kicad`입니다.
  - 파일 불러오기와 회로도 보기의 "회로도 불러오기"가 PADS Logic `.txt`를 알아봅니다(파일 첫 줄 `*PADS-LOGIC`).
  - **회로도만 넣으면**(KiCad나 PADS) 그 부품 · 넷으로 보드를 만듭니다(`SCH.boardFrom`). 부품은 풋프린트 크기대로 줄지어 놓이고, 배치 · 배선은 PCB 단계에서 합니다.
- 검증:
  - 예제 보드 3개(1 · 1 · 5시트, 다중 게이트 포함)를 PADS로 내보낸 뒤 다시 읽으면 부품 수가 같고, 보드 넷과 다른 핀이 0개입니다.
  - 공개된 실제 PADS Logic 내보내기 파일 2개(KiCad 가져오기 시험용)에서 신호 28/28 · 51/51이 각각 하나의 넷으로 묶이고 빠진 핀이 없습니다.
  - 브라우저에서 내보내기 다운로드, 회로도만 가져오기(부품 42 · 넷 28), 열린 보드에 붙이기(넷 38/38)를 확인했습니다.
- 한계:
  - PADS 프로그램 자체로는 열어 보지 못했습니다.
  - 심볼 안 글자(그래픽 텍스트)와 버스는 내보내지 않습니다.
  - PADS 배선이 다른 넷의 핀 위를 그냥 지나가면 뷰어는 위치로 연결을 판단하므로, 그곳이 이어진 것으로 읽힐 수 있습니다.

## v1.92.0 회로 생성 전 점검: 고른 부품의 핀 · 데이터시트 확인

- 시스템 설계에서 블록에 고른 부품(`b.part`)을 회로 생성 전 점검(`check`, [다음: 회로 생성] 때 자동 실행)이 함께 봅니다. 함수는 `HWARCH.partChecks`입니다.
  - **△ Claude 추정 핀** (`pinsAi`): 블록이 그 부품으로 구현됐는데 핀이 AI 추정입니다(데이터시트로 확인되지 않음). 고치는 명령은 `datasheet <MPN>`입니다.
  - **△ 기록만** (`pinsNone`): 부품 번호만 적혀 있고 회로는 라이브러리 기본 구성으로 만들어지는 경우입니다(핀 표가 없으면 그 사실도 표시). 3상 드라이버가 핀 표가 없어 IR2104로 대체되는 경우도 여기에 들어갑니다.
    - 라이브러리 블록이 이미 같은 부품을 쓰면(예: MCU 블록 = 고른 TC364) 경고하지 않습니다. 계획을 실제로 생성해 본 BOM과 비교해서 판단합니다.
  - **○ 참고: 데이터시트 요약 없음** (`dsNone`): 핀은 확인됐지만 요약 페이지가 없거나 초안뿐인 경우입니다. 회로 생성을 막지 않습니다.
- 회로 생성 직전 확인 창:
  - 경고가 있으면 "데이터시트 PDF로 핀 확인"을 고를 수 있습니다. 고르면 PDF에서 핀 표를 읽고 그 부품으로 블록을 다시 연결합니다.
  - 참고(○) 항목만 있을 때는 창을 띄우지 않습니다.
- ELD 템플릿을 "나머지 모두 1순위"로 진행하면 경고 4건이 나옵니다:
  - LM74700-Q1 · TLF35584 · TJA1443AT · NCU18XH103F60RB 기록만
  - 라이브러리는 각각 pwr_in · LDO · TLE9251VSJ · NCP18XH103F03RB를 씁니다.
- 참고는 2건입니다: TC364 · IAUC60N04S6N050H 요약 초안.
- 테스트: `test/partcheck.test.mjs`.

## v1.93.0 추천 부품 데이터시트 보강

- 추천 부품 245개(제품 후보 · 순위 후보 · 회로 블록 부품, 중복 제외)를 데이터시트 레코드와 대조했습니다.
  - 원문으로 작성된 레코드: 188 → **229** (재확인 21 포함)
  - 초안: 45 → **16** (점검에서 초안으로 되돌린 VN7050AJ 포함)
  - 없음: 19 → **0**
  - 회로 블록 부품: 58개 중 56개 완료. 남은 두 부품(IPD90N04S4-04 · ABM8 크리스털)은 핀 대응이 그림에만 있습니다.
- ① 이름 · 별칭:
  - 제품 템플릿 태그를 주문 코드로 바꿨습니다(TLF35584 → TLF35584QVVS2, BTS7xxx → BTS7008-2EPA 등).
  - IR2104STRPBF → IR2104S 별칭.
  - 없는 품번 레코드 EEE-FK1V471P를 지우고 EEE-FK1V471SP 하나로 합쳤습니다.
  - W25Q64 별칭의 단독 "TR"(무관한 부품과 일치할 위험)을 지웠습니다.
- ② · ③ 새 레코드 13개:
  - MLCC 5종 · ES1D · AO3401A · WSL2512 2 mΩ · INA181A2-Q1(이득 50 V/V) · 1729128 · 61300511121 · EEE-FK1V471SP · NCV57000DWR2G
  - 초안 34개를 보강했습니다: AURIX 8종, RH850 2종, SPC5744P, AM2634, F28003x, STM32F042, 드라이버, 스마트 스위치, SPI 플래시 등.
- 데이터시트와 맞지 않던 생성기 값(`key`)을 고쳤습니다:

  | 부품 | 항목 | 이전 | 수정 |
  |---|---|---|---|
  | TC364DP-64F300F | 패키지 | LQFP-144 | TQFP-144 |
  | TC334LP-32F300F | 패키지 | TQFP-100 | TQFP-144 |
  | TLE9180D-31QK | 패키지 | TQFP-64 | PG-LQFP-64 |
  | A4403 | 입력 전압 | 4.5–46 V | 9–46 V |
  | MX25L6433F | 패키지 | 208 mil | 200 mil |
  | SPC5744P | 기능 | Ethernet 포함 | Ethernet 없음(FlexRay만) |
  | AT25SF641B | 등급 | AEC-Q100 | 없음(산업용) |

  - 생성기의 실제 TC364 핀 맵(`mcu-pins.js`)은 처음부터 TQFP-144 기준이라 회로에는 영향이 없습니다.
- 독립 점검(표본 7건)에서 찾은 오류를 고쳤습니다:
  - CAB450M12XM3 단자 2 · 3 극성이 반대였습니다 → 2 = V−, 3 = V+.
  - VN7050AJ:
    - RON 값을 일반값이 아니라 최대값으로 고쳤습니다.
    - 열 차단 온도를 최소/일반/최대로 고쳤습니다.
    - 핀 순서가 사본마다 반대로 읽혀 초안으로 되돌리고 경고를 달았습니다. 생성기는 이 핀 표를 쓰지 않습니다.
  - A4403 온타임 문구와 AO3401A 구판 값 표기를 고쳤습니다.
  - 문제가 없던 4건(STM32F042K6U6 · A4403GEUTR-T · TC364DP-64F300F · W25Q64JVSSIQ)은 `verified`로 표시했습니다.
- `scripts/dsdb.mjs`는 레코드가 없어진 페이지(.html)를 지웁니다.
- 패키지 이름 비교에서 TQFP를 QFP와 같은 계열로 봅니다(핀 수는 그대로 비교).
- 회로 라이브러리 자체의 문제는 코드 변경이 필요해 `datasheets/REVIEW.md`에 미반영으로 남겼습니다:
  - 비차량용 MLCC · AO3401A · ES1D · 크리스털
  - 단자대 전류(15 A 사용, 정격 13.5 A)
  - EEE-FK NRND
  - TC387/TC397 열 한계
  - RH850/U2A8 외부 코어 전원

## v1.94.0 시스템 설계에서 고른 부품을 실제 회로에

- 지금까지는 블록 부품 후보에서 고른 부품이 대부분 기록만 되고, 회로 블록은 자기 기본 부품을 썼습니다(예: CAN은 늘 TLE9251VSJ).
- 이제 CAN · NTC · LDO · 전원 입력 · 하이사이드 스위치 블록은 고른 부품(`pick`)으로 회로를 만듭니다.
  - 부품의 데이터시트 핀 이름으로 배선하고(`wireByName`), 패키지로 풋프린트를 만듭니다.
  - 핀이 블록 역할에 맞지 않거나 확인된 핀 표가 없으면 기본 부품을 쓰고 이유를 경고합니다. Claude 추정 핀은 여기서 쓰지 않습니다.
- 블록별 처리:

  | 블록 | 고른 부품 예 | 회로 |
  |---|---|---|
  | **CAN** | TCAN1043 · MCP2542FD · ATA6563 · TJA1043/1044 | TXD/RXD → MCU CAN · VCC 5 V · VIO 3.3 V · VSUP → 역접속 보호 뒤 입력 레일 + 100 nF · STB/STBY/nSTB · EN(풀다운) → MCU · nFAULT/ERR 풀업 → 인터럽트 · WAKE 10 kΩ GND · INH 개방(경고). 종단 · TVS · 커넥터는 그대로 |
  | **NTC** | NCU18 · NCP15/18/21 등 표면실장 NTC | 분압 회로 유지, 부품만 교체 |
  | **NTC** | TMP235-Q1 등 3핀 아날로그 센서 | 분압 대신 VDD · VOUT → ADC · GND + 100 nF |
  | **LDO** (3.3 / 5 V) | TPS7B86-Q1 등 고정형 | IN · OUT · GND · EN → IN, PG 풀업 → MCU, FB/NC · DELAY 개방 · 입력 1 µF · 출력 10 µF. FB가 필요한 가변형(LM317 등)은 기본 유지 |
  | **전원 입력** | LM74700-Q1 · LTC4359 (이상적 다이오드) | P-FET/쇼트키 대신 컨트롤러 + IPD50N06S4L-12 (60 V, 데이터시트 권장 60 V급) N-FET 직렬 — 소스 = 커넥터 쪽, 드레인 = 레일, VCAP 100 nF, 입력 100 nF |
  | **전원 입력** | IPD90P04P4L-04 등 TO-252 P-FET | 역전압 보호 P-FET만 교체 |
  | **하이사이드 스위치** | BTS7008-2EPA 등 스마트 스위치 | PROFET+2 응용 회로 값: IN/DEN/DSEL 4.7 kΩ 직렬(MCU 쪽 넷은 SAFE_EN 유지 + 풀다운) · IS → 1.2 kΩ RSENSE + 4.7 kΩ / 220 pF → ADC · GND 47 Ω · VS 100 nF · 출력 10 nF. 전류 제한 저항이 필요한 TPS1HB16(ILIM)은 기본 유지 |
- 부품 라이브러리에 핀이 없으면 데이터시트 레코드의 핀 표를 씁니다(`done` / `verified` 레코드, "8–10" 같은 범위 펼침). BTS7008-2EPA처럼 레코드에만 핀 표가 있는 부품도 쓸 수 있습니다.
- 풋프린트 생성기:
  - 노출 패드가 있는 SOIC / TSSOP 계열(HSOIC · HTSSOP · TSDSO · -EP)을 리드 수 + 패드 1개로 만듭니다. 전에는 SOIC-9 / TSSOP-17처럼 리드 수가 틀렸습니다.
  - DFN도 노출 패드를 포함한 핀 수를 받으면 패드가 하나 더 생기던 문제를 고쳤습니다.
  - 레코드의 KiCad 풋프린트 이름을 먼저 씁니다. 전에는 SOT-23-6이 3핀 SOT-23이 됐습니다.
- 요구사항 문장 해석: "온도 센서"만 있는 감지 블록이 전압 분압(vmon)으로 만들어지던 것을 NTC 블록으로 고쳤습니다. 전류와 온도를 함께 쓰면 vmon + ntc입니다.
- 화면:
  - 부품 후보를 고르면 "회로 블록이 이 부품으로 만들어집니다" 또는 기본 부품을 유지하는 이유를 보여 줍니다.
  - 생성 전 점검의 고치는 명령도 `datasheet <MPN>`으로 바뀌었습니다. CAN을 주변 부품 없는 단독 부품 블록으로 바꾸던 동작은 없앴습니다.
- ELD 템플릿("나머지 모두 1순위"):
  - 이제 LM74700-Q1(이상적 다이오드 + N-FET)과 NCU18XH103F60RB가 회로에 들어갑니다.
  - 남은 경고는 2건입니다:
    - TJA1443AT: NXP 데이터시트를 얻지 못해 확인된 핀 표가 없습니다(PDF를 넣으면 반영).
    - TLF35584 PMIC: 전용 회로 블록이 필요합니다.
- 테스트: `test/pick.test.mjs`
  - 부품 8종이 보드에 들어가고, 핀 이름과 넷이 맞고, 회로도와 보드가 같은지 확인합니다.
  - 이상적 다이오드 FET 방향, 대체와 경고, 노출 패드 풋프린트를 확인합니다.

## v1.95.0 설계 중 저장 · 다시 불러오기 · 이어서 하기

- 단계 표시줄 오른쪽에 **[저장]**과 **[열기]**를 더했습니다. 1 시스템 단계부터 보입니다. 단축키는 Ctrl+S(저장)와 Ctrl+O(열기)입니다.
  - 저장하면 `<프로젝트 이름>.aod.json` 파일 하나를 받습니다(format `aod-project`). 파일에 들어가는 것:
    - 시스템의 모든 보드(멀티 보드)와 보드별 설계 상태: 요구사항 · 프로젝트 이름 · 시스템 다이어그램 · 회로 계획 · 회로 안 · 답변 · HSIS(ARXML 포함)
    - 보드 자체(부품 · 배선 · 하우징 · 기능 안전)
    - 열려 있던 단계와 보기
  - 인코딩은 리비전 기록과 같습니다(`REVLOG.enc` / `dec`).
- 여는 방법은 세 가지입니다: [열기] · 첫 화면의 [프로젝트 파일 열기] · 기존 [파일 불러오기]에 `.aod.json`을 넣기(프로젝트로 알아보고 엽니다). 열면 저장했던 단계로 돌아갑니다.
- 지금 화면이 실제 설계이고 파일에 저장하지 않은 변경이 있으면 열기 전에 확인합니다. 예제나 빈 프로젝트는 묻지 않고 바꿉니다.
- **자동 저장**:
  - 설계가 바뀌면 몇 초 뒤, 탭을 숨기거나 닫을 때 이 브라우저(IndexedDB `aod-session`, gzip)에 저장합니다. 배선 같은 긴 작업 중에는 건너뜁니다.
  - 새로 고침이나 브라우저가 꺼진 뒤 첫 화면에 **"이어서 하기 — 이름 · 단계 · 블록/부품 수 · 저장 시각"**이 보이고, [마지막 작업 열기]로 그 상태를 엽니다. [지우기]로 지울 수 있습니다.
  - 브라우저 저장소를 쓸 수 없는 환경(사생활 보호 창 등)에서는 이 표시가 나오지 않고, 파일 저장은 그대로 됩니다.
- 브라우저 확인(ELD 템플릿):
  - 1단계 다이어그램 → 자동 저장 → 새로 고침 → 이어서 하기: 다이어그램이 같습니다(SVG 24,056자 일치).
  - 1단계 저장(55 KB) → 첫 화면에서 열기: 같습니다.
  - 2단계 회로(부품 101) Ctrl+S(422 KB) → 새로 고침 → 파일 불러오기로 열기: 2 회로 단계, 부품 101개로 같습니다.
  - 페이지 오류 0건.
- 새 파일은 `src/app/projui.js`입니다.

## v1.96.0 사내 「PCB 종합 설계 가이드라인」을 가이드라인 점검에 적용

원문은 사내 문서라 저장소에 넣지 않았습니다(로컬 `docs/PCB_DESIGN_GUIDELINE.md`, .gitignore). PCB 점검 항목이 17개에서 36개로 늘었습니다(회로 항목 7개 그대로). 새 항목의 근거 칸에는 `PCB 종합 설계 가이드라인 §…`이 표시됩니다. 모든 프리셋에 새 가중치가 들어가며 기본 프리셋 이름은 「표준 (PCB 종합 설계 가이드라인)」입니다.

| 분류 | 항목 | 자동 판정 |
|---|---|---|
| 스택업 | su_stackup | 신호층마다 인접 GND, 전원면–GND 인접, 4층 L2 = GND, GND 플레인에 다른 넷 트랙(분할), 플레인 상하 대칭. 2층은 해당 없음 |
| 배치 | pl_zoning | 파워 · 디지털 · 아날로그 부품군 영역(외접 사각형) 겹침 비율 |
| 배치 | pl_conn_edge | 커넥터 본체가 외곽 3 mm 이내 |
| 배치 | pl_xtal | 크리스털–클록 핀 ≤ 5 mm(10 mm 부분), 외곽 ≥ 3 mm, 커넥터 ≥ 5 mm, 본체 아래(모든 층) 다른 신호 트랙 없음 |
| 열 | th_spread | 손실 ≥ 0.3 W 소자끼리 2 mm 이상, 전해 캡 · 크리스털 · 센서는 발열 소자에서 5 mm 이상 |
| 조립성 | dfa_orient | IC · 다이오드 · 전해 캡의 같은 방향 비율 ≥ 80 % |
| 조립성 | dfa_edge_mlcc | MLCC가 외곽 3 mm 이내면 위반, 패드 축이 외곽선과 평행이면 부분 |
| 배선 | rt_orthogonal | 인접 신호층(사이에 플레인 없음)에서 위아래로 겹쳐 평행하게 달리는 구간 < 3 % |
| 배선 | rt_stub | 고속 · 클록 넷의 패드 · 비아 밖 분기점(스텁) |
| 배선 | rt_fb_route | FB 넷이 인덕터 본체 아래나 SW 노드 1 mm 이내(같은 층 · 인접 층)를 지나는지 |
| 비아 | pl_decap_via | 디커플링 캡 GND 패드 1 mm 이내 GND 비아(2층에서 같은 면 GND 동박이면 통과) |
| 제조성 | dfm_via_in_pad | 일반 SMD 패드 안 비아 → 실패, 제조 사양 `B.fab.vippo`면 통과, 방열 패드 안 비아는 텐팅 · 플러깅 안내 |
| 제조성 | dfm_teardrop | 수동(제조 사양에서 지정, `B.fab.teardrop`이면 통과) |
| 동박 | pw_via_web | 플레인 층의 안티 패드(비아 지름/2 + 0.2 mm) 사이 브릿지 < 0.2 mm, 3개 이상 이어진 병목 |
| 동박 | cu_dead | 패드에 닿지 않는 고립 트랙 · 비아 덩어리 |
| 동박 | cu_stitch | 빈 영역의 90 %가 GND 비아 5 mm 이내(간격 ≤ 10 mm), 외곽 비아 펜스 비율 |
| 동박 | cu_thermal_relief | 수동(스포크 / Solid는 출력 단계에서 지정) |
| 제조성 | dfm_cu_balance | 상하 대칭 층 쌍의 동박 면적 비 ≥ 60 % |
| 제조성 | dfm_silk | 실크 선이 같은 면 패드 · 비아와 겹치는지 |

기존 항목은 가이드라인 수치로 맞췄습니다.

- pl_decoupling: 캡–전원 핀 3 mm → **2 mm**(2–3 mm는 절반 점수). 같은 IC에서 10 µF급 캡이 0.1 µF급보다 핀에 가까우면 감점합니다.
- rt_return_via: 신호 비아 옆 GND 비아 1 mm → **2 mm**(가이드라인 1–2 mm).
- pw_via_amp: 층 전환 비아 수 = ⌈전류 / 1.5 A⌉, 3 A 이상은 최소 3개.
- ds_thermal_pad: 방열 비아 드릴이 0.2–0.3 mm 밖이면 감점합니다.

## v1.97.0 기능 구획 옵션 · 구역 분리 판정 완화

- PCB 시작 카드에 **기능 구획** 선택이 생겼습니다: 권장(완화 · 기본) / 강제(엄격 분리) / 끔. 시작하면 `zone soft|hard|off`를 배치 전에 실행합니다(`zone hard`는 구획이 없으면 만들고 바로 강제로).
- 가이드라인 `pl_zoning` 판정 모드 `guide zoning relaxed|strict` (기본 relaxed):
  - 완화: 파워↔아날로그 겹침만 무겁게(×2) 보고, 파워↔디지털(×0.25)과 디지털↔아날로그(×0.5)는 25 %까지 겹쳐도 감점하지 않으며 통과선 75 %.
  - 엄격: 세 쌍 모두 같은 무게(파워↔아날로그 ×2), 통과선 85 %.
  - 기능 구획이 켜져 있으면 「구획 안에 든 부품 비율」을 점수의 절반으로 반영합니다.
- PCB 시작 카드의 강제 구획은 판정도 엄격으로, 권장 · 끔은 완화로 맞춥니다.
- `scripts/pcbrun.cjs` 결과 JSON에 가이드라인 점수(`guide`)와 구획 상태(`zones`)가 들어갑니다.
- ELD only 6층 80 × 55 확인: 구획 끔이면 H-브리지 출력 폭이 0.2 mm로 무너져(구획이 전력 매크로 배치의 기준) 기본값을 권장으로 두었습니다.

## v1.98.0 H-브리지 출력 통로(lane) — ELD only 예제 다시 생성

- 원인: ECU 커넥터형 H-브리지(ELD only)는 FET 두 개를 커넥터 위로 한 줄로 세우고, 두 출력(ELD+ · ELD−)이 FET 열 옆을 따라 내려갑니다. 전력 동박 채움(`powerFill`)의 통로 단계가 출력을 하나씩 순서대로 키워, 먼저 자란 ELD+가 ELD− 통로까지 차지했습니다. 그래서 ELD−는 상단 0.2 mm, 하단은 끊긴 채로 남아 모든 시드에서 전류 폭 미달이 났습니다. v1.89.1(다이오드 극성) 뒤 배치가 조금 바뀌면서 드러났고, 저장된 예제는 이전 배치라 문제가 보이지 않았습니다.
- 수정 1: 전력 매크로(`AUTOPLACE.powerMacro`, ECU 커넥터 분기)가 출력마다 통로 사각형(`B.powerLanes`)을 만듭니다. 각 통로는 커넥터 접점 사이에서 나눠 그 출력의 FET 줄까지 이어지고, 가까운 FET를 지난 뒤에는 열 옆 전체 폭을 씁니다. 배선 작업의 `powerFill`이 상·하 외층 모두에서 이 통로를 먼저 그 넷에 줍니다. 보드 스냅샷에도 저장됩니다.
- 수정 2: 통로 단계의 넷들이 한 칸씩 동시에 자랍니다(BFS 한 번). 나란히 가는 두 전력선이 공간을 나눠 가집니다.
- ELD only 6층 80 × 55 양면(구획 권장) 시드 1–6: 모든 시드에서 ELD− 폭이 6.3–10 mm로 회복되었고, 시드 4 · 5는 미연결 0 · DRC 0 · 전류 폭 · 비아 · 평면 모두 통과했습니다. 예제 `eld6`는 시드 5로 다시 만들었습니다(ELD+ 6.1 · ELD− 9.96 · BAT 14.8 mm).
- 참고: Dadu 8층 양면 85 × 55 시드 1은 수정 전 코드에서도 지금도 미배선 5개입니다(v1.89.1 이후 배치 변화). 단면 100 × 65는 통과합니다.

## v1.99.0 20 A급 역접속 P-FET를 D2PAK-7로

- 원인: 상시 15 A 이상 입력의 역접속 P-FET이 DPAK(SQD50P04-09L)이라 레일(+12V) 쪽 소스가 1.2 × 2.2 mm 리드 하나뿐이었습니다. 20 A를 내층 +12V 평면으로 내리는 비아가 리드 2.5 mm 안에 6–9개밖에 들어가지 않아, Dadu 20 A 양면 보드의 비아 점검(Q1 +12V)이 매번 +27–298 °C로 실패했습니다.
- 수정: `pwr_in`의 새 파라미터 `revq` (auto · dpak · d2pak7). auto는 상시 15 A 이상이면 **IPB180P04P4L-02** (Infineon OptiMOS-P2, −40 V, 2.4 mΩ, −180 A, PG-TO263-7-3, 게이트 1 · 소스 2 3 5 6 7 · 드레인 탭 4, "AEC qualified")를 고르고 15 A 미만은 그대로 DPAK입니다. 데이터시트 Rev 1.3으로 핀과 정격을 확인해 기록(`datasheets/records/IPB180P04P4L-02.json`)을 추가했습니다.
- 풋프린트 `TO-263-7`(FPGEN): 3핀 TO-263 격자에 리드 0.8 × 3.0 mm · 1.27 mm 피치, 탭 10 × 9 mm. 일반 랜드 패턴이라 출시 전 제조사 패키지 도면으로 확인해야 합니다.
- 저장된 Dadu 예제 3개(8층 · 8층 양면 · A4911)는 만들 때의 DPAK를 `meta.pwrIn.revq = "dpak"`로 고정해 그대로 복원됩니다.
- 결과: Dadu 20 A 8층 양면 시드 30여 번에서 Q1 비아 실패가 모두 사라졌습니다. 다만 아직 모든 항목을 통과한 시드는 없습니다.
  - 85 × 55: 커진 Q1이 브리지 FET Q4와 겹칩니다(부품 영역 DRC 1).
  - 90 × 60: 내층 +12V 평면이 +22.2 °C로 기준(20 °C)을 넘습니다. 평면 점검은 보드 짧은 변의 절반을 평면 폭으로 봅니다.
  - 90 × 65: 평면 · 비아 · 상 전류 폭은 통과하지만 게이트 드라이버 신호가 1–10개 미배선으로 남습니다.

## v1.99.1 `reset --both --top <그룹>` — 양면 배치에서 특정 기능 구획은 상단에

- `--top sense,mcu`처럼 기능 구획 그룹(input · power · mcu · comm · sense · stage)을 적으면 그 그룹 부품은 양면 배치에서도 상단에 둡니다. stage · input은 원래부터 상단입니다.
- Dadu 20 A 8층 양면 90 × 65 비교 (시드 3 · 5 · 6):

| 배치 | 아래층 부품 | 미배선 | 완전 통과 |
|---|---|---|---|
| `--both` | 42–46 | 2 · 3 · 3 | 0 / 3 |
| `--both --top sense` | 29–32 | 3 · 2 · **0** | **1 / 3 (시드 6)** |
| 단면 | 0 | 7 · **0** · 4 | 1 / 3 (시드 5, 단 GND R25 비아 +31 °C) |

- 시드 6 (`reset --strategy compact --both --top sense --seed 6; route`)은 미연결 0 · DRC 0, 상 전류 폭 10.29 · 9.82 · 6.29 mm (필요 6.14), VIN_RAW 27.96 mm, 비아 · 내층 평면(GND +6.2 · +12V +19.5 °C) 모두 통과입니다.

## v1.100.0 DRV8334-Q1 게이트 드라이버 · ECU 단일 커넥터(홀 · 예비 I/O) · 출력 통로 보강

- **DRV8334-Q1** (TI, SLVSHC8A): 데이터시트 기록을 추가했습니다(핀 48 + 노출 패드, 절대 최대 정격, 권장 동작 조건, 열, 외부 부품 표, 레이아웃 지침). 핀 표는 `datasheets/pins.json`에 있습니다.
  - `gdrv3` · `hbridge`의 `driver=DRV8334`로 고를 수 있습니다. 시스템 설계에서 게이트 드라이버 부품으로 DRV8334-Q1을 골라도 됩니다(후보 목록에 추가).
  - 회로는 외부 부품 표대로 만듭니다: PVDD 10 µF, VDRAIN 1 µF, GVDD 10 µF, CPH–CPL 1 µF, CPTH–CPTL 1 µF, VCP–VDRAIN 1 µF, VREF 0.1 µF, BSTx–SHx 1 µF 이상(CBST > 20 × Qg / 10 V), nFAULT 10 kΩ, SOx 출력 필터 160 Ω / 470 pF.
  - SPx · SNx · SLx는 0 Ω 넷 타이로 션트와 로우사이드 소스에 켈빈 연결합니다. DRVOFF는 풀업(리셋 중 OFF), nSLEEP은 풀다운입니다.
  - 주문 품번(E/Q 등급)과 HTQFP 노출 패드 치수는 패키지 도면으로 확인해야 합니다.
- **ECU 단일 커넥터** (`pwr_in.conn=ecu`): 홀 센서 커넥터와 예비 I/O 커넥터도 MX150 하나로 합칩니다.
  - 홀 센서는 공급(9 V), HALL_U · V · W, 센서 전용 HALL_GND 접점을 받습니다. HALL_GND는 전력 GND와 같은 넷이지만 접점을 따로 씁니다.
- 새 블록 **`spare`** (예비 I/O):
  - 아날로그 입력: 1 kΩ + 10 nF + BAT54S 클램프 → ADC.
  - PWM 출력: MCU → 100 Ω + 1 nF.
- **출력 통로**:
  - 접점 구간에서는 이웃 출력 접점 사이로 나누고, 그 아래는 통로 폭을 출력 수로 똑같이 나눕니다.
  - 전력선 첫 배선(파워스테이지 먼저)과 이후 배선에서 다른 넷이 통로를 피합니다. 이전에는 V 상 띠가 U 통로를 대각선으로 가로질러 U 동박을 끊었습니다.
  - ELD 시드 5에서 ELD+ 6.1 → 7.53 mm로 좋아졌고 모든 항목 통과입니다.
- `scripts/pcbrun.cjs --add spare`: 추가 블록 지정. 스냅샷 meta에 `params` · `add`가 기록됩니다.
- Dadu 20 A · 6층 · ECU 단일 커넥터(MX150 20핀, DRV8334) 90 × 65 시험(아직 통과 아님):
  - 미배선 1–3개.
  - V 상 유효 폭 4.4 mm (위 2.2 + 아래 2.2, 필요 6.14 mm). 3.5 mm 피치 접점 열 사이에서 가운데 상이 좁아지는 커넥터 구간 때문입니다.

## v1.101.0 피크 기준 역접속 FET · 핀 캡 배치 · Dadu 6층 ECU 커넥터 (상시 10 A / 피크 30 A)

- 역접속 P-FET `revq=auto`는 상시 15 A 또는 **피크 25 A 이상**이면 D2PAK-7(IPB180P04P4L-02)입니다.
  - 상시 10 A · 피크 30 A에서 DPAK이면 Q1 +12V 비아 점검이 +85–519 °C로 실패했습니다.
  - Dadu 10 A / 40 A 예제(dadu8d)는 DPAK로 고정해 복원합니다.
- 배치: 넷이 IC 하나에만 닿는 2핀 커패시터(차지펌프 플라잉 캡, VCP 저장 캡, 부트스트랩 …)를 디커플링 캡처럼 그 IC 핀으로 당깁니다. 전에는 DRV8334 VCP 캡이 핀에서 15 mm 떨어져 배선이 막혔습니다.
- 통로 회피를 신호 배선까지 넓히는 동작은 효과가 없어 `route --lane-avoid`로만 켭니다. 전력선 첫 배선의 통로 회피는 그대로 켜져 있습니다.
- 스냅샷 meta의 `params` · `add`를 앱 예제 복원에도 적용합니다.
- Dadu 6층 · ECU 단일 커넥터(MX150 20핀) · DRV8334 · 상시 10 A / 피크 30 A, 100 × 70:
  - 상 유효 폭 U 5.8 · V 4.4 · W 8.9 mm (필요 3.51 mm) ✓.
  - 피크 30 A 2 s 끝 상승은 V +26 °C (한도 40 °C).
  - 평면 GND · +12V +4.3 °C ✓, DRC 0.
  - 미배선 최소 1개(시드 3, `--both --top sense,power`, PH_VCP). 시드 20여 번 범위는 1–20개입니다.

## v1.102.0 예제: Dadu ECU 커넥터 · DRV8334 · 10 A / 30 A · 8층 100 × 70

- 새 앱 예제 `dadu8e`를 추가했습니다(가져오기 화면 「예제: Dadu ECU 커넥터 (DRV8334)」). 저장소의 `examples/dadu-8L-ecu-drv8334-10A30A/`에 KiCad · 그림 · README가 있습니다.
  - 차량 연결은 MX150 20핀 하나입니다: BAT×2 · GND×2 · U/V/W ×2 · 홀 9V/U/V/W/GND · CAN-FD H/L · 예비 아날로그 입력 · 예비 PWM 출력.
  - 결과: 미연결 0, DRC 0, 상 유효 폭 5.82 / 4.40 / 8.90 mm(필요 3.51), 피크 30 A 2 s 끝 V +18.8 °C, 비아 · 평면 통과.
- 배치 옵션 `reset … --drv-gap N`: 3상 드라이버와 FET 열 사이 간격입니다(기본 6 mm). 12 mm로 넓히면 게이트 구동 부품(게이트 저항 · 풀다운 · 부트스트랩 · 켈빈 넷 타이)이 들어갈 통로가 생깁니다.
  - 시드 6에서 처음으로 미연결 0이 나왔습니다. 다른 시드는 2–12개라 기본값은 바꾸지 않았습니다.
- `reset … --no-pincap`: 칩 전용 커패시터(v1.101.0)를 IC 핀으로 당기는 동작을 끕니다(비교용).
- 스냅샷 meta의 `params` · `add`로 블록 파라미터와 추가 블록을 복원합니다(앱 예제 · 테스트).

## v1.103.0 가이드라인 점수 세부 창

상단 상태 줄의 **가이드라인** 칸을 누르면 점수 세부 창이 열립니다. 전에는 콘솔에서 `guide check`를 실행했습니다.

- **요약**: 점수, 판정, 상태별 개수, 핵심 미준수 수와 점수 계산식을 보여 줍니다. 계산식은 Σ(중요도 × 규칙 점수) ÷ Σ 중요도 × 100이고, 해당 없음 · 수동 확인은 빠집니다. 우수 · 보통 기준도 함께 표시합니다.
- **규칙 목록**: 각 규칙의 판정, 우선순위(P0–P3) · 중요도, 규칙 점수 막대, 점수 영향(얻은 점수 + / 잃은 점수 −)을 보여 줍니다.
  - 기본 보기는 「감점 · 확인 필요」입니다. 핵심 미준수가 먼저, 그다음 감점이 큰 순서입니다.
  - 상태(실패 · 부분 · 수동 확인 · 통과 · 해당 없음 · 전체), 범위(회로+PCB · 회로 · PCB), 분류로 거를 수 있습니다.
- **행을 누르면** 다음 내용이 펼쳐집니다.
  - 기준, 판정 근거, 점수 반영 계산(규칙 점수 × 중요도 ÷ 전체 중요도), 개선 방법, 사람이 확인할 부분, 근거 문서.
  - 판정 직접 지정(통과 · 실패 · 해당 없음 · 자동 판정으로) 버튼. 지정한 값은 보드와 함께 저장됩니다.
- **프리셋 바꾸기**와 **콘솔에서 점검**(Claude 검토 포함) 버튼도 있습니다.

## v1.104.0 안전 진단 임계값을 HW 블록 · 회로 블록에 연결 (요구사항 경계 · 최악 공차)

- 진단 임계값(`DIAGTHR`)마다 다음이 붙습니다.
  - **관련 부품**(분압 저항, NTC + 풀업, 션트, 드라이버, 감시 IC …)과 그 부품이 속한 **회로 블록**, 그 회로 블록을 구현하는 **HW 블록**.
  - **경계값과 출처**: 정상 동작 전압, 상시 · 피크 전류, 주위 온도 범위(공차 온도 계수 계산에 씀).
  - **판정**: ✕ 공차 초과 · △ 가정값 포함 · ✓ 여유 충분 · – 데이터 없음.
- **경계값은 요구사항에서** 가져옵니다.
  - 전압: 요구사항 문장의 "9–16 V" 같은 범위를 씁니다. 없으면 입력 계통(12 V → 9–16 V, 24 V → 18–32 V, ISO 16750-2 기본값)입니다.
  - 전류: 모터 블록의 상시 · 피크 값입니다.
  - 온도: 요구사항의 "-40~125 °C" 같은 범위를 씁니다. 없으면 -40…125 °C(AEC-Q Grade 1)입니다.
  - 표 위 입력란에서 고친 값이 우선합니다.
- **최악 조합(EVA)** 그대로이며, 관련 공차를 모두 넣습니다: 초기 공차, 온도 계수 × 온도 범위, 기준 전압, ADC TUE, 앰프 이득 · 오프셋, 감시 IC 임계 범위.
- **VBAT 과전압**: 감시 레일에 달린 부품의 전압 정격 중 가장 낮은 값(데이터시트 핵심 수치 · MOSFET VDS)을 보호 한계로 비교합니다. 정격이 기록에 없는 부품은 「정격 미확인」으로 표시합니다.
- **TPS3823-33을 데이터시트 값으로** 고쳤습니다: VIT− 2.84 / 2.93 / 3.00 V, tWD 0.9 / 1.6 / 2.5 s, td 120 / 200 / 300 ms. 전에는 가정값 2.89–2.97 V, 1.1–2.3 s였습니다.
  - 그 결과 MCU 최소 동작 2.97 V(TC364 V_EXT)보다 감시 하한이 130 mV 낮아 **공차 초과**로 판정됩니다.
- **DRV8334-Q1**: 센스 앰프 이득 오차 · 오프셋이 기록에 없어 「데이터 없음」 행으로 표시합니다. 조용히 빠지던 전과 다릅니다.
- **화면**
  - HW 블록 다이어그램의 블록 왼쪽 위에 「임계 n · ✕m」 배지가 붙습니다(색 = 가장 나쁜 판정, 마우스를 올리면 목록).
  - 블록을 누르면 선택 패널에 그 블록의 임계값 카드가 나옵니다: 회로 블록 · 부품, 경계값 출처, 온도 범위, 공차 체인, 정상 범위, 임계값 → 실제 판정 범위, 양쪽 여유(음수면 빨강), 조언.
  - 안전 메커니즘 → 진단 임계값 표 첫 열이 「HW 블록 · 회로 블록 · 부품」이고, HW 블록 순으로 정렬됩니다.

## v1.105.0 블록 간 인터페이스 점검 (회로 생성 시 자동 보강)

새 모듈 `IFCHECK`(src/core/ifcheck.js)가 생성된 회로의 블록 사이 신호를 점검합니다. 핀 방향은 부품 핀 표(데이터시트 기록 · KiCad)에서, IC의 I/O 전압은 I/O 전원 핀(VIO 우선, 다음 VCC/VDD)이 닿은 레일에서 가져옵니다. MCU 핀은 V_EXT 레일의 GPIO로 봅니다.

| 점검 | 판정 |
|---|---|
| 오픈 드레인 출력(핀 표 open_collector · 부품 메모: DRV8334 nFAULT · SDO, A4911 FFx)에 풀업이 없음 | ✕ |
| 다른 I/O 전압 사이 신호: 출력 전압 > 수신 I/O + 0.3 V | ✕ 레벨 초과 (5.5 V 허용 입력 부품은 제외) |
| 다른 I/O 전압 사이 신호: 출력 < 0.7 × 수신 I/O | △ VIH 미달 가능 |
| MCU가 구동하는 안전 관련 입력이 리셋 중 떠 있음: 게이트 PWM(INHx/INLx/HIN/LIN) · 드라이버 EN/nSLEEP/RESETn → Low, DRVOFF → High, CAN STB → High | △ (반대 방향 풀이면 ✕) |
| 푸시풀 출력 두 개가 한 넷을 구동 | ✕ |
| IC 입력이 연결 없이 떠 있음 | △ |

- **회로 생성(2단계)에서 자동 보강**: 오픈 드레인 풀업과 리셋 중 안전 상태 풀 저항(10 kΩ)을 해당 IC 블록에 추가하고, 무엇을 넣었는지와 남은 항목을 설계 도우미에 알립니다.
  - Dadu + DRV8334: SDO 풀업, INHx/INLx 6개 풀다운, CAN_STB 풀업.
  - Dadu + A4911: RESETN 풀다운, CAN_STB 풀업.
- 저장된 예제와 프로젝트는 만들 때 회로 그대로 복원합니다. 스냅샷 `meta.ifaceFix`가 true일 때만 보강하고, 나머지는 점검 결과만 보여 줍니다. `scripts/pcbrun.cjs`로 새로 만드는 보드는 보강이 켜집니다.
- 가이드라인 회로 규칙 **sch_iface**(중요도 8, 모터 프리셋 9)를 추가했습니다. 근거에 넷별 항목이 나옵니다.
- 부품 내부 풀 저항이나 5 V 허용 입력처럼 데이터시트로만 알 수 있는 사항은 「확인」으로 남기고, 개선 문구에 근거를 확인하라고 적습니다.

## v1.106.0 외부 커넥터 신호 보호 (ESD/TVS 자동 추가 · 배터리 단락 주입 전류)

`IFCHECK.connProt`가 외부 커넥터 신호를 점검합니다. 외부 커넥터는 디버그 · 프로그래밍 헤더를 뺀 J입니다. GND · 전원 레일 · 1 A 이상 전력 넷은 대상에서 빠집니다.

- **ESD/TVS**: 커넥터 넷 자체에 TVS · ESD 다이오드가 있어야 보호된 것으로 봅니다.
  - 회로 생성 때 보호 안 된 신호 두 개마다 **PESD1CAN**(Nexperia, 2채널, VRWM 24 V, IEC 61000-4-2 접촉 23 kV)을 커넥터 블록에 추가합니다. 신호가 홀수면 마지막 하나는 두 채널을 병렬로 씁니다.
  - 24 V급을 고른 이유: 5.5 V급 ESD 다이오드는 배터리 단락(16 V) · 점프 스타트(24 V)에서 타기 때문입니다.
- **배터리 단락 주입 전류**: 신호선이 배터리 최대 전압(요구사항 `plan.vop`, 기본 16 V)에 닿을 때 직렬 저항이 MCU 핀 주입 전류를 한도 안에 두는지 봅니다.
  - 한도는 TC364 데이터시트 기록의 과부하 전류(디지털 ±5 mA · 아날로그 ±3 mA)입니다.
  - MCU 쪽에 클램프 다이오드가 있으면 통과로 봅니다(레일로 흘러드는 전류는 안내만).
  - 직렬 저항 없이 MCU 핀에 바로 가면 ✕입니다.
- **센서 공급 출력**(예: 홀 9 V)이 커넥터로 나가면, 외부 단락 시 레귤레이터 보호를 확인하라는 안내를 냅니다.
- **예비 PWM 출력 직렬 저항 100 Ω → 2.7 kΩ**: 배터리 단락 시 124 mA → 4.6 mA로 줄고, RC 2.7 µs라 kHz PWM은 통과합니다.
- 가이드라인 `sch_iface`에 배터리 단락 주입 항목이 들어가고, 기존 `sch_tvs` · `pl_esd_tvs`는 추가된 다이오드로 통과합니다.
- 설계 도우미에 추가한 보호 소자와 남은 항목을 알립니다. 저장된 예제와 프로젝트는 `meta.ifaceFix`가 true일 때만 보강합니다.

## v1.107.0 커패시터 정격 전압 디레이팅 · DC 바이어스 점검

`CAPCHECK`(src/core/capcheck.js)가 커패시터마다 걸리는 전압을 정격과 비교하고, DC 바이어스 후 실효 용량을 셉니다.

- **정격 · 유전체 · 크기 · 공차**는 품번에서 읽습니다(Samsung CL · Murata GRM/GCM/GCJ · TDK C/CGA · Panasonic EEE-F 전해). 품번이 없거나 모르는 체계면 "정격 미확인"으로만 표시합니다.
- **걸리는 전압**
  - 배터리 측 넷: 정상 최대 = 요구사항 VBAT 최대(기본 16 V), 과도 = 점프 스타트 24 V(ISO 16750-2, 12 V계). 입력 TVS가 로드덤프용이면 중앙 억제 로드덤프 35 V.
  - 레귤레이터 레일: 공칭 + 5 %.
  - 게이트 구동 노드(GVDD · VREG · 차지펌프 · 부트스트랩): 드라이버 데이터시트 기록 — DRV8334 GVDD 절대 최대 18 V(조정값 기록이 없어 상한으로), A4911 VREG 최대 11.7 V, TPS54331 BOOT–PH 8 V.
  - 커넥터 신호: 정상은 그 커넥터의 공급 전압, 과도는 배터리 단락. 그 밖 신호는 ≤ 5 V 가정.
- **판정** (차량용 디레이팅 관례): MLCC 2종은 정상 최대 ≤ 정격 50 %(80 % 넘으면 ✕), 1종 · 전해는 ≤ 80 %. 과도는 정격 이하(90 % 넘으면 여유 부족 △). 유전체 정격 온도 < 동작 온도 상한(기본 125 °C)이면 △. 품번 크기 ≠ 풋프린트, 품번 용량 ≠ 회로 값이면 △.
- **실효 용량(최악)** = 공칭 × DC 바이어스 × (1 − 공차) × (1 − 온도 계수) × (1 − 노화 5 %). DC 바이어스는 부품 체적과 용량으로 만든 근사(±30 %)라 제조사 곡선으로 확인해야 합니다. 저장 · 벌크 · 레귤레이터 · 게이트 구동 캡이 DC 바이어스로 절반 넘게 줄면 △.
- **회로 생성 때 교체** (`plan.ifaceFix`): 같은 값의 알려진 품번 중 통과하는 것으로 바꿉니다(같은 풋프린트 우선, 그다음 작은 것). 22 µF는 대안이 없으면 10 µF 50 V X7S 1210 두 개 병렬로 나눕니다. 품번과 풋프린트 크기가 다르면 풋프린트를 품번에 맞춥니다.
  - Dadu ECU(DRV8334) 결과: 확인 32건 → 2건. 남은 2건은 105 °C 전해(입력 · 인버터 벌크 470 µF)로, 125 °C 품번이나 부품 위치 온도로 수명 계산이 필요합니다.
  - 찾은 것: 입력 전해 25 V는 점프 스타트 24 V에 여유 4 % → 35 V. 벅 입력 22 µF 25 V는 16 V에서 정격의 64 % · DC 바이어스로 실효 약 5.6 µF → 10 µF 50 V × 2. DRV8334 GVDD 10 µF 25 V(72 %) → 50 V. X5R(85 °C) 17개 → X7R · X7S. 품번 크기와 풋프린트가 다른 캡 6개.
- 가이드라인 규칙 `sch_cap`(회로, 가중치 7 · 모터 8 · ECU 9)을 추가했습니다. 점수는 경고 캡 비율과 오류 수로 깎습니다.
- 저장된 예제와 프로젝트는 `meta.ifaceFix`가 true일 때만 교체를 다시 적용합니다.

## v1.108.0 전원 시퀀싱 · 크랭킹 점검

`PWRSEQ`(src/core/pwrseq.js)가 배터리 전압이 내려갈 때 레일과 IC 공급이 어떻게 되는지 최악 조건으로 따라갑니다.

- **체인**: 배터리 → 역전압 보호 강하(P-FET은 데이터시트 기록의 RDS(on) — 배터리 전압이 곧 게이트 구동이므로 6 V 미만은 −4.5 V 값 · 고온 ×1.75 · 입력 전류, 다이오드는 0.5 V) → 입력 레일 → 레귤레이터 → 파생 레일 → IC.
  - LDO: 출력 = 입력 − 드롭아웃 최대 (AMS1117 1.3 V · LM1117 1.7 V · LM317 약 2 V · TPS7B81 0.675 V · TPS7B86 0.535 V).
  - 벅 TPS54331: 입력 최소 3.5 V, 하이사이드 RDS 150 mΩ, 최대 듀티 90 %(기록에 없어 가정). EN 저전압 차단이 있으면 정지 · 재시작 전압을 씁니다.
  - IC 최소 공급(데이터시트 기록): TC364 VEXT 2.97 V(3.3 V 공급) · TLE9251V VCC 4.5 V(3.8–4.5 V는 수신만) · VIO 3.0 V · DRV8334 PVDD 4.5 V(기동 4.85 V, 로직 4.0 V) · A4911 VBB 5.5 V(3.4 V까지 출력만 off).
- **배터리 기준점**: 정상 최저(요구사항 VBAT 최소, 기본 9 V)에서는 모든 것이 동작해야 하고, 크랭킹(`plan.vcrank`, 기본 4.5 V — 차량 시동 프로파일 값으로 바꿀 것)에서는 기능별로 동작 · 일부 동작 · 정지를 보여 줍니다. 레일 · IC마다 "유지 최저 배터리 전압"을 이분법으로 구합니다.
- **시퀀싱**: 감시 IC 리셋 임계 최소가 MCU 최소 공급보다 낮은 구간, 임계 최대가 레일 공차에 걸리는지, 배터리로 먼저 켜지는 게이트 드라이버의 제어 입력이 MCU 리셋 중 안전 상태인지(IFCHECK), 입력 저전압 차단 유무.
- **전원 · GND 핀 배치 대조**: 회로 블록이 붙인 핀 이름을 데이터시트 기록 핀 표와 비교해, 전원 · GND 핀에 다른 넷이 붙으면 ✕.
- Dadu ECU 결과:
  - ✕ **TPS3823 감시 IC 핀 배치가 데이터시트 · KiCad와 다름**: 회로는 2번 = VDD, 3번 = GND, 5번 = WDI인데 실제는 2번 = GND, 3번 = MR, 5번 = VDD. 이대로면 +3V3이 GND에 단락되고 MR이 GND라 리셋이 계속 걸립니다. (수정은 별도 확인 후)
  - △ +9V 홀 전원(LM317, 드롭아웃 약 2 V)은 배터리 11.1 V 이상에서만 조정 유지 — 정상 최저 9 V에서 약 6.8 V.
  - △ TPS3823-33 임계 최소 2.86 V < TC364 최소 2.97 V.
  - 크랭킹 4.5 V에서 +5V 약 3.7 V · +3V3 약 2.4 V → MCU · CAN 정지(리셋), DRV8334는 로직 · SPI만. +3V3은 배터리 약 5.5 V까지 유지.
- 가이드라인 규칙 `sch_pwrseq`(회로, 가중치 8 · 모터 9 · ECU 10). 결과는 생성 보드에 `B.pwrseq`로 붙어 다니며, 생성 정보가 없는 보드는 해당 없음입니다.

## v1.109.0 TPS3823 핀 배치 수정 · 예제 6개 다시 배치 · 배선

- **TPS3823 감시 IC 회로 블록 핀 배치를 데이터시트 · KiCad(TPS3823-xxDBV)대로 고쳤습니다**: 1 RESET · 2 GND · 3 MR(미사용 → VDD) · 4 WDI · 5 VDD.
  - 이전에는 2번(실제 GND)에 +3V3, 3번(MR)에 GND, 5번(VDD)에 WDI가 붙어 있었습니다. 그대로 만들면 +3V3이 GND에 단락되고 리셋이 계속 걸립니다. v1.108.0의 전원 · GND 핀 배치 대조가 찾았습니다.
- 감시 IC를 쓰는 예제 6개를 `pcbrun`으로 다시 배치 · 배선했습니다. 생성 때 자동 보강(풀 저항 · ESD · 커패시터 교체, `meta.ifaceFix`)도 들어가 부품이 늘었고, 원래 시드로는 모두 미연결 2–3건이 남아 시드를 다시 골랐습니다.

| 예제 | 크기 | 설정 | 결과 |
|---|---|---|---|
| Dadu 8층 | 100 × 65 | IR2104 · 시드 2 · 입력 FET D2PAK-7 | 미연결 0 · DRC 0 · 비아 통과 |
| Dadu 8층 양면 | 85 × 55 | IR2104 · 시드 10 · 입력 FET DPAK 유지 | 미연결 0 · DRC 0 (입력 Q1 비아 점검은 이전처럼 미달) |
| Dadu A4911 양면 | 90 × 60 | 시드 2 · `--no-pincap` | 미연결 1(PH_W_HO, 이전 판도 1건) · DRC 0 |
| Dadu A4911 10 A / 40 A | 90 × 60 | 시드 1 | 미연결 0 · DRC 0 · 비아 통과 |
| Dadu ECU DRV8334 | **105 × 75** (이전 100 × 70) | 시드 2 | 미연결 0 · DRC 0 · 비아 통과 |
| ELD A4911 | 80 × 55 | 시드 2 · `--no-pincap` | 미연결 0 · DRC 0 · 션트 GND 귀환 비아 R16 · R25 +35 °C 미달 |

- 저장된 예제 메타에 `ifaceFix: true`와 `params`가 들어가 같은 회로로 복원됩니다. 실행한 시드는 약 50개이며, 남은 미연결은 대부분 게이트 드라이버 주변 로직 신호였습니다.

## v1.110.0 감독 배선 (`route --ai`) · 배선 진단 (`diag`)

알고리즘이 배선한 뒤 남은 문제를 진단하고, 감독자가 처방을 내려 고치는 단계를 넣었습니다. 감독자는 Claude(연결돼 있을 때)이고, 없으면 규칙입니다.

- **진단 `ROUTEDIAG.diagnose`** (src/route/routediag.js · 콘솔 `diag`): 남은 연결마다 양 끝 핀(부품 · 핀 · 면 · 미세 피치 · MCU 핀 여부), 핀을 둘러싼 배선, 두 끝을 잇는 통로(폭 1.2 mm)를 막는 넷과 층, 통로 위 부품(옮길 수 있는 소형 수동 부품 표시), MCU 핀 교환 후보, 전류 폭 · 비아 전류 미달, 점수(미연결 · DRC ×1000, 전류 폭 ×500, 비아 ×100).
- **처방 도구**
  - `route --nets A,B --rip N1,N2,… --first A,B`: 지정한 넷의 자동 배선을 뜯고, A · B를 먼저 깐 뒤 뜯은 넷을 다시 깝니다.
  - **뜯을 때 전력 동박 채움과 스티칭 비아도 걷어 냅니다**(끝에 다시 채움). 채움은 신호 배선 뒤에 깔리므로, 그대로 두면 다시 까는 넷이 원래 자리로도 돌아가지 못했습니다. 이것이 없을 때는 규칙 처방이 6건 중 0건을 고쳤고, 넣은 뒤에는 아래 결과가 됐습니다.
  - `pinswap --nets N --apply --route`(지정 신호만), `move`, `route --nets N --exp …`.
- **감독 루프 `cliSupervise`** (`route --ai [--rounds 4] [--rules] [--no-pinswap]`, `supervise`는 지금 상태에서 감독만): 처방마다 채점해 나빠지면 되돌리고, 전체가 되돌리기 한 번으로 묶입니다. 과정은 콘솔에 남습니다.
  - Claude: 진단서와 이미 시도한 처방을 받아 콘솔 도구로 명령을 실행합니다(회차당 최대 8개, `unroute` · `reset` · `board` 등은 금지).
  - 규칙: ① 실패한 넷 전부를 묶어 핀 주변 · 통로 넷 8개를 뜯고 재배선 → ② 16개까지 넓혀 깊게 탐색 → ③ 넷별 MCU 핀 교환 · 통로 위 부품 이동 · 깊은 탐색.
- **규칙 감독 실측** (헤드리스, 원래 실패하던 배치 8건): 4건 해결(Dadu A4911 시드 2, ECU 100 × 70 시드 16 · 7, ELD 시드 9), 1건 개선(ELD 시드 5: 3 → 1), 3건 그대로(ELD 시드 2, ECU 시드 6 등). Claude 감독은 이 환경에서 호출할 수 없어 실측하지 못했습니다.
- 예제 갱신: Dadu A4911 양면은 미연결 1 → 0, Dadu ECU는 105 × 75 → 다시 100 × 70.
- `scripts/pcbrun.cjs --log`: 콘솔 기록을 `<tag>.cli.txt`로 남깁니다.
- 알려진 한계: 비아 전류 미달은 진단만 하고 처방 도구가 없습니다. `pinswap`은 이미 "가장 가까운 핀"으로 판단된 신호는 바꾸지 않아 이번 실측에서는 효과가 없었습니다.

## v1.111.0 배선기 4단계: 막는 넷 뜯고 실패한 넷부터 재배선 (실측으로 고른 것)

"AI 하이브리드 배선" 문서의 전략 1·2를 학습 없이 넣어 보고, 같은 배치 12건(ECU 3 · ELD 3 · Dadu A4911 4 · Dadu 2)으로 실측했습니다. 기준은 미연결 합계 18 · 통과 2건입니다.

| 시도 | 미연결 합계 | 통과 | 판정 |
|---|---|---|---|
| 혼잡도 예측(RUDY, 셀 2.5 mm)으로 배치 고르기 | — | — | **버림**: 시드별 실제 미연결 수와 순위 상관 −0.40 … 0.17 (ECU · ELD 각 15건, 셀 크기 · 용량 바꿔도 같음) |
| 갈등 그래프 순서 (경계 상자 안 다른 넷 패드 수가 적은 넷 먼저) | 22 | 4 | **버림**: 어느 넷이 남는지만 바뀜 |
| 가장 갇힌 핀 먼저 | 20 | 3 | **버림** |
| **실패한 넷 주변 · 통로의 넷을 뜯고 실패한 넷부터 재배선** | **6** | **7** | **채택** |

- 채택한 단계(`ROUTEJOB` 4단계, `--no-victim`으로 끔): 기본 배선 · PathFinder · 미세 피치 재시도 뒤에도 남은 넷이 있으면, 그 넷의 패드 0.9 mm 안과 직선 통로 1.2 mm 안에 자동 배선이 있는 신호 넷 8개(안 되면 16개)를 뜯고, 실패한 넷 → 뜯은 넷 순서로 다시 깝니다. 미연결이 줄 때만 남깁니다. 전력 동박을 채우기 전이라 동박을 걷을 필요가 없습니다. 필요할 때만 5–25초 더 걸립니다.
- 기존 1단계 뜯기는 패드 근처 3개 넷 · 넷당 3회까지였고, 이것이 좁았던 것이 남는 1–3개 넷의 주원인이었습니다. 배치 문제(혼잡)나 순서 문제가 아니었습니다.
- ELD 예제는 원래 설정(시드 5)으로 돌아와 비아 전류 미달이 없어졌고, 테스트의 예외도 걷었습니다.
- 남은 5건(ECU 시드 6, ELD 시드 9, Dadu A4911 3건)은 1–2개 넷이 남으며, `route --ai` 감독의 대상입니다.

## v1.112.0 감독 처방: 2핀 부품 180° 돌리기 (교차 풀기) — 핀 탈출 단계는 만들지 않음

남은 실패 4건(ECU 시드 6, ELD 시드 9, Dadu A4911 2건)을 그림으로 확인했습니다. 원인은 "미세 피치 핀이 이웃 배선에 갇힘"이 아니었습니다.

- 남는 넷은 모두 게이트 드라이버의 게이트 쪽(0.5 mm 피치)에서 2–8 mm 떨어진 2핀 부품(게이트 저항 · 부트스트랩 캡)으로 가는 넷입니다.
- 예: ECU 시드 6의 PH_W_VB — 드라이버 핀 순서는 V_VB · W_VB · W인데 부트스트랩 캡 C40은 W 패드가 위, VB 패드가 아래라 두 연결이 교차합니다. 위층에서는 풀 수 없고, 그 자리에 비아 놓을 틈이 없습니다.
- 그래서 핀마다 탈출 스텁을 미리 까는 단계는 만들지 않았습니다(이 실패들에는 맞지 않음).

넣은 것:
- 진단: 실패한 넷 끝의 2핀 부품마다 "180° 돌리면 두 연결이 몇 mm 짧아지는지"(가장 가까운 같은 넷 패드 기준)를 계산해 `rotate REF 180 후보`로 표시.
- 규칙 처방 0번: 후보가 있으면 `rotate REF 180 --no-route` → `route --nets … --rip … --first …`. Claude 지시문에도 추가.

실측(규칙 감독 2회차, 남은 4건): ELD 시드 9 해결(뜯기 + 동박 걷기). 나머지 3건은 돌리면 그 넷은 풀리지만 옆 넷이 대신 남았습니다(ECU: PH_W_VB → PH_V_VB, Dadu: PH_U_LSS → PH_U_LO). 드라이버 게이트 쪽과 FET 사이 간격 자체가 좁은 것이 원인으로 보이며, 배치(드라이버–FET 간격 `--drv-gap`, 게이트 부품 정렬)에서 풀어야 합니다.

12건 누계: 기본 배선 통과 7 → 감독 포함 8. 남은 것은 게이트 쪽 3건과 전류 폭 미달 1건(Dadu 시드 3 PH_W).

## v1.113.0 배치 단계 시도 두 가지 — 뚜렷한 이득 없음 (옵션으로만 남김)

게이트 쪽 실패를 배치에서 풀어 보려고 두 가지를 같은 12건으로 실측했습니다. 기준(v1.111.0 배선기): 미연결 합계 6 · 통과 7.

| 시도 | 미연결 합계 | 통과 | 판정 |
|---|---|---|---|
| 2핀 부품 180° 정렬 (모든 2핀 부품, 0.3 mm 이상 이득) | 5 | 7 | 차이 없음 (어느 건이 남는지만 바뀜) |
| 2핀 부품 180° 정렬 (두 패드 모두 신호 넷, 0.15 mm 이상) | 5 | 7 | 차이 없음 — ECU 시드 6의 PH_W_VB 교차는 풀렸으나 PH_NFAULT가 남음 |
| 드라이버–FET 간격 12 mm (Dadu A4911, 90 × 60, 기준과 겹치는 4건) | 3 → 6 | 2 → 2 | 나빠짐 (보드가 작아 간격만큼 다른 곳이 좁아짐) |

- 2핀 정렬은 `reset|place --untangle`로만 켭니다. 기본으로 켜면 모든 배치가 달라지고, 기존 BLDC 예제의 PathFinder 테스트에서 미연결 1건이 새로 생겼습니다.
- 간격 기본값은 바꾸지 않았습니다.
- 결론: 남은 실패(12건 중 4건, 각 1–2개 넷)는 이 보드 크기에서 드라이버 게이트 쪽 용량의 한계에 가깝습니다. 규칙으로 더 줄이기는 어렵고, 보드를 조금 키우거나(ECU 105 × 75는 통과) Claude 감독의 판단에 맡길 부분입니다.

## v1.114.0 시스템 설계에서 고른 부품이 회로가 되게: TPS7B86 · IAUC60N04S6N050H · TJA1443AT · TLF35584 — 리셋 넷 수정

시스템 다이어그램 점검의 "부품은 기록만 되어 있고 회로는 라이브러리 기본 구성으로 만들어집니다" 4건을 없앴습니다.

- **TPS7B86-Q1 (9 V 홀 전원)**: 3.3 / 5 V가 아닌 LDO 블록에서 고른 부품의 기준 전압이 기록에 있으면(`LDO_VFB`, TPS7B86 0.65 V) 그 부품과 FB 분압으로 만듭니다. 9 V → 127 kΩ(E96) / 10 kΩ = 8.90 V. EN은 입력에 묶습니다. 전원 점검의 +9V 유지 최저 배터리가 11.1 V(LM317) → 9.6 V.
  - 고정 LDO 경로는 FB/NC 핀만 개방으로 두고, FB · ADJ만 있는 가변 부품(LM317 등)은 전처럼 기본 회로로 돌립니다.
- **IAUC60N04S6N050H**: 레코드를 초안 → 완료. 값은 데이터시트 Rev. 1.0 사본으로 다시 대조했고, 핀 표는 핀 DB(데이터시트 1쪽 그림) 기준을 옮겼습니다.
- **TJA1443AT**: NXP 데이터시트 Rev. 2의 핀 표(SO14)를 `datasheets/pins.json`에 넣어 CAN 블록이 이 부품으로 생성됩니다. VBAT → 배터리 레일 + 100 nF, EN · STB_N 10 kΩ 풀다운(액티브 LOW 대기 입력은 리셋 중 Standby 유지), ERR_N 풀업, WAKE 10 kΩ로 GND, INH 개방(경고). 레코드에 공급 범위 · 저전압 감지 · 소비 전류를 채웠고, 전원 점검에 VCC 4.5 V · VIO 2.95 V · VBAT 4.5 V를 넣었습니다.
- **TLF35584 (`pmic` 블록)**: 전원 블록의 부품이 TLF35584이고 구현이 ldo / buck / supervisor뿐이면 PMIC 블록 하나로 바꿉니다.
  - 스텝다운 2.2 MHz(FRE 개방) 4.7 µH + 22 µF + FB–PG 100 nF, QUC → +3V3(QVVS1은 +5V), QCO → +5V, QVR → VREF_5V, QST → VSTBY(1 µF × 2), 트래커 캡, WAK 10 kΩ로 배터리.
  - ROT → MCU 리셋, WDI · SPI(SCL/SDI/SDO/SCS) · INT · ERR는 MCU 핀에 배정. SS1/SS2는 넷만 만듭니다.
  - 스텝업 단은 넣지 않습니다(BSG · RSH · RSL · STU = GND, DRG 개방): 배터리 6 V 이상에서만 동작. 전원 점검은 PMIC 레일을 "입력 6 V 이상이면 유지"로 봅니다.
  - **확인 필요(생성 경고로 표시)**: 스텝다운 환류 다이오드 필요 여부(전력 GND 핀이 있어 동기식으로 보고 넣지 않음), 트래커 캡 값, VCI = GND 처리. 데이터시트 PDF를 직접 열지 못해 검색 발췌와 Infineon 지원 안내로 확인한 범위입니다.
- **리셋 넷 버그 수정**: 감시 IC 블록이 MCU 종류를 MCU 블록이 만들어지기 전에 물어 항상 `NRST`를 썼습니다. AURIX는 리셋 핀이 `PORST`라 **TPS3823 RESET 출력이 MCU에 연결되지 않았습니다**(저전압 · 워치독 리셋이 MCU에 전달 안 됨). 새 설계(`plan.rstFix`)는 계획의 MCU 블록에서 넷을 정합니다. 저장된 예제 6개는 기록된 회로(`NRST`) 그대로 열리며, 고치려면 다시 배선해야 합니다.
- `scripts/pcbrun.cjs --pick sbc=TLF35584QVVS2,canx=TJA1443AT`: 시스템 설계의 부품 선택을 지정. 네 부품을 모두 고른 Dadu(A4911, 8층 100 × 65, 시드 1)는 오류 없이 생성 · 배치 · 배선되고 미연결 3건이 남았습니다(크기 · 시드 조정 전).

## v1.115.0 예제 6개: 리셋 연결 수정 후 다시 배치 · 배선

감시 IC RESET 출력이 MCU 리셋 핀(PORST)에 이어지도록(`meta.rstFix`) 예제 6개를 다시 만들었습니다. 넷 하나가 바뀌자 원래 시드는 6개 중 2개만 통과해 시드를 다시 골랐습니다(약 45회 실행).

| 예제 | 크기 | 설정 | 미연결 · DRC · 전류 폭 | 비아 전류 |
|---|---|---|---|---|
| Dadu 8층 | 100 × 65 | 시드 5 | 0 · 0 · 충족 | 션트 R28 +25 °C 미달 |
| Dadu 8층 양면 | 85 × 55 | 시드 13 | 0 · 0 · 충족 | 입력 Q1(DPAK) · 션트 R28 +41 °C 미달 |
| Dadu A4911 양면 | 90 × 60 | 시드 8 | 0 · 0 · 충족 | 통과 |
| Dadu A4911 10 A / 40 A | 90 × 60 | 시드 1 | 0 · 0 · 충족 | 통과 |
| Dadu ECU DRV8334 | 100 × 70 | 시드 1 · `route --ai` | 0 · 0 · 충족 | 통과 |
| ELD A4911 | 80 × 55 | 시드 10 · `--no-pincap` | 0 · 0 · 충족 | 통과 |

- 관찰: Dadu 20 A 구성에서 PH_W 유효 폭이 필요 폭 6.14 mm에 0.02 mm 모자라 탈락하는 시드가 많았습니다(콘솔 표는 ✓, `pcbrun`의 판정은 엄격 비교). 션트 GND 귀환 비아가 7–9개에서 +25 ~ 41 °C로 걸리는 경우도 잦습니다 — 비아 보강 도구가 필요한 지점입니다.
- 테스트: 모든 예제 메타에 `rstFix`가 있고, Dadu 8층에서 PORST 넷이 TPS3823과 TC364를 잇고 배선돼 있는지 확인합니다.

## v1.116.0 패드 테두리 비아 (`AUTOROUTE.rimVias`)

전류가 지나는 단자(션트 · FET · 입력 단자)의 비아가 뜨거운데 주변에 그 넷의 동박이 없어 비아 팜이 자리를 못 찾는 경우를 위한 마지막 단계입니다.

- 내층 플레인이 있는 넷(GND · 전원 플레인)에서, 단자 자기 패드의 안쪽과 테두리(비아가 패드에 0.15 mm 이상 겹치는 위치)에 0.6 / 0.3 mm 비아를 놓습니다. 모든 층에서 다른 넷과 간격이 맞고 다른 비아와 0.15 mm 이상 떨어진 자리만 씁니다. 한 번에 3개씩, 점검이 통과할 때까지 최대 4회.
- 기존 팜은 "그 넷의 채움 동박이 비아 전체를 덮는 자리"만 썼고, 작은 션트 패드(2.5 mm² 미만)에는 패드 안 비아도 들어가지 않았습니다.
- 실측(같은 배치): Dadu 8층 시드 5 — 션트 R28 9개 +25 °C 미달 → 통과(+3개) · ELD 시드 5 — 션트 R16 · R25 각 3개 +38 °C 미달 → 통과(+8개) · Dadu 양면 85 × 55 시드 13 — R28 7 → 8개(+41 → +29 °C, 아직 미달), 입력 Q1(DPAK)은 그대로(관통 비아 자리가 없음).
- 배선 보고의 "단자 비아" 줄과 `powerReport.viaRim`에 개수가 나옵니다.
- **`scripts/pcbrun.cjs` 판정 수정**: 전력 동박 단계가 실패해 전력 보고가 없으면 통과로 치지 않습니다. 이번 작업 중 그 단계가 오류로 건너뛰어졌는데 "통과"로 나와 잘못된 결과를 한 번 얻었습니다(바로잡은 뒤 다시 측정한 값이 위 표).

## v1.117.0 전류 폭 판정 통일 · 전용 핀 교환 제외 · TLF35584 데이터시트 대조

- **전류 폭 판정**: 배선 보고는 유효 폭이 필요 폭의 95 % 이상이면 충족(`ok`)으로 보는데, 진단(`ROUTEDIAG.diagnose`)과 `scripts/pcbrun.cjs`는 엄격 비교여서 같은 보드가 한쪽에서는 ✓, 다른 쪽에서는 미달로 나왔습니다(예: PH_W 6.12 / 6.14 mm). 둘 다 보고의 `ok`를 따르도록 맞췄습니다.
- **`pinswap` 전용 핀 제외** (`PINREC.isFixed`): 기능이 핀에 묶인 신호 — JTAG/DAP/SWD(TMS · TCK · TDI · TDO · TRST), 리셋(PORST · NRST · ESR), 크리스털, 부트/하드웨어 설정 핀 — 는 교환 추천에서 뺍니다. 이전에는 배선 길이만 보고 TMS/TCK를 다른 GPIO로 옮기라고 추천할 수 있었습니다.
- **TLF35584 `pmic` 블록을 Infineon 데이터시트와 대조**:
  - 스텝다운은 동기식(내부 P/N MOSFET) → 외부 환류 다이오드 불필요. "환류 다이오드 확인" 경고 삭제.
  - VCI: 외부 코어 레귤레이터 미사용 시 개방(이전 GND).
  - WAK: 미사용 시 GND(이전 10 kΩ로 배터리). 배터리 연결 시 POR로 자동 기동하므로 저항 1개를 뺐습니다. STANDBY/SLEEP을 쓰려면 WAK 또는 ENA에 깨우는 신호가 필요하다는 안내를 남깁니다.
  - 트래커 QT1/QT2 캡 1–10 µF, QST 0.47–10 µF (ESR ≤ 200 mΩ) — 넣어 둔 2.2 µF, 2 × 1 µF가 범위 안임을 확인하고 설명을 값으로 바꿈.
  - 인덕터 · 프리레귤레이터 캡은 응용 회로 표 27과 일치(2.2 MHz 4.7 µH + 10–47 µF · 400 kHz 22 µH + 68–100 µF).
  - 부품 기록(`datasheets/records/TLF35584QVVS2.json`)에 위 값과 QUC 리셋 임계, SS1/SS2 상태를 추가.
- 아직 대조하지 못한 것: 응용 회로도의 보호 저항 값(ROT · INT · SS1/SS2 직렬 저항), 미사용 트래커 출력 처리 — 데이터시트 본문에 값이 없어 그대로 둡니다.
- Claude 감독 배선(`route --ai`)의 실제 Claude 판단 검증은 브라우저 연결이 필요해 이번에도 하지 못했습니다(스텁 검증만).

## v1.118.0 전류 프로파일 · 스위치별 전류 · IPC-2152 (전류 모델 2)

새로 만드는 회로 계획은 `plan.curModel = 2`입니다. 이전에 저장한 계획 · 예제(메타에 `curModel` 없음)는 이전 계산 그대로입니다(`scripts/pcbrun.cjs --param plan.curModel=1`로 비교 가능).

**1. 전류 프로파일 → RMS와 구간별 피크** (`CURRENT.profile`)
- 모터 블록(`gdrv3` · `hbridge`) 파라미터: `tper`(피크 `ipk` · `tpk`가 반복되는 주기 s, 0 = 단발) · `prof`(추가 구간 `"A@초/주기초, …"`, 예: `40@2/30, 60@0.1`).
- 동박 발열은 I²에 비례하므로 상시 폭은 주기 RMS로 잡습니다: Irms² = I²·(1 − Σt/T) + ΣIₖ²·tₖ/Tₖ. 단발 피크는 RMS에 넣지 않습니다. 예: 상시 20 A + 40 A 2 s / 30 s → 21.9 A (2 oz · ΔT 20 °C에서 6.14 → 6.97 mm).
- 피크가 여러 개면 가장 큰 것과 "더 낮지만 더 긴 것"을 모두 넷에 기록하고(`netPeak[n].more`), 폭은 구간마다의 피크 온도 상승 중 가장 큰 값으로 확인합니다.
- 주위 온도: `plan.pcb.tamb`(2단계 `board thermal --tamb 85`, PCB 콘솔 `width --tamb 85 [--tmax 105 --tmaxpk 125]`) → 허용 온도 상승 = 기판 한계 − 주위(상시 105 °C · 피크 125 °C 기본). 85 °C면 20 / 40 °C(기존 모터 보드 기본과 같음), 95 °C면 10 / 30 °C → 20 A 폭 6.14 → 9.36 mm. `dT` · `dTpk`를 직접 주면 그 값이 우선합니다.

**2. 스위치별 전류 (3상 브리지)**
- 정현파 구동에서 한 상의 위 · 아래 스위치는 전기 주기 평균으로 PWM 주기의 절반씩 도통하므로 스위치 하나(와 그 귀환 경로)의 RMS는 상전류의 1/√2입니다. 레그 귀환 넷(션트 노드 `PH_x_SNS`)의 상시 전류를 I/√2로 기록합니다(20 A → 14.1 A, 필요 폭 6.14 → 3.81 mm; 피크 40 A 2 s가 있으면 피크가 결정해 4.91 mm).
- 상 넷과 DC 링크(+12V · VIN_RAW · GND)는 그대로입니다 — DC 평균 1.06·M·cosφ·I에 벌크 캡 리플을 더하면 상전류와 거의 같습니다. 피크도 그대로 둡니다(구속 시 한 레그가 피크를 계속 도통).
- 비아 검사: 브리지 FET · 션트 단자는 넷 전류가 아니라 자기 몫(`c.It` = I/√2 ÷ 병렬 수, 피크 `c.Itpk`)으로 봅니다. 상 · 하 FET가 한 패키지인 하프브리지 부품의 상 패드는 상전류 전체로 둡니다(`c.Itx`).
- 배치 가중치와 신호 배선 회피 반경은 노드를 지나는 전체 전류(`B.netCurrentFull`)를 계속 씁니다. 처음에는 줄인 값을 썼더니 같은 시드에서 상 동박이 좁아졌습니다(100 × 65 시드 4개 중 2개 탈락 → 되돌린 뒤 4개 통과, 이전 모델과 같은 배치).
- H-브리지(DC 모터)는 한 방향으로 계속 도통할 수 있어 몫을 줄이지 않습니다.

**3. IPC-2152** (`CURRENT.ipc2152Width` · `ipc2152Rise` · `mods2152`, 선택: `board thermal --std 2152` · `width --std 2152 [--plane mm]`)
- 범용 차트(플레인 없음 · 70 mil · 3 oz)의 면적에 동박 두께 · 보드 두께 · 플레인 거리 · 열전도 보정을 곱합니다. 식과 계수는 공개 계산기 NinjaCalc의 차트 곡선 맞춤이고, 그 계산기의 예제(1 A · ΔT 40 °C → 3361 µm², 보정 0.903 · 1.092 · 0.602)를 테스트로 재현합니다. 차트 범위 밖 입력은 범위 끝으로 자르고, 동박 두께 다항식은 30 A까지만 씁니다(그 위에서는 발산).
- 플레인 거리는 내층 플레인이 있으면 보드 두께 ÷ (층수 − 1)로 추정합니다(8층 1.6 mm → 0.23 mm). `--plane`으로 실제 프리프레그 두께를 줄 수 있습니다.
- **결과는 "폭이 줄어든다"가 아니었습니다.** 2 oz · ΔT 20 °C에서:

| 전류 | IPC-2221 외층 | IPC-2152 플레인 0.23 mm | IPC-2152 플레인 없음 |
|---|---|---|---|
| 10 A | 2.36 mm | 2.10 mm | 4.85 mm |
| 14.1 A | 3.79 mm | 3.84 mm | 8.87 mm |
| 20 A | 6.14 mm | 7.10 mm | 16.4 mm |
| 40 A | 16.0 mm | 24.1 mm | 55.6 mm |

  10 A 근처까지는 비슷하거나 조금 좁고, 20 A 이상에서는 IPC-2152가 더 넓은 폭을 요구합니다. 플레인이 없는 2층 보드는 IPC-2221 외층 값의 2배 이상입니다. 그래서 기본 판정은 IPC-2221로 두고 IPC-2152는 선택 기준으로 넣었습니다.

**실측 (Dadu 20 A · 8층 · 100 × 65 · compact)**
- 시드 1 · 5 · 8 · 13: 이전 모델 4/4 통과 → 모델 2도 4/4 통과(상 동박 폭 동일, 션트 노드 필요 폭 6.14 → 3.81 mm).
- 양면 85 × 55 시드 13: 션트 R28 비아 미달(+29 °C)이 사라짐 — 션트 몫이 14.1 A로 계산되기 때문. 입력 Q1(DPAK) 1건은 그대로.
- `pcb.std=2152`(시드 5): 필요 폭 7.09 mm에서도 통과(유효 폭 8.69–10.43 mm).
- 상시 20 A + 40 A 2 s / 30 s · 주위 85 °C(시드 5): RMS 21.9 A · 필요 폭 6.97 mm, 통과.
- 단발 피크 40 A 2 s(시드 5)는 이전 모델 · 모델 2 모두 PH_U · PH_W 폭 미달 — 피크가 있으면 단자 · 부품이 달라져 이 크기 · 시드에서는 들어가지 않습니다(모델과 무관).

**한계**: 스위치 몫 1/√2는 정현파(FOC/SVPWM) 가정입니다. 6-스텝(사다리꼴) 구동은 상 RMS가 √(2/3)·I_dc이고 스위치 몫이 달라 따로 넣지 않았습니다. 넷 하나에 필요 폭 하나라는 구조는 그대로라서, 같은 넷 안의 구간별 폭(입력 단자 – 벌크 캡 – FET)은 동박 모양을 저항 격자로 푸는 다음 단계(제안 5번)가 필요합니다.

## v1.119.0 ECU 커넥터 핀 배정 — 부하 출력 사이에 한 열 띄우기

- **문제**: Dadu 20 A를 ECU 커넥터(MX150 2 × 10)로 만들면 V상 동박 유효 폭이 크기 · 시드와 무관하게 2 mm(위 1 + 아래 1)였습니다. 상 접점 열이 U · V · W로 붙어 있어 가운데 V는 양옆 동박에 막혀 커넥터에서 트랙으로만 빠져나왔습니다(100 × 65 · 100 × 70, 시드 4개 모두).
- **핀 배정** (`ecuConnector`, `plan.connGap === true` — 새 계획 기본): 부하 출력 열 사이에 한 열을 끼웁니다. 빈 접점 열을 먼저 쓰고, 모자라면 작은 신호 열(IGN · 홀 등), CAN 열은 마지막(스위칭 출력 옆을 피함). 20 A 예: `BAT×2 · GND×2 · … · CAN · U · NC · V · (신호) · W`. 접점 수가 늘지는 않습니다(20핀 그대로).
- **배치 매크로**: 부하 접점이 넓게 퍼지면 브리지 열이 입력 쪽으로 밀려 역전압 FET(Q1)이 션트(R16)와 겹쳤습니다(DRC 1건). ECU 매크로에서 Q1을 열 · 션트와 겹치지 않을 때까지 옆으로 밉니다.
- **실측** (8층 · compact, 20 A): 100 × 70 시드 1 · 8 · 13 통과(V상 8.06 mm, 미연결 0 · DRC 0 · 비아 미달 없음), 시드 5는 V상 5.16 mm로 미달. 변경 전에는 4개 모두 V상 2 mm.
- 이전에 저장한 계획 · 예제(`connGap` 없음: ELD, Dadu ECU 10 A)는 핀 배정이 그대로입니다. 새로 만들면 ELD 12핀은 `BAT · GND · CAN · ELD+ · IGN/NC · ELD−` 순서가 됩니다.

## v1.120.0 전력 경로의 "가장 좁은 곳" 표시 · 상 동박을 끊던 세 가지 원인 수정

ECU 커넥터 보드(Dadu 20 A · 8층 · 100 × 70)에서 시드에 따라 상 동박이 미달하던 원인을 위치로 추적해 고쳤습니다.

- **가장 좁은 곳 표시** (`AUTOROUTE.bottleneck` → `neck: {at, a, b}`): 유효 폭을 정하는 목의 좌표와 단자 쌍을 돌려주고, 배선 보고의 미달 넷에 `가장 좁은 곳 위 (76.8, 43) J1–Q3 · 아래 (87, 21.8) J1–Q3`처럼 씁니다. 보고(`powerReport.nets[].necks`)에는 통과한 넷도 들어 있습니다. 아래 세 가지는 이 좌표로 찾았습니다.
- **레인 이음부 목** (`AUTOPLACE.powerMacro`, ECU 매크로): 접점 구간 레인(접점 사이 중점으로 나눔)과 그 위 띠 레인(3등분)의 경계가 1.45 mm 어긋나 두 사각형이 겹치는 5.55 mm만 통로가 되었습니다(아래층 V상 4.56 mm, 모든 시드 공통). 경계를 1 mm 단 4개로 나눠 옮깁니다 → 아래층 V상 5.46 mm.
- **전력 넷 옆 GND 리턴 비아** (`AUTOROUTE.returnVias`): 우선순위 0(대전류 전원 · 구동) 넷의 비아에도 리턴 비아를 넣어, 상 넷 비아 옆 0.8 mm에 GND 비아가 생겨 그 상의 동박에 구멍을 냈습니다. 주석대로 고속 · 클록(1)과 민감 아날로그(2)에만 넣습니다.
- **FET 옆을 따라 올라가는 스테이지 배선** (`routejob` 파워스테이지 먼저 배선): 션트 노드 탭(`PH_V_SNS` → 센스 부품)이 위층에서 FET 출력 쪽 가장자리를 따라 20 mm 올라가 U · V 두 상의 출구를 3.5 → 0.6 mm로 잘랐습니다(시드 5). 스테이지의 전력 · 구동 넷이 위층에서 브리지 FET 몸체 위를 지나면 비용을 더합니다(`avQ`).
- **실측** (ECU 커넥터 · 100 × 70 · 시드 1 · 5 · 8 · 13): v1.119 3/4 통과(시드 5 V상 5.16 mm) → 4/4 통과, 상 유효 폭 8.79–10.13 mm(필요 6.14 mm), 미연결 0 · DRC 0 · 비아 미달 없음. 100 × 65(시드 5 · 13)도 폭은 통과(8.78–9.96 mm)하지만 션트 R22의 GND 비아가 +28–32 °C로 1건 남습니다.
- **회귀 확인** (단자대 · 100 × 65 · 시드 1 · 5 · 13): 모두 통과, 상 폭 7.89–10.43 mm. 양면 85 × 55 시드 13은 이전과 같이 입력 Q1 비아 1건만 남습니다.
- 시도했다가 뺀 것: 빈 간격 열의 헤더 핀을 가운데 상에 묶기 — 아래층 폭이 오히려 줄었습니다(V 4.56 → 4.2 mm). `route --lane-avoid`와 구동 넷의 레인 회피는 결과가 같아 넣지 않았습니다.

## v1.121.0 전류 용량 확보 방법 선택 (패턴 폭 외)

설계 단계(1단계 오른쪽 패널 **전류 용량 확보 방법**, 콘솔 `board current …`)와 PCB 콘솔(`width --inner … --mask … --busbar …`)에서 고를 수 있습니다. 고른 방법은 배선 보고의 유효 폭에 층별 환산 계수로 나타납니다.

| 방법 | 선택 | 유효 폭 환산 | 실제 출력 |
|---|---|---|---|
| 외층 동박 두께 | `--oz 1|2|3` | 필요 폭 자체가 줄어듦 (20 A: 2 oz 6.14 mm) | 스택 조건 |
| 내층 병렬 | `--inner on` (`--ozin 0.5|1|2`) | 내층 1 mm = (내층 oz ÷ 외층 oz) × 0.384 mm (IPC-2221 내층 차트: 같은 온도 상승에 단면 2.6배) · IPC-2152 선택 시 × 1 | 내층 신호층에 같은 넷 동박 + 비아 |
| 솔더 마스크 개방 + 납 | `--mask on` (`--solder 0.1`) | 납 두께 ÷ 7.6 만큼 구리 두께 추가 — 2 oz +19 % · 1 oz +38 % | KiCad F.Mask / B.Mask 개방 사각형 |
| 구리 버스바 | `--busbar 5x1` | 폭 × 두께를 보드 동박 두께의 폭으로 환산 (5 × 1 mm → 2 oz에서 +71 mm) | 없음 — 계산만, 버스바는 직접 배치 |

- **내층 병렬** (`B.innerPower`): 6층 이상에서 내층 신호층(8층: 3 · 6층)에도 전력 동박을 채웁니다. 기존 스루 비아(패드 비아 · 스티칭)가 층을 묶습니다. 내층은 기본 1 oz라 2 oz 외층 대비 환산 계수가 0.192로 작습니다 — 내층 2장이 외층 한 층의 약 40 %를 더합니다.
- **보고 형식**: `유효 폭 13.03 mm (위 3.66 + 내층3 6.77×0.192 + 내층6 6.77×0.192 + 아래 6.77)`. 비아 검사의 층 분담도 가중 폭으로 계산합니다.
- **패널**: 층 수 · 외층/내층 동박 · 내층 병렬 · 마스크 개방 · 버스바 · 판정 기준(IPC-2221/2152) · 주위 온도. 조작은 콘솔 명령과 같은 경로(실행 취소 가능)이고, 아래에 `상시 20 A 필요 폭 6.14 mm → 층마다 2.58 mm (패턴 폭만: 3.07 mm)`처럼 효과를 보여 줍니다.
- 스냅샷(`cap`)과 `scripts/pcbrun.cjs --param pcb.inner=on,pcb.mask=on,pcb.busbar=5x1`에도 들어갑니다.
- **실측** (Dadu 20 A · 8층 · 2 oz · compact):

| 보드 | 패턴 폭만 | 내층 병렬 |
|---|---|---|
| 100 × 65 시드 5 | U 10.43 · V 9.96 · W 7.89 mm | U 13.03 · V 12.38 · W 9.49 mm |
| 90 × 60 시드 5 | U 9.96 · V 10.12 · W 9.52 mm | U 12.35 · V 12.56 · W 9.63 mm |
| 양면 85 × 55 시드 13 | W 6.12 mm (5 % 허용으로 통과) | W 7.06 mm |

  모두 미연결 0 · DRC 0. 90 × 60은 v1.120의 배선 수정 덕에 패턴 폭만으로도 통과합니다.
- **주의**: 납 도포 두께는 공정마다 달라 추정치이고, 버스바는 그려지지 않으므로 선택하면 폭 판정이 사실상 항상 통과합니다 — 버스바 실물 배치 · 납땜 패드는 직접 확인해야 합니다. 내층 계수 0.384는 IPC-2221이 내층을 보수적으로 보는 값이라 실제 여유는 더 클 수 있습니다.

## v1.122.0 48 V 계통 회로 생성 — AMT49100 · NVTFS6H850N · APM81815 · 48 V 입력 (PCB 배치는 미완)

48 V DC 링크 · 2채널 BLAC 3상 제어기 예제를 위한 회로 생성 기능입니다. **회로 · BOM · 회로도는 생성되지만, 이 구조(단일 FET 병렬 · 브리지 2개)를 위한 파워스테이지 배치 매크로가 아직 없어 PCB는 통과하지 못합니다**(160 × 110 · 8층 · 시드 1: 미연결 4 · DRC 0 · 상 동박 미형성).

- **핀표** (`datasheets/pins.json`, 데이터시트 단자표에서 옮김): `AMT49100KJPTR-A-3`(LQFP-48 + 패드), `NVTFS6H850N`(WDFN8: S 1–3 · G 4 · D 5–8 + 드레인 플래그), `APM81815KNBJTR`(QFN-24: 단자표에 없는 4 · 6 · 8 · 20 · 22 · 24 제외, 노출 패드 VIN · PGND).
- **AMT49100** (`gdrv3 --driver AMT49100`, `allegro3` 확장): VBB · VBRG = DC 링크, VREG 12 V는 내장 벅(LX–VREG 100 µH, LX–GND 쇼트키 100 V 1 A, VBB 4.7 µF 100 V), CREG = max(10 µF, 40 × CBOOT), 펌프 캡 CP1–CP2 1 µF, VBRG 100 nF. 부트스트랩 CBOOT = 20 × Qg / VBOOT(12 V) × 1.5 → Qg 38 nC(2병렬)에서 100 nF. 센스 앰프 CS1…3은 레그 션트에 켈빈 연결. 드라이버가 여러 개면 SPI 버스를 공유하고(`DRV_SCK` · `DRV_SDI` · `DRV_SDO`, SDO는 3-상태) STRn만 따로 둡니다.
- **단일 소형 FET** (`FET1`, `gdrv3 --fet NVTFS6H850N`): 80 V · 9.5 mΩ · Qg 19 nC. 병렬 수는 패키지 하나가 버릴 수 있는 손실(약 1 W)로 정합니다 — P ≈ (I/병렬)² × RDS × 0.6 × 1.6(고온). 20 A면 스위치당 2개(FET당 0.93 W), 채널당 12개.
- **FET 내압 규칙** (`fetVneed`): 12 / 24 V 계통은 공칭의 2.5배, 36 V 이상(48 V 계통)은 80 V급(ISO 21780 동적 과전압 70 V 기준).
- **48 V 입력** (`pwr_in --vin 48`): 40 V P-FET 역접속 보호를 넣지 않고 커넥터를 DC 링크에 직접 연결(경고 표시), TVS SMCJ58A, 벌크는 100 µF · 80 V 이상(품번 미지정) + 100 V 세라믹. 30 V를 넘는 레일의 세라믹은 100 V X7R/X7S 품번(`capHV`)을 씁니다.
- **APM81815 블록** (`hvbuck`): EN = VIN, SS · FSET · SYNC · LP/PWM = VCC(0.7 ms 소프트 스타트 · 2.15 MHz · 강제 PWM), VS1 · VS2로 출력 선택(12 V = 둘 다 VCC), BIAS = VOUT, 6.8 µH · 10 µF × 2 · VCC 4.7 µF · PGOOD 풀업.
- **CAN**: `can --pick TCAN1043HDRQ1 --vsup +12V` — 버스 내압 ±70 V 품번, VSUP는 DC 링크가 아니라 12 V 레일. KiCad 핀 이름 `~{STB}` 형식을 인식. 48 V 계통에서는 24 V급 PESD1CAN과 커넥터 ESD 자동 추가를 하지 않습니다(48 V 단락 시 도통).
- `scripts/pcbrun.cjs --plan plan.json`(스크립트로 만든 계획 실행), `--shots`가 회로도 화면도 저장.
- **미완 · 가정**
  - PMIC는 TPS653850-Q1 핀표가 공개 자료에 없어 TLF35584(12 V 레일에서 공급)로 대신했습니다.
  - 파워스테이지 배치 매크로는 하프브리지 패키지(패드 10개)만 인식합니다 — 단일 FET 병렬 · 2채널용 매크로가 필요합니다.
  - APM81815 풋프린트와 WDFN8 랜드 치수는 가정값(도면 대조 필요). 100 µH 인덕터 · 100 V 세라믹 · 쇼트키 품번은 정격 기준으로 고른 후보로, 재고 · AEC 등급 확인이 필요합니다.
  - 테스트 `test/hv48.test.mjs`가 처음 만든 회로에서 결함 2건(드라이버 LX 핀 미연결, 입력에 25 V 전해 캡)을 잡아 고쳤습니다.

## v1.123.0 ECU 입력 · 출력 커넥터 분리 + 단일 FET 브리지 배치 매크로 (48 V 2채널 보드)

- **`pwr_in --conn ecu-io`** (`ecuConnectorIO`): 입력 ECU 커넥터 하나(전원 · GND · IGN · CAN)와 모터 블록마다 출력 ECU 커넥터 하나(상 출력 · 홀). 접점 병렬 수와 열 규칙은 기존 단일 커넥터와 같습니다. 단일 FET(`FET1`) 브리지의 출력 커넥터는 상 사이에 빈 열 3개를 둬 상 간격을 14 mm(셀 하나 폭)로 벌립니다 — 20 A × 3상이 MX150 20핀. 48 V 2채널 예: 입력 12핀(BAT×4 · GND×4 · CAN) + 출력 20핀 × 2. 30 V를 넘는 계통은 MX150 Mid-Voltage(60 V) 품번을 지정하라는 문구를 넣습니다.
- **배치 매크로 `AUTOPLACE.discreteMacro`** (기존 하프브리지 매크로가 해당 없을 때): 커넥터를 한 변에 일렬로(입력 → 출력들), 출력 접점 열마다 상 셀 하나 —
  - 상 동박은 접점에서 곧게 올라가는 레인(폭 5.4 mm),
  - 하이사이드 FET는 레인 왼쪽에 세로로 쌓고 소스 리드를 레인에(드레인은 +48V 플레인으로 비아),
  - 로우사이드 FET는 레인 끝을 가로지르는 한 줄로 드레인 플래그를 레인에, 소스 리드는 위로,
  - 션트는 그 바로 위(아래 패드 = 션트 노드, 위 패드 = GND).
  처음에는 로우사이드를 레인 오른쪽에 세로로 두었는데, 옆 셀 하이사이드의 드레인 비아와 게이트 배선이 션트 노드 통로를 막아(위층 0 mm) 지금 배치로 바꿨습니다.
- **병렬 스위치의 폭 판정** (`routejob` 전력 보고): 넷 전류의 일부만 흐르는 단자(`c.It` — 병렬 FET 하나)는 그 몫에 필요한 폭으로 봅니다. 단자 쌍마다 두 단자 전류 중 작은 값으로 필요 폭을 정하고, 그 비율을 넷의 필요 폭 기준으로 환산해 표시합니다(`shared`). 위층만으로 모든 단자의 몫을 감당하면(`topOk`) 층을 바꾸는 비아 검사는 하지 않습니다. **공통 구간(커넥터–첫 FET)의 20 A 폭은 따로 판정하지 못합니다** — 레인 폭(5.4 mm × 위 · 아래)으로 설계상 확보한 값입니다.
- 구동 넷 배선도 레인을 피하도록 했습니다(파워스테이지 먼저 배선 단계).
- **실측** (48 V 2채널 · 160 × 110 · 8층 · 2 oz · compact 시드 1 · `route --ai --rules`): 미연결 2(신호 `PH2_U_LSS` · `PH_INL_W`) · DRC 0 · 상 6개와 션트 노드 6개 폭 모두 충족(환산 유효 폭 7.1–12.0 mm) · 비아 미달 1건(`PH_W_SNS` Q10). 매크로 전에는 상 동박이 형성되지 않았습니다(0–5.6 mm). APM81815 가정 풋프린트의 노출 패드를 핀 열에서 0.6 mm 띄우기 전 실행은 미연결 1(GND, U2 핀 15) · 비아 미달 0이었습니다 — 시드에 따라 신호 1–3개가 남습니다.
- 시간: 배선 약 130 s, 규칙 감독 2–3회 포함 8–12분.

## v1.124.0 블록 응집 배치 — 브리지 채널마다 자기 영역 (K-Means 배치 가이드 검토 결과)

K-Means 배치 · 배선 가이드를 검토한 결과입니다. 군집으로 블록을 다시 추정하는 것은 도움이 되지 않았고(48 V 2채널 보드의 넷리스트를 스펙트럴 K-Means로 나누면 회로 블록 대비 순도 0.66 · ARI 0.15 — 블록은 회로 생성 단계에서 이미 정확히 압니다), 가이드의 **군집 응집 항**만 기존 블록 라벨로 적용했습니다. 노이즈 분리(Cannot-Link) · 열 분산 · 디커플링(Must-Link) · 넷 인력은 배치 비용 함수에 이미 있었습니다.

- **문제**: 기능 영역은 6종(입력 · 전원 · MCU · 통신 · 파워스테이지 · 센싱)뿐이라 브리지 두 채널이 '파워스테이지' 사각형 하나를 같이 썼고, 단일 FET 매크로(`discreteMacro`)는 FET 셀을 커넥터 변에 고정하지만 영역은 그 위치를 따라가지 않았습니다. 드라이버 · 게이트 저항 · 부트스트랩이 두 채널끼리 섞이고 자기 FET에서 30–60 mm 떨어졌습니다.
- **채널 사각형** (`AUTOPLACE.place`, `B.zones.blockOf` · `B.blockRects`): 매크로가 고정한 부품(FET 셀 · 션트 · 출력 커넥터)이 있는 블록은 그 고정 부품 바로 위에 블록 부품 면적 × 1.3 크기의 자기 사각형을 받고, 블록의 스테이지 부품은 공용 사각형 대신 그 사각형을 영역으로 씁니다. 다른 영역이 채널 사각형과 겹치면 남는 부분으로 줄입니다.
- **블록 안 짧은 신호 넷**(4핀 이하: 드라이버 → 게이트 저항 → 게이트, 센스 켈빈선)은 배선 길이 가중치 3배 — 게이트 루프를 셀에 붙이고 MCU로 가는 PWM · SPI 선이 거리를 부담합니다.
- **계획 플래그 `plan.cohesion`**: 새 계획 기본 1(채널 사각형). 2는 그 밖의 블록(부품 4개 이상)도 자기 중심으로 끌고, PMIC · 48 V 모듈을 전원 영역에 넣습니다(이전에는 영역이 없었음). 플래그 없는 계획 · 저장된 예제는 이전과 같습니다. 하프브리지 매크로 보드(Dadu 등)는 수준 1에서 배치가 비트 단위로 같습니다(확인).
- 영역 표시에 채널 사각형을 함께 그리고, 스냅샷에 `blockRects`를 저장합니다. `pcbrun.cjs --plan`도 `--param plan.key=val`을 받습니다.
- **실측** (48 V 2채널 · 160 × 110 · 8층 · compact · `route` 한 번, 감독 없음)

  | | 시드 1 이전 | 시드 1 수준 1 | 시드 2 이전 | 시드 2 수준 1 |
  |---|---|---|---|---|
  | 미연결 | 5 | 4 | 15 | 6 |
  | 게이트 구동 넷 배선 길이 중앙값 / 최대 (mm) | 37.4 / 105.4 | 23.6 / 53.0 | 45.7 / 88.2 | 27.4 / 46.4 |
  | 게이트 구동 넷 배선 합 (mm) | 1588 | 880 | 1587 | 962 |
  | 배선 시간 (s) | 587(동시 2개 실행) | 227 | 461 | 177 |

  DRC 0 · 전력 넷 폭은 모두 충족으로 같습니다. 배치만 보면(시드 3개 평균) 다른 채널 중심에 더 가까운 부품 68 → 16개, 게이트 넷 HPWL 중앙값 40.6 → 26 mm.
- **나아지지 않은 것**: 미연결이 0이 되지는 않았습니다. 부트스트랩 캡–드라이버 핀 거리는 시드에 따라 5–14 mm로 그대로이거나 길어졌습니다(시드 1 배선 4.9 → 9.4 mm). 드라이버 핀 넷을 강하게 당기는 규칙과 채널 사각형을 옆으로 넓히는 규칙을 시험했으나 미연결이 11–14로 늘어 넣지 않았습니다(패시브가 LQFP 핀 탈출로를 막음). 수준 2는 시드 1에서 미연결 3, 시드 2에서 11로 일관되지 않아 기본값으로 하지 않았습니다. 비아 온도 미달 1–2건은 남습니다.
- 넷 → 층 묶음 배정(가이드의 팬아웃 군집)은 적용하지 않았습니다.
- 테스트: `test/hv48.test.mjs`에 응집 테스트 추가(216개 통과).

## v1.125.0 48 V 단일 칩 안전 PMIC 블록 (A81481) — 48 → 12 V 모듈 + 12 V PMIC를 한 부품으로

48 V 2채널 BLAC 예제의 전원 구조를 `APM81815(48 → 12 V) + TLF35584(12 V PMIC)`에서 **Allegro A81481 하나**로 바꿨습니다.

- **블록 `pmic48`** (`NEWPROJ.LIB.pmic48`, 전원 영역): 입력 48 V 직결 → 벅 1 `+12V`(12.5 V) → 벅 2 5.4 V → LDO 5개(`+3V3` µC · `+5V` · `V5_AON` 상시 · `V5P1` · `V5P2` 보호 센서 출력), NPOR → MCU 리셋, 워치독 입력 `WDI`, SPI, FFn · WD_Fn(풀업) · POE · DIAG. 인덕터 2개 · 부트스트랩 2개 · 입출력 커패시터(48 V 쪽은 100 V 부품).
- **공개된 사실** (Allegro 제품 페이지 · 보도자료): 입력 12–72 V · 절대 최대 80 V, 벅 2개(12.5 V · 5.4 V)가 LDO 5개(1 %)에 공급, 3중 워치독, ASIL D 대응, AEC-Q100 Grade 0, QFN 6 × 6 mm. 출시 전(샘플 요청 단계)이라 데이터시트가 공개되지 않았습니다.
- **가정한 것**: 핀 번호와 핀 이름(40핀 QFN, A81411 계열 이름 기준), LDO 5개의 용도 배분, 벅 스위칭 주파수와 인덕터 · 커패시터 값(22 µH · 4.7 µH), ENBAT 기동 방식. `datasheets/pins.json`의 `A81481` 항목에 "ASSUMED PIN MAP"으로 적었고 계획 경고에도 나옵니다. 실제 데이터시트로 바꾸기 전에는 출도할 수 없습니다.
- CAN 트랜시버 VSUP은 PMIC의 12.5 V, VCC는 PMIC 5 V를 씁니다. 게이트 드라이버(AMT49100)는 이전처럼 48 V에서 직접 동작합니다.
- **실측** (160 × 110 · 8층 · compact · 시드 1 · `route`): 부품 208개(이전 구조와 같은 수 — IC 1개와 인덕터 수는 같고 주변 커패시터가 늘어남), 미연결 6(모두 신호: MCU ↔ 드라이버 PWM 4 · 게이트 1 · 진단 1), DRC 0, 전력 넷 12개 폭 모두 충족(상 9.67–11.35 mm / 필요 6.14 mm), 비아 온도 미달 없음. `route --ai --rules`는 같은 6건이지만 PH2_W 전력 넷이 끊겨 채택하지 않았습니다.
- `hvbuck` · `pmic` 블록은 라이브러리에 남아 있습니다(다른 계획 · 12 V 보드용). 테스트 217개 통과.

## v1.126.0 배선 오케스트레이션 1단계 — 기능별 담당 + 검증 게이트 (`route --ai --agents`)

기능별 에이전트 오케스트레이션의 첫 단계입니다. 에이전트가 선을 직접 긋지 않고, 미연결을 담당별로 나눠 한 번에 한 가지 처방을 내고, 검증기가 단계마다 채택 여부를 판정합니다. 이번 단계의 에이전트는 규칙 기반입니다(Claude 호출은 다음 단계).

- **담당 배정** (`ROUTEDIAG.ownerFn`): 넷마다 담당 하나 — 파워스테이지(레일 · 상 · 션트 노드) → 게이트 · EMC(게이트 구동 · 부트스트랩 · 드라이버 전원) → 센싱 → MCU 탈출(MCU 핀에 닿는 신호) → 일반 신호. 진단에 `open[].owner` · `byOwner` · `openNets`가 추가됩니다.
- **검증 게이트** (`ROUTEDIAG.verdict`): [전력 넷 미연결 · DRC · 전류 폭 미달 · 게이트 넷 미연결 · 신호 미연결 · 비아 전류 미달]을 앞에서부터 비교해 상위 항목이 나빠지면 되돌립니다. 연결돼 있던 전력 넷이 끊기면 다른 항목과 무관하게 거부합니다. 기존 감독은 합산 점수(미연결 · DRC 1000, 전류 폭 500, 비아 100)라 신호 하나를 얻고 상 전력 넷을 잃는 교환을 "나빠지지 않음"으로 받아들였습니다.
- **오케스트레이터** (`ROUTEDIAG.agentPlan`, `cliOrchestrate`): 우선순위가 가장 높은 담당의 미연결 넷에만, 아직 안 쓴 처방 하나(부품 180° 회전 · 주변 넷 뜯고 먼저 배선 · MCU 핀 재배정 · 통로 위 부품 이동 · 깊은 탐색)를 실행합니다. 어느 담당도 전력 넷을 뜯지 않고, 하위 담당은 게이트 넷을 뜯지 않습니다. `--steps N`(기본 14).
- 결과 보고에 담당별 채택 · 변화 없음 · 거부 건수와, 남은 미연결의 담당 · 추정 원인(`ROUTEDIAG.agentText` · `causeOf`)이 나옵니다.
- **실측** (48 V 2채널 · A81481 · 160 × 82 · 8층 · 시드 1, 같은 `route` 결과에서 출발: 미연결 6 = 게이트 4 · 신호 2)

  | | 기존 감독 `--ai --rules --rounds 4` | 오케스트레이션 `--ai --agents` |
  |---|---|---|
  | 미연결 | 6 → 2 (둘 다 게이트 넷: PH2_LX · PH2_U_VB) | 6 → 1 (신호 PH_STRN) |
  | 게이트 넷 미연결 | 4 → 2 | 4 → 0 |
  | DRC · 전류 폭 미달 | 0 · 0 | 0 · 0 |
  | 비아 온도 미달 (GND R19) | +36 → +90 °C | +36 °C 그대로 |
  | 처방 | 상 전력 넷(PH_U · PH2_W)까지 뜯음 | 14단계: 채택 4 · 변화 없음 7 · 검증 거부 3 |
  | 걸린 시간 | 257 s | 1741 s |

- **한계**: 약 7배 느립니다 — 단계마다 재배선 + 전체 진단을 하고, 효과 없던 깊은 탐색 한 번이 170 s입니다. 한 보드 · 한 시드의 결과입니다. 미연결 0은 아닙니다(PH_STRN: MCU 탈출 담당의 처방 3건이 모두 변화 없음). 배치 · 플로어플랜 담당은 아직 없습니다.
- 테스트: `test/routediag.test.mjs`에 담당 배정 · 처방 순서 · 검증 판정 테스트 추가.

## v1.127.0 배선 오케스트레이션 속도 개선 — 같은 출발점에서 1839 s → 545 s

단계별 시간을 재서(`CLI.orch.steps[].t` = 처방 실행 · 진단 · 되돌림 초) 느린 곳을 고쳤습니다. 기준 실행(160 × 82, 미연결 6에서 출발, 14단계 1839 s)의 내역: 부품 이동 2건 870 s(47 %), 깊은 탐색 3건 445 s(24 %), 뜯고 재배선 8건 280 s, 진단 80 s.

- **부품 이동**: `move`가 스스로 재배선(전력 동박 아래에서 207 s)한 뒤 다시 깊은 배선(217 s)을 했습니다 → `move … --no-route` 후 그 부품의 신호 넷을 `--refill` 부분 배선 한 번으로(약 60 s).
- **깊은 탐색**: 전력 동박을 걷지 않고 탐색해 자리를 못 쓰고 150 s씩 걸렸고 한 번도 성공하지 못했습니다 → `--refill --exp 1200000`, 실행당 1회(`--deep N`). 바꾼 뒤에는 60 s에 게이트 넷 하나를 이었습니다.
- **같은 처방 반복 금지**: 처방 기록을 넷 단위로 둡니다(이전에는 미연결 넷 묶음 단위라 묶음이 바뀌면 같은 넷에 같은 처방을 반복). 채택된 변화가 있으면 값싼 '뜯고 재배선'만 다시 허용합니다.
- **변화 없는 단계도 되돌림**: 검증이 '같음'이라고 한 단계는 미연결 넷을 서로 맞바꾸며 왕복했습니다(PH2_U_VB ↔ PH2_U_LSS) → 나아진 단계만 남깁니다.
- **담당 교대**: 한 담당이 연속 3번 실패하면 다음 담당으로 넘어갑니다(`--patience N`, `ROUTEDIAG.agentFeedback`).
- 결과 보고에 걸린 시간(처방 · 진단 · 되돌림)이 나옵니다. `pcbrun.cjs --from snap.json`으로 저장한 보드 상태에서 바로 시작할 수 있고 결과 JSON에 `orch`가 실립니다.
- **실측** (48 V 2채널 · A81481 · 8층)

  | 출발 상태 | 이전(v1.126) | 지금 |
  |---|---|---|
  | 160 × 82 시드 1 · 미연결 6 (게이트 4 · 신호 2) | 미연결 2 · 비아 미달 1 · 14단계 · 1839 s | 미연결 1 · 비아 미달 0 · 11단계 · 545 s |
  | 160 × 85 시드 2 · 미연결 15 (게이트 7 · 신호 8) | (실행 안 함) | 미연결 7 (게이트 4 · 신호 3) · 17단계 · 1003 s |

  두 실행 모두 DRC 0 · 전류 폭 미달 0. 시드 2에서 검증기가 상 전력 넷(PH2_V)을 끊는 처방 1건과 DRC를 만드는 처방 1건을 거부했습니다.
- **남은 것**: 단계당 50–60 s(뜯고 재배선 30–50 s + 진단 5–9 s)가 바닥입니다 — 재배선마다 전력 동박 전체를 걷고 다시 까는 비용으로, 이번에는 손대지 않았습니다. 미연결 0은 아닙니다. 같은 보드라도 실행마다 결과가 조금 다릅니다(v1.126의 같은 출발점 실행은 1건, 시간 측정 재실행은 2건).

## v1.128.0 전력 동박이 깔린 보드의 검사 속도 — 오케스트레이션 545 s → 279 s (같은 단계 · 같은 결과)

"건드린 영역만 다시 깔기"를 하려고 재배선 한 단계를 함수별로 쟀더니(노드 · JS 커널, 95 s), **동박을 까는 일 자체는 1.5 s**였고 시간은 그 뒤의 검사에 들고 있었습니다: 연결 검사 `PCBEDIT.ratsnest` 41.6 s(8회 · 회당 5 s), DRC 15 s, 진단 14.6 s, 짧은 미연결 잇기 14.6 s, 층 스티칭 11.8 s, 섬 정리 6.8 s. 그래서 부분 채움 대신 검사를 고쳤습니다.

- **원인**: `AUTOROUTE.bboxOf`가 사각형의 경계 상자를 외접원(반대각선)으로 잡았습니다. 전력 동박은 0.1 mm 높이의 긴 띠 약 2만 개로 저장되는데, 40 × 0.1 mm 띠가 40 × 40 mm 상자를 차지해 공간 해시 칸 수백 개에 들어가고, 칸마다 쌍 비교가 폭증했습니다(GND 한 넷의 섬 찾기 4.5 s).
- **수정**: 경계 상자를 회전을 반영한 정확한 범위로(각도 0이면 hw · hh 그대로). 축에 나란한 두 사각형의 간격은 닫힌 식으로 계산(분리축 계산과 같은 값). `PCBEDIT.drc`도 같은 상자를 씁니다.
- **실측** (48 V 2채널 · A81481 · 160 × 82 · 8층, 동박 조각 20,988개)

  | | 이전 | 지금 |
  |---|---|---|
  | 연결 검사 1회 (노드) | 7.1 s | 0.36–0.40 s |
  | DRC 1회 (노드) | 7.4 s | 1.0 s |
  | 뜯고 재배선 1단계 (노드) | 95 s + 진단 14.6 s | 34.6 s + 진단 1.6 s |
  | 오케스트레이션 11단계 (브라우저) | 545 s | 279 s |
  | 　그중 단계별 진단 | 4.3–5.4 s | 0.6–0.9 s |
  | 처음부터 `route` (브라우저) | 92.8 s | 77.9 s |

  오케스트레이션은 11단계의 처방 · 판정이 이전과 똑같고 결과도 같습니다(미연결 1 · DRC 0 · 비아 미달 0). 처음부터 배선한 결과도 미연결 넷 6개 · 전력 넷 폭이 같습니다.
- **부분 채움은 넣지 않았습니다**: 채움 + 스티칭 + 패드 비아 + 병목 측정을 합쳐도 단계의 약 8 s(노드 기준)라 얻을 것이 작고, 영역 경계에서 동박이 끊길 위험이 있습니다. 이제 단계 시간의 대부분은 배선 탐색 자체입니다.
- 테스트: 경계 상자 · 간격 계산 테스트 추가.

## v1.129.0 배선 오케스트레이션 2단계 — Claude가 담당별로 처방 (`route --ai --agents`)

Claude를 쓸 수 있으면(claude.ai 아티팩트의 `sample`, 또는 로컬 AI 설정) 처방을 Claude가 고릅니다. 차례 정하기와 판정은 그대로 코드가 합니다.

- **역할 분담**: 누구 차례인지(`ROUTEDIAG.agentNext` — 우선순위 · 연속 3회 실패 시 교대)와 단계별 채택 판정(`verdict`)은 코드, **어떤 처방을 쓸지만 Claude**. 단계마다 한 번 묻고 JSON 하나(`{"cmd","why"}` 또는 `{"pass":true}`)를 받습니다.
- **Claude가 받는 것** (`ROUTEDIAG.agentPrompt`, 약 3,000–3,700자): 자기 역할과 목표, 검증 순서, 담당 미연결의 진단(끝 핀 · 핀을 둘러싼 넷 · 통로를 막는 넷 · 옮길 수 있는 부품 · 핀 재배정 후보), 주변의 뜯으면 안 되는 전력 넷, 이 담당이 이미 시도한 처방과 검증 결과, 다른 담당이 방금 바꾼 것, 규칙 엔진의 다음 제안(참고).
- **코드가 강제하는 규칙** (`ROUTEDIAG.agentCheck` — 답이 뭐라고 하든): `route` · `rotate` · `move` · `pinswap`만 허용(`unroute` · `reset` · `board` 등 거부), `--nets` 없는 전체 재배선 거부, `--nets`는 담당 미연결 넷만, `--rip`에서 전력 넷 제거(하위 담당은 게이트 넷도), `--first` 강제, 탐색 한도 상한, 부품은 4핀 이하만 · 3 mm 이내 · 보드 안 · 이동 자체로는 재배선하지 않고 부분 배선 한 번, 이미 실행한 처방 반복 거부.
- **대체 경로**: 쓸 수 없는 답 · 반복 · 호출 실패면 그 단계만 규칙 처방으로(이미 실행한 처방은 건너뜀), 호출이 2번 연속 실패하거나 권한이 없으면 이후는 규칙으로. `--rules`로 Claude 없이 실행.
- 보고에 Claude 호출 수 · 실행 · 채택 · 넘김 · 쓸 수 없는 답 · 추정 토큰이 나오고, 단계 목록에 Claude 처방이 표시됩니다.
- **검증한 것과 못 한 것**: 실제 Claude 호출은 이 환경(헤드리스 브라우저, `sample` 권한 없음)에서 실행하지 못했습니다. 대신 Claude 자리에 대역(`pcbrun.cjs --mockai`)을 넣어 경로 전체를 브라우저에서 돌렸습니다 — 규칙 제안 채택, 금지 명령(`unroute`) → 규칙 대체, 전력 넷을 뜯으라는 답 → 전력 넷만 빼고 실행, 넘김 → 담당 교대, 반복 없음(160 × 82 보드: 호출 9회 · 실행 7 · 미연결 6 → 2 · DRC 0, 248 s). 따라서 **Claude가 규칙보다 나은 처방을 내는지는 아직 측정되지 않았습니다.**
- 테스트: `test/routediag.test.mjs`에 차례 · 프롬프트 · 검증기(금지 명령, 전력 넷 제거, 부품 이동 제한, 반복 거부) 추가.

## v1.130.0 예제 추가 — 48 V BLAC 단일 채널 · A81481 · 90 × 62 (자체 계획을 담은 예제)

- **예제**: [파일 불러오기] → "예제: 48 V BLAC 단일 (A81481) 90 × 62" (`SNAP_B48S`, `examples/48v-blac-single-8L-a81481/`). 부품 132개 · 8층 · 단면 배치 · 미연결 0 · DRC 0 · 상 전류 폭 10.35–12.03 mm(필요 6.14) · 비아 미달 없음. A81481 핀 배치는 가정(출시 전)입니다.
- **계획을 담은 예제**: 지금까지 예제는 제품 프로필(Dadu · ELD)에서 계획을 다시 만들었습니다. 프로필이 없는 보드를 위해 스냅샷이 블록 계획(`S.plan`)을 직접 담을 수 있게 했습니다(`boardFromSnap`). `scripts/mksample.py <snap> <plan> <ID> <이름> <설명>`이 `pcbrun.cjs --plan … --snap` 결과를 `src/app/sample-<id>.js`로 만듭니다.
- **크기 탐색** (단면, 시드 1): 90 × 62 전부 통과 · 95 × 56 미연결 0이나 GND 비아 한 곳 +54 °C · 82 × 64 미연결 0이나 FET 한 곳 비아 0개 · 85 × 62 상 전류 폭 미달 · 90 × 58 미연결 10.
- **양면 배치는 넣지 못했습니다** (`reset --both`, 18회 시도): 깨끗하게 통과한 크기가 없습니다. 가장 나은 결과가 같은 90 × 62에서 미연결 1(+3V3: PMIC VUC 핀) · 간격 오류 2건(GND 배선이 패드에 0.10 mm)이고, 더 작은 크기(85 × 58 · 80 × 62 · 78 × 60 · 75 × 62)는 미연결 2–3건, 그 밖은 5–22건입니다. 원인으로 보이는 것: ① 아래로 내려가는 것은 전원 · MCU · 통신 · 센싱 부품 약 40개뿐이고 파워스테이지는 위에 남는데, 이 보드의 면적을 정하는 것은 파워스테이지와 커넥터(나란히 64 mm)입니다. ② PMIC 바로 아래에 부품 6개가 놓여 핀 팬아웃 비아 자리가 없어집니다. 고치지 않았습니다.
- 테스트: 예제 복원 테스트 추가(220개).

## v1.131.0 양면 배치: 미세 피치 IC 반대면 아래 비우기 (`plan.underKeep`) + 양면 예제

- **규칙**: 0.65 mm 이하 피치 · 16핀 이상 IC의 반대면에는 그 외형 + 1 mm 안에 부품을 두지 않습니다(`AUTOPLACE.place`: 배치 비용과 정리 단계 모두, `opts.under=false` · `opts.underGap`). 핀 줄에서 빠져나오는 신호와 노출 패드는 바로 그 자리에 관통 비아가 필요한데, 아래에 부품이 있으면 자리가 없습니다. 새 계획 기본(`underKeep:true`), 이전 계획과 저장된 예제는 그대로입니다. 단면 배치에는 영향이 없습니다.
- **효과** (48 V 단일 채널 · 양면 · 시드 1): 90 × 62가 미연결 1(+3V3: PMIC VUC 핀) · 간격 오류 2건 → **미연결 0 · DRC 0 · 비아 미달 없음**. 규칙 전에는 PMIC 아래에 패시브 6개가 있었습니다. 아랫면 부품은 41 → 33개.
- **크기는 줄지 않았습니다**: 양면도 통과하는 최소가 단면과 같은 90 × 62입니다. 82 × 62 · 80 × 62 · 88 × 60 미연결 1, 86 × 62 · 90 × 58 · 85 × 58 미연결 2, 85 × 60 미연결 29. 면적을 정하는 파워스테이지와 커넥터가 윗면에 남기 때문입니다.
- **예제**: "예제: 48 V BLAC 단일 · 양면 90 × 62" (`SNAP_B48D`, `examples/48v-blac-single-8L-a81481-double-sided/`).
- 테스트: 규칙 테스트 · 양면 예제 복원 테스트 추가(222개).

## v1.132.0 내층 병렬(전류 용량)을 새 계획의 기본값으로 + 폭 보고 버그 수정

- **기본값**: 새 계획은 `capInner:true` — 6층 이상에서 상 · 레일 동박을 내층 신호층에도 깔고 비아로 묶습니다(`NEWPROJ.innerOn`). 끄려면 설계 패널의 "내층 병렬" 체크를 풀거나 `board current --inner off`. 이전 계획과 저장된 예제는 그대로(꺼짐)입니다.
- **버그 수정** (`routejob.js`): 내층이 목록에 있으면, 윗면에서 패드가 직접 맞닿은 단자 쌍(평가 대상이 아님)이 내층의 투영 폭 0으로 계산되어 넷 전체가 "유효 폭 0 mm"로 나왔습니다(95 × 56의 PH_V: 내층 없이 24.1 mm → 내층 켜면 0). 윗면에서 직결인 쌍은 평가하지 않도록 고쳤습니다.
- **실측 — 이 보드에서는 내층이 거의 기여하지 못합니다** (48 V 단일 채널 · 8층 · 90 × 62 · 시드 1)

  | 넷 | 위 | 내층3 | 내층6 | 아래 |
  |---|---|---|---|---|
  | PH_U | 2.7 | 0 | 0 | 3.17 |
  | PH_V | 2.46 | 0.6 | 0 | 3.17 |
  | PH_W | 2.86 | 1.9 | 1.4 | 3.26 |

  (가장 좁은 목의 폭 mm. 내층은 1 oz · 방열이 나빠 폭 환산 계수 ×0.192.) 내층 신호층은 배선이 먼저 차지하고 동박은 남는 자리에만 깔리므로, 상 전류 통로 위를 게이트 · 센스 신호가 가로지르면 내층 동박이 끊깁니다. 환산하면 상당 0–0.6 mm 추가에 그칩니다.
- **크기**: 내층을 켜도 통과하는 최소는 그대로 90 × 62입니다. 85 × 62는 PH_U 3.24 mm로 여전히 미달, 84 × 62 · 95 × 56은 미연결 0 · 폭 충족이나 GND 비아 한 곳이 +47 · +54 °C, 86 × 62 미연결 1. 내층을 켠 90 × 62는 자동 배선 후 남은 신호 1건을 오케스트레이션이 잇지 못했습니다(끈 상태에서는 이었음) — 내층 동박이 재배선 자리를 줄입니다. 배선 시간은 비슷합니다.
- **내층이 실제로 전류를 나르게 하려면** 배선 전에 상 전류 통로의 내층을 신호 금지로 예약해야 합니다(미구현).
- 테스트: 기본값 · `innerOn` 테스트 갱신(222개).

## v1.133.0 내층 전류 통로 예약 — 내층 병렬이 실제로 전류를 나르도록

v1.132에서 내층 병렬을 켜도 상 넷의 내층 기여가 0–0.6 mm였습니다(내층 신호층을 배선이 먼저 차지). 배선 전에 통로를 예약합니다.

- **예약** (`routejob.js`, `B.innerPower`일 때): 아랫면에 가까운 내층 신호층(8층 스택의 L6)에서 상 통로 사각형과 전력 넷 주변을 다른 넷이 비용을 내고 피해 가게 합니다(윗면 · 아랫면에 쓰던 통로 회피를 내층으로 확장). 파워스테이지의 구동 넷을 먼저 배선하는 단계에도 같은 통로를 적용합니다. 다른 내층 신호층(L3)은 신호용으로 남깁니다. 예약 층 수: `route --inner-reserve 0|1|2`, 계획의 `pcb.inres`(기본 1).
- **효과** (48 V 단일 채널 · 90 × 62 · 시드 1, 가장 좁은 목의 L6 폭): PH_U 0 → 3.0 mm · PH_V 0 → 3.0 mm · PH_W 1.4 → 3.33 mm. 예약 전에는 통로를 가로지른 구동 넷 때문에 PH_U의 L6 동박이 커넥터 쪽과 FET 쪽으로 갈라져 있었습니다.
- **크기**: 통과하는 최소가 90 × 62 → **82 × 62** (면적 −8.9 %). 84 × 62도 통과, 84 × 60 미연결 4, 80 × 62 미연결 14. +48 V 평면 온도 상승도 +21 → +17.9 °C로 한도 안에 들어왔습니다.
- **해석 주의**: 내층 1 oz의 폭 환산 계수는 0.192라 L6 3 mm는 외층 0.58 mm에 해당합니다(내층 2 oz면 0.384). 전류 용량 증가분 자체는 10 % 안팎이고, 82 × 62 통과에는 예약으로 배선 경로가 달라진 영향도 섞여 있습니다. 시드 하나의 결과입니다.
- **예제**: "예제: 48 V BLAC 단일 · 내층 병렬 82 × 62" (`SNAP_B48I`, `examples/48v-blac-single-8L-a81481-inner/`).
- 테스트: 예제 복원 테스트(내층 L6의 상 넷 폭 · 동박 존재) · `pcb.inres` 테스트 추가(223개).
- **다른 보드 영향 확인** (Dadu 20 A · 8층 100 × 65 · 시드 1–4): 내층 끔 / 내층 켬(예약 없음) / 내층 켬(예약 L6) 세 설정의 통과 여부가 시드별로 같았습니다(시드 2 · 3 통과, 1 · 4 미연결 4).

## v1.134.0 48 V 단일 채널 6 A 설계 시도 — 출력 커넥터 크기 조정

- 상전류 6 A로 계획을 다시 만들면: FET 12 → 6개(병렬 없음), 션트 2 mΩ → 10 mΩ(60 mV · 0.36 W), 부품 132 → 114개, 상 넷 필요 폭 6.14 → 1.17 mm.
- **출력 커넥터**: 스위치당 FET가 1개면 셀이 FET 하나만큼 좁아지므로 출력 사이 빈 열을 3 → 2개(10.5 mm 피치)로 줄입니다. MX150 20핀 → 16핀(폭 43 → 36 mm). 병렬 FET(스위치당 2개 이상)는 그대로 3열입니다(`ecuConnectorIO`).
- **크기는 줄지 않았습니다** (8층 · 단면 · 시드 1): 깨끗하게 통과한 것은 84 × 66(미연결 0 · DRC 0 · 비아 미달 없음 · 상 폭 12.3–13.0 mm)과 81.5 × 68.5로, 20 A 보드의 82 × 62보다 큽니다. 76 × 60 이하는 부품이 들어가지 않아 배치기가 보드를 키웠고, 82 × 62는 미연결 5 · 80 × 62는 9건이었습니다.
- **이유**: 면적의 대부분이 전류와 무관합니다 — 커넥터 2개 35 %, MCU(TQFP-144) 17 %, 벌크 캡 3개 13 %. 6 A가 줄인 것은 FET 6개와 게이트 부품 정도입니다. 6 A 변형이 같은 크기에서 20 A보다 배선이 나쁜 이유(FET 단자 비아가 1개뿐인 곳이 생김)는 확인하지 못했습니다.
- 6 A 보드는 예제로 넣지 않았습니다.

## v1.135.0 48 V 소전류(8 A 이하) 부품 크기 규칙 + 6 A 예제

- **규칙** (30 V를 넘는 버스 · 상전류 8 A 이하일 때만 — 기존 12 V 보드와 20 A 보드는 그대로): DC 링크 벌크 1개(이전 최소 2개), 션트 손실 0.5 W 이하 · 피크 1 W 이하면 2010(이전 2512). 스위치당 FET 1개면 출력 커넥터 빈 열 2개(v1.134). `plan.outGap`으로 빈 열 수를 직접 지정할 수 있습니다.
- **버그 수정**: 2010 풋프린트가 보드에 등록되지 않아 패드 없는 부품이 되던 것(션트 노드 폭 0 · 부품 겹침으로 드러남).
- **예제**: "예제: 48 V BLAC 단일 · 6 A 84 × 66" (`SNAP_B48A6`, `examples/48v-blac-single-8L-a81481-6A/`) — 부품 113개 · 미연결 0 · DRC 0 · 상 폭 12.5–13.0 mm(필요 1.17).
- **크기는 줄지 않았습니다**: 부품을 줄여도 통과하는 최소가 84 × 66으로 v1.134와 같고 20 A 보드(82 × 62)보다 큽니다. 80 × 64는 미연결 0이나 간격 오류 1건, 82 × 64 미연결 4, 78 × 62 · 76 × 60 · 74 × 62는 미연결 3–7건(주로 게이트 구동 넷). 배치기는 76 × 58까지 부품을 넣지만 배선이 닫히지 않습니다.
- **시험하고 버린 것**: 통로 반폭 2.2 → 1.3 mm + 출력 커넥터 12핀(셀 피치 7 mm). 72 × 62에서 미연결 4 · 76 × 58에서 8건으로 더 나빠 넣지 않았습니다.
- 테스트: 6 A 예제 테스트 추가(224개).

## v1.136.0 예제 추가 — 48 V BLAC 단일 채널 6 A 양면 80 × 62

- "예제: 48 V BLAC 단일 · 6 A 양면 80 × 62" (`SNAP_B48A6D`, `examples/48v-blac-single-8L-a81481-6A-double-sided/`): 부품 113개 중 29개 아랫면 · 미연결 0 · DRC 0 · 비아 미달 없음 · 상 폭 9.83–12.78 mm(필요 1.17).
- 6 A 보드에서는 양면이 효과가 있었습니다: 단면 84 × 66 → 양면 80 × 62 (면적 −10.5 %). 20 A 보드는 단면 · 양면이 같은 90 × 62였습니다.
- 더 작은 크기(양면 · 시드 1): 78 × 62 미연결 1 · 80 × 60 · 78 × 60 미연결 2 · 76 × 62 미연결 3 + 간격 오류 1 · 76 × 60 미연결 5 · 80 × 58 미연결 15.
- 코드 변경 없음. 테스트: 복원 테스트 추가(225개).

## v1.137.0 전력 패드 비아 간격 수정 — 6 A 예제 단면 80 × 62 · 양면 78 × 60

- **원인 분석** (6 A 보드가 더 줄지 않던 이유): 전류가 아니라 ① 비아 버그 ② 게이트 드라이버 주변 혼잡 ③ 시드 편차였습니다.
- **수정** (`AUTOROUTE.padVias`): 전력 패드 안의 작은 팬아웃 비아(0.45 / 0.2)를 전력 비아(0.6 / 0.3)로 키울 때 다른 넷의 비아만 검사하고 다른 층의 배선 · 패드는 보지 않았습니다. 관통 비아라 내층 · 반대면 배선과 0.10 mm로 붙어 "○○ ↔ GND 간격 0.10 mm" DRC 1건이 남았습니다(미연결 0인데 탈락한 실행 7건). 이제 어느 층이든 다른 넷 동박이 간격 안에 있으면 키우지 않습니다.
- **6 A 예제 교체**: 단면 84 × 66 → **80 × 62** (−10.5 %, 자동 배선만으로 통과), 양면 80 × 62 → **78 × 60** (−5.6 %, `plan.cohesion: 2`, 아랫면 33개).
- **시드 편차**: 단면 80 × 62 시드 1 · 2 · 3 = 미연결 0 · 2 · 6, 양면 78 × 60 = 2 · 11 · 13. 78 × 62는 단면 · 양면 모두 실패하는데 78 × 60 양면은 통과합니다.
- **미연결의 79 %** (6 A 실패 실행 27건 · 123건 중 97건)는 AMT49100(0.5 mm 피치) 핀에 붙은 넷입니다. 드라이버 신호 넷 41개 · MCU 144핀은 전류와 무관합니다.
- **표기 오류 발견 (미수정)**: 20 A "82 × 62 내층 공유" 예제(`SNAP_B48I`)의 실제 외곽은 90.5 × 68.5입니다. 배치기가 보드를 키웠는데 메타에는 요청 크기가 남았습니다. 20 A의 실제 최소는 단면 85 × 62입니다. v1.133–v1.136 항목의 "82 × 62"와 "6 A가 20 A보다 크다"는 서술은 이 오류에 따른 것입니다.
- `scripts/mksample.py`: 예제 메타의 크기를 요청값이 아니라 실제 외곽(`S.board`)에서 가져옵니다.
- 테스트: 비아 확대 회귀 테스트 추가(226개), 6 A 예제 복원 테스트를 새 크기로 갱신.

