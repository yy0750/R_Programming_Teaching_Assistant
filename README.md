# R 통계실습 조교 자료 (R Programming Teaching Assistant)

고려대학교 세종캠퍼스 빅데이터사이언스학부 R 실습 수업 3과목에서 조교로 쓴 실습 코드와 예제 데이터.

- 기간: 2023.03.01 ~ 2024.02.29
- 사용 언어: R (dplyr, ggplot2, readxl, MASS, e1071, gplots 등)

> **English summary.** R lab scripts and example data used while working as a teaching assistant
> for three undergraduate statistics courses: Introduction to Big Data Science (R basics,
> descriptive statistics, textbook chapter code), Micro-marketing and Statistics (data mining for
> business analytics: summary statistics, correlation heatmaps, PCA, naive Bayes) and Creative
> Functions of Statistics in the Global Information Society (data wrangling with dplyr, joins,
> visualisation with ggplot2). Scripts follow the textbook sections and page numbers.

## 과목별 내용

| 폴더 | 과목 | 주교재 | 스크립트 내용 |
|---|---|---|---|
| `빅데이터사이언스입문/` | 빅데이터 사이언스 입문 | 『R과 빅데이터 이해』 제3판 (이동수 외, 르네싸이, 2019) | R 기초, 절사평균 등 기술통계, 교재 5장 R 코드, 파일 입출력과 인코딩 처리 (702줄) |
| `마이크로마케팅과통계학/` | 마이크로마케팅과 통계학 | 『비즈니스 애널리틱스를 위한 데이터 마이닝 R edition』 (Shmueli 외, Wiley, 이앤비플러스, 2018) | 요약통계, 결측값, 상관 히트맵, 구간화 집계, 주성분 분석, 나이브 베이즈(e1071) (331줄) |
| `글로벌정보사회와통계의창의적기능/` | 글로벌정보사회와 통계의 창의적 기능 | 『혼자 공부하는 R 데이터 분석』 (강전희, 엄동란, 한빛미디어), 『팩트풀니스』 (한스 로슬링 외, 김영사) | dplyr 데이터 가공, 데이터 결합, ggplot2 시각화, 엑셀 데이터 읽기 (405줄) |

## 실행 방법

1. R과 RStudio를 설치한다.
2. 과목 폴더의 `.R` 파일을 열고, 필요한 패키지를 설치한다.

```r
install.packages(c("dplyr", "ggplot2", "readxl", "reshape2", "psych", "descr",
                   "MASS", "gapminder", "e1071", "gplots", "nycflights13"))
```

3. 작업 디렉터리를 과목 폴더로 맞추고(`setwd()`), `data/`의 예제 파일 경로를 확인한 뒤 섹션 단위로 실행한다.
   일부 경로는 작성 당시 PC 기준으로 적혀 있어 바꿔야 한다.

## 폴더 구조

```
.
├── 빅데이터사이언스입문/
│   ├── 빅데이터사이언스입문.R
│   └── data/                 # mydata1_1.csv, table1.csv 등 실습 파일
├── 마이크로마케팅과통계학/
│   ├── 마이크로마케팅과통계학.R
│   └── data/                 # BostonHousing, Cereals, FlightDelays, WestRoxbury 등 교재 예제
└── 글로벌정보사회와통계의창의적기능/
    ├── 글로벌정보사회와통계의창의적기능.R
    └── data/                 # Sample1, dustdata, entrance_exam 등 실습 파일
```
