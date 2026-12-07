# 1장 · 될 것과 안 될 것을 가른다 (Computing Foundations)

하드웨어와 운영체제, 코드의 실행 비용을 이해해 **"이 장비에서 이 작업이 될지 안 될지"를 근거로 판단**하는 힘을 기른다.

## 모듈 1 · 성능은 클록보다 구조에서 갈린다 — `01-performance-is-structure`

| 차시 | 폴더 | 제목 | 상태 |
| --- | --- | --- | --- |
| 01 | [`01-cpu-executes-instructions`](01-performance-is-structure/01-cpu-executes-instructions/) | CPU는 생각하지 않는다, 명령을 처리한다 - ISA, Fetch, Decode, Execute | 작성됨 |
| 02 | `02-memory-is-cost` | 메모리는 공간이 아니라 비용이다 - Stack, Heap, 주소 체계 | 예정 |
| 03 | `03-why-cache-exists` | 캐시는 왜 존재하는가 - 지역성, 캐시 계층, 메모리 접근 지연 | 예정 |
| 04 | `04-same-arm-different-performance` | 같은 ARM, 다른 성능 - ARM 아키텍처와 임베디드 SoC | 예정 |
| 05 | `05-measure-not-spec` | 사양표를 믿지 말고 측정하라 - Raspberry Pi, Jetson 비교 | 예정 |
| 06 | `06-find-the-bottleneck` | 병목을 찾지 못하면 최적화도 없다 - 프로파일링, 성능 검증 스터디 | 예정 |

## 모듈 2 · 프로세스는 뛰고, OS는 판을 짠다 — `02-process-and-os`

| 차시 | 폴더 | 제목 |
| --- | --- | --- |
| 01 | `01-program-becomes-process` | 프로그램은 언제 프로세스가 되는가 - 프로세스, 스레드, TCB |
| 02 | `02-who-takes-cpu-time` | CPU 시간은 누가 가져가는가 - 스케줄링, 문맥 교환 |
| 03 | `03-hardware-wakes-os` | 하드웨어가 OS를 깨우는 순간 - 인터럽트, 시스템 콜 |
| 04 | `04-virtual-memory` | 메모리가 부족하지 않아도 문제가 생긴다 - 가상 메모리, 페이지 관리 |
| 05 | `05-linux-everything-is-file` | 리눅스는 모든 것을 어떻게 다루는가 - 파일 시스템, 권한, CLI |
| 06 | `06-code-or-system` | 느린 건 코드인가, 시스템인가 - 프로세스 관찰, 자원 분석, 스터디 |

## 모듈 3 · 코드는 추상적이지만, 비용은 물리적이다 — `03-code-has-physical-cost`

| 차시 | 폴더 | 제목 |
| --- | --- | --- |
| 01 | `01-python-control-flow` | 문법을 외우기 전에 흐름을 장악하라 - Python 자료형, 조건, 반복 |
| 02 | `02-data-structures` | 데이터 구조가 사고 구조를 결정한다 - 컬렉션, 함수, 스코프 |
| 03 | `03-maintainable-code` | 동작하는 코드와 유지되는 코드는 다르다 - 모듈, 예외, 테스트 |
| 04 | `04-numpy-pandas` | 데이터는 수집보다 해석이 어렵다 - NumPy, Pandas, 배열 연산 |
| 05 | `05-visualization` | 숫자를 그림으로 바꾸면 무엇이 보이는가 - 데이터 전처리, 시각화 |
| 06 | `06-image-is-matrix` | 이미지는 결국 행렬이다 - OpenCV, 이미지 연산, 필터링 |
| 07 | `07-frames-and-video` | 한 장의 이미지와 연속된 영상은 다르다 - 카메라 입력, 프레임 처리 |
| 08 | `08-c-pointers` | 포인터는 왜 위험하면서 강력한가 - C 메모리, 포인터, 구조체 |
| 09 | `09-bits-move-hardware` | 비트 하나가 하드웨어를 움직인다 - 비트 연산, 센서 인터페이스, 통합 검증 |

## 공통 실습 환경

- **타깃:** Raspberry Pi 4/5 (Raspberry Pi OS 64-bit), Jetson Orin 계열 (Jetson Linux) — 모두 AArch64.
- **호스트:** x86-64 PC(Linux/WSL2/macOS)도 비교 대상으로 사용할 수 있다. 호스트 결과와 타깃 결과는 분리해 기록한다.
- **도구:** Python 3.10+, GCC 또는 Clang, `make`, `objdump`(binutils). 성능 계수기는 `perf`가 설치된 경우에만 사용한다. 도구 설치는 강사 안내에 따른다.
