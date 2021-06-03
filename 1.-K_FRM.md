## 개요

## 목적

## 사용분야

***


## ![](https://github.com/floodmodel/KCDMS/blob/main/ICON1.png) 정성적 홍수위험 평가 방법 개발

   ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) 홍수피해위험지수 항목별 신규 세부지표 검토 및 적용
 * Hazard, Vulnerability, Capacity 항목 중에서 보완이 필요한 항목에 대한 신규 세부지표 탐색 
 ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) 세부지표별 가중치 결정
 * 전문가 설문을 기반으로 한 AHP 기법과 TOPSIS 기법 등 시범적용
 * 기존 엔트로피 가중치 결과와 비교분석을 통한 세부지표별 가중치의 적합성 검토  
 ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) ’19년 지수평가를 위한 격자DB 구축 및 업데이트
 * 개선한 홍수피해위험지수 분석 지원을 위한 격자 DB 구축 (‘19)
 ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) GeoSpatial Statistic을 이용한 격자단위 위험도 분석 기술 적용
 ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) ‘16~’18 구축 DB 갱신
 * 홍수범람 예상 지역 및 국토조사 갱신에 따른 인자 데이터 재구축 (침수영역,전체영역) 
 * 홍수범람 예상 지역 데이터(국가,지방,소하천) 최신 교체적용
 * 홍수범람 지역 판단시 면적비율 고려 방식으로 정밀화
 * 국토조사유 최신 년도 추가 구축
 * 주요 인자에 대한 RASTER DATA 구축(전국 500m급) → 연구단 Test-bed 지역 (내성천) 현장 적용 예정

![](https://github.com/floodmodel/KCDMS/blob/main/Picture1.png)

## ![](https://github.com/floodmodel/KCDMS/blob/main/ICON1.png) 정량적 홍수위험 평가

   ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) 공공시설물 피해계수 결정
 * 17~’19 피해내역 DB (재해연보, 침수흔적도)를 추가 분석하여 피해계수 결정
   → 비율계수 1.0311( 60건 기준)
 * 결정한 공공시설물 피해계수는 K-FRM 분석 툴(S/W)에 반영 예정

<table border="1">
  <tr>
    <td align="center"><B>분석절차</B></td>
    <td align="center"><B>주요내용</B></td>
  </tr>
  <tr>
    <td>1) 과거 피해자료 수집, 정리</td>
    <td>재해연보, 침수흔적도 등 수집</td>
  </tr>
  <tr>
    <td rowspan="4">2) 분석에 사용할 피해사례 선택</td>
    <td>침수가 아닌 기타 원인(예: 바람)에 의한 피해사례 제외</td>
  </tr>
  <tr>
    <td>일정 규모 이상의 피해(건물침수 5건 이상)가 발생, 상당 범위의 침수가 발생된 사례 선택</td>
  </tr>
  <tr>
    <td>침수흔적도가 없는 피해사례 제외</td>
  </tr>
  <tr>
    <td>침수흔적도 신뢰도 검증 (침수구역 내 건물 피해물량과 대조)</td>
  </tr>
<tr>
    <td>3) 분석기준 설정</td>
    <td>홍수피해와 관련된 공공시설 유형 결정 검토</td>
  </tr>
<tr>
    <td>4) 사유자산 피해액 분석 (by KRM)</td>
    <td>해당 피해사상에서의 사유자산 피해를 KRM 방법에 의해 도출</td>
  </tr>
<tr>
    <td>5) 공공시설물 피해계수 결정</td>
    <td>사유자산 피해액 분석결과와 과거 공공시설 피해와의 관계를 통한 피해계수 결정</td>
  </tr>
</table>


   ### ![](https://github.com/floodmodel/KCDMS/blob/main/ICON.png) 방법론 고도화 및 확장
 * ’19 기준연도 분석 지원을 위한 피해목적물별 원단위 구축 (‘19 인벤토리 DB와 연계하여 분석 지원)
 * 지하침수를 고려한 건물 손상함수 제시
 * EAD(Expected Annual Damage) 기반 정량적 홍수위험 매핑 기술 → 절차 확립 후 내성천유역 적용 예정

○ **plug-in 다운로드** [https://github.com/floodmodel/G2D](https://github.com/floodmodel/G2D)


***
## 사용설명서

Download the document here: [G2Dv2020_manual_20200805_Korean.pdf](https://github.com/floodmodel/G2D/blob/master/DownloadStableVersion/G2Dv2020_manual_20200805_Korean.pdf)

![](https://github.com/floodmodel/KCDMS/blob/main/g2d.png)

## 안내문

G2D(Grid based 2-Dimensional land surface flood model)는 한국건설기술연구원에
서 개발된 격자 기반의 2차원 지표면 침수해석 모형이다.  
G2D 모형의 개발 연혁은 다음과
같다.  

‣ G2D 모형은 2017년에 처음 개발되었다.  
‣ 2018년에는 모의 속도와 안정성이 향상되었다.  
‣ 2019년에는 QGIS plug-in으로 GUI가 개발되었다.  
‣ 2020년에는 C++로 작성된 G2D 모형이 개발되었다. 
  
G2D 모형은 한국건설기술연구원에서 지속적으로 개발되고 있으며, 모형의 안정성 및 정
확도 향상, 기능 추가, 모델링 S/W 개발 등이 진행되고 있다. 

## 각종지침