## K-CDMS 소개
* K-CDMS(Comprehensive Data Management System)는 [**K-FRM (Korean - Flood Risk Model)**](https://github.com/floodmodel/K-FRM)의 사용자들에게 [**일정한 규칙**](https://github.com/floodmodel/K-CDMS/wiki/Inventory-Builder)을 갖고 구축된 인벤토리 데이터(Inventory Data)를 제공할 목적으로 개발된 통합데이터관리시스템이다.
* 인벤토리 DB, Parameter, 원단위를 관리서버에서 지원함으로써 사용자 편의, 분석 정확도 및 일관성을 유지한다.
* 2018년, 2019년, 2020년 기준 K-FRM용 Inventory Data(건물,차량,농업,인구)가 제공되고 있다.(**2022년 10월 19일 현재**)

![](https://github.com/floodmodel/K-CDMS/blob/main/image/K-CDMS1.png)

> 주요 구성
  1. K-CDMS 소개
  2. [**K-FRM**](https://github.com/floodmodel/K-FRM)을 구동하기 위해 필요한 [**인벤토리 DB**](https://github.com/floodmodel/K-CDMS/wiki/Data-Download) 제공
  3. [**K-FRM 설명**](https://github.com/floodmodel/K-FRM/wiki) 및 [**S/W(QGIS plug-in)**](https://github.com/floodmodel/K-FRM/tree/main/k-frm) 다운로드 링크
  4. 매뉴얼, Tutorial 및 참고 자료 링크

## 인벤토리 DB 메타정보
* K-FRM에서 사용되는 Inventory DB 구축을 위해 사용된 자료의 메타정보는 다음과 같다.
* 온라인 수집 링크 : [**도로명주소 전자지도**](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=mainJusoLayer), [**건축데이터 민간개방시스템**](https://open.eais.go.kr/main/main.do), [**통계지리정보서비스**](https://sgis.kostat.go.kr/view/index)
   - 농업손실을 추정하기 위한 기본 지도는 농림축산식품부의 팜맵을 이용하고 있다.
       - 팜맵에 대한 설명 브로셔 :  [**LINK**](https://drive.google.com/file/d/16LTVEU-h_WRrEKu7L28wjO1MqEAd73Fn/view?usp=sharing)
       - 팜맵 관리기관 : [**농림수산식픔교육문화정보원**](https://www.epis.or.kr/)
       - 팜맵 지도조회 : [**농식품 팜맵 서비스**](https://agis.epis.or.kr/ASD/main/intro.do)
       - 팜맵 다운로드 : [**공공데이터포털 팜맵정보**](https://www.data.go.kr/data/15062415/fileData.do)

    |   항목   |          기초자료         | 형식 |           수집방법          |                    비고                    |
    |:------:|:-------------------------:|:----:|:---------------------------:|:------------------------------------------:|
    | 건물 | 도로명주소 전자지도(건물) | .shp |    도로명주소 개발자센터    |                    전국                    |
    |      |    건축물대장 - 표제부    | .txt | 건축물데이터 민간개방시스템 |                    전국                    |
    |      |          건물코드         | .xls |    도로명주소 개발자센터    |                                            |
    | 인구 |     집계구경계전자지도    | .shp |      통계지리정보서비스     |                    전국                    |
    |      |  인구센서스-성연령별인구  | .txt |      통계지리정보서비스     |                    전국                    |
    | 차량 |     산업분류별종사자수    | .txt |           가공자료          |                    전국                    |
    |      |           차종비          | .xls |           가공자료          |                                            |
    |      |  자동차등록통계(차량대수) | .xls |           가공자료          |                                            |
    | 농업 |            팜맵           | .shp |        공공데이터포털       | 주1 |
    |      |        밭재배현황비       | .xls |         농업면적조사        | 주2   |
    | 공통 |     법정동경계전자지도    | .shp |    도로명주소 개발자센터    |                                            |
    |      |         법정동코드        | .xls |          행정안전부         |                                            |

* 주1 : 농립수산식품교육문화정보원 (일부 공문신청)
* 주2 : 노지채소 재배면적 노지특,  약용작물 재배면적 노지, 식량작물재배면적

## 인벤토리 Data 다운로드 방법
K-CDMS에서 인벤토리 Data 다운로드를 위해 제공하는 방법은 아래이다.

 ### 1. 행정구역 단위로 다운로드
   - 시도 또는 시군구 단위로 인벤토리 Data를 다운로드 받을 수 있다. 
   - 한번에 한개의 시도 또는 시군구 지역만 다운로드 받을 수 있으며 여러개의 지역이 합쳐진 인벤토리 파일을 원한다면 영역지정 방식으로 다운로드 받아야 한다.
     ![](https://github.com/floodmodel/K-CDMS/blob/main/image/행정경계_다운로드.PNG)

<!--
 ### 2. 영역 지정 방식으로 다운로드
   - 총 3가지의 방법으로 영역을 지정하여 인벤토리 파일을 다운로드 받을 수 있다. 
   - 첫번째 방법은 사용자 SHP 업로드 - GUI 화면에서 다운로드 A 방식이다. 
      - 사용자가 선택한 파일(아래 그림의 붉은색)의 Extent 영역에 걸치는 인벤토리 객체를 다운로드 하는 방식이다.
      - [참고] 인벤토리 DB의 객체는 건물의 경우 point, 차량/인구는 센서스블럭 단위의 polygon 공간 객체 등으로 저장되어 있다.  
        ![](https://github.com/floodmodel/K-CDMS/blob/main/image/영역지정_다운로드A.PNG)
   - 두번째 방법은 사용자 SHP 업로드 - GUI 화면에서 다운로드 B 방식이다.
      - 사용자가 선택한 파일의 Extent 영역에 걸치는 시군구 지역 전체를 다운로드 하는 방식이다.
        ![](https://github.com/floodmodel/K-CDMS/blob/main/image/영역지정_다운로드B.PNG) 
   - 세번째 방법은 영역지정 및 다운로드 방식이다. 
      - 영역지정 버튼을 클릭 후, 지도에 영역을 그려 해당 영역에 걸치는 인벤토리 객체를 다운로드 하는 방식이다. 
      - 해당 방식은 20km x 20km 이내의 영역만 다운로드 받을 수 있다.
        ![](https://github.com/floodmodel/K-CDMS/blob/main/image/영역지정_영역선택.PNG) 
        ![](https://github.com/floodmodel/K-CDMS/blob/main/image/영역지정_다운로드.PNG)
-->

## K-FRM 매개변수(Parameter)
* K-FRM에서 피해액 계산을 위해 사용되는 [**손상함수 및 부가적인 정보**](https://github.com/floodmodel/K-CDMS/tree/main/Damage%20function)들에 대한 자료(.CSV)를 제공하고 있다.

## 감사의 글  
  * 본 사이트는 국토교통부/국토교통과학기술진흥원의 지원으로 구축되었습니다(과제번호 21AWMP-B121100-06).
