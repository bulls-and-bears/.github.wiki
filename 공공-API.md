### 1. Dart - 배당에 관한 사항

[전자공시 OPENDART 시스템 | 개발가이드 | 상세](https://opendart.fss.or.kr/guide/detail.do?apiGrpCd=DS002&apiId=2019005)

**입력 Param**

1) 사업연도

2) 공시대상회사의 고유번호(8자리)

**입력 예시**

```
https://opendart.fss.or.kr/api/alotMatter.json?crtfc_key=fd63b91ec39b793b2be5c0169472fc581f067779&corp_code=00126380&bsns_year=2022&reprt_code=11011
```

**응답 결과**

1) 현금 배당 성향

2) 현금 배당 수익률

- 우선주
- 보통주

3) 주당 현금 배당금

- 우선주
- 보통주

**응답 예시**

```
"list": [
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주당액면가액(원)",
      "thstrm": "100",
      "frmtrm": "100",
      "lwfr": "100"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "(연결)당기순이익(백만원)",
      "thstrm": "54,730,018",
      "frmtrm": "39,243,791",
      "lwfr": "26,090,846"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "(별도)당기순이익(백만원)",
      "thstrm": "25,418,778",
      "frmtrm": "30,970,954",
      "lwfr": "15,615,018"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "(연결)주당순이익(원)",
      "thstrm": "8,057",
      "frmtrm": "5,777",
      "lwfr": "3,841"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "현금배당금총액(백만원)",
      "thstrm": "9,809,438",
      "frmtrm": "9,809,438",
      "lwfr": "20,338,075"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주식배당금총액(백만원)",
      "thstrm": "-",
      "frmtrm": "-",
      "lwfr": "-"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "(연결)현금배당성향(%)",
      "thstrm": "17.90",
      "frmtrm": "25.00",
      "lwfr": "78.00"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "현금배당수익률(%)",
      "stock_knd": "보통주",
      "thstrm": "2.50",
      "frmtrm": "1.80",
      "lwfr": "4.00"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "현금배당수익률(%)",
      "stock_knd": "우선주",
      "thstrm": "2.70",
      "frmtrm": "2.00",
      "lwfr": "4.20"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주식배당수익률(%)",
      "stock_knd": "보통주",
      "thstrm": "-",
      "frmtrm": "-",
      "lwfr": "-"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주식배당수익률(%)",
      "stock_knd": "우선주",
      "thstrm": "-",
      "frmtrm": "-",
      "lwfr": "-"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주당 현금배당금(원)",
      "stock_knd": "보통주",
      "thstrm": "1,444",
      "frmtrm": "1,444",
      "lwfr": "2,994"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주당 현금배당금(원)",
      "stock_knd": "우선주",
      "thstrm": "1,445",
      "frmtrm": "1,445",
      "lwfr": "2,995"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주당 주식배당(주)",
      "stock_knd": "보통주",
      "thstrm": "-",
      "frmtrm": "-",
      "lwfr": "-"
    },
    {
      "rcept_no": "20230307000542",
      "corp_cls": "Y",
      "corp_code": "00126380",
      "corp_name": "삼성전자",
      "se": "주당 주식배당(주)",
      "stock_knd": "우선주",
      "thstrm": "-",
      "frmtrm": "-",
      "lwfr": "-"
    }
  ]
```

**장점**

연도 필터링 : 연도를 지정해서 2022년 데이터만 볼 수 있다.

**단점**

한 번에 한 종목씩 입력해서 호출해야한다. 따라서 공시회사의 고유번호를 따로 저장해두어야 한다.

1년 단위 배당금을 볼 수 있기 때문에 분기 배당으로 계산할 때 4로 나누어야 한다.

배당 지급 분기 시점을 따로 찾아야한다.


### 2. 금융위원회_주식배당정보

[금융위원회_주식배당정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15043284)

**입력 Param**

- 여러 종목 가져오기
    
    1) 페이지 번호
    
    2) 한 페이지 결과 수
    
- 한 종목 가져오기
    
    1) 페이지 번호
    
    2) 한 페이지 결과 수
    
    3) 법인등록번호
    

**응답 결과**

```
<item>
                <basDt>20231010</basDt>
                <cashDvdnPayDt>20230816</cashDvdnPayDt>
                <cashGrdnDvdnRt>0</cashGrdnDvdnRt>
                <crno>1301110006246</crno>
                <dvdnBasDt>20230630</dvdnBasDt>
                <isinCd>KR7005931001</isinCd>
                <isinCdNm>삼성전자1우</isinCdNm>
                <scrsItmsKcd>0201</scrsItmsKcd>
                <scrsItmsKcdNm>우선주</scrsItmsKcdNm>
                <stckDvdnRcd>02</stckDvdnRcd>
                <stckDvdnRcdNm>현금배당</stckDvdnRcdNm>
                <stckGenrCashDvdnRt>361</stckGenrCashDvdnRt>
                <stckGenrDvdnAmt>361</stckGenrDvdnAmt>
                <stckGenrDvdnRt>0</stckGenrDvdnRt>
                <stckGrdnDvdnAmt>0</stckGrdnDvdnAmt>
                <stckGrdnDvdnRt>0</stckGrdnDvdnRt>
                <stckHndvDt></stckHndvDt>
                <stckIssuCmpyNm>삼성전자</stckIssuCmpyNm>
                <stckParPrc>100</stckParPrc>
                <stckStacMd>12</stckStacMd>
                <trsnmDptyDcd>01</trsnmDptyDcd>
                <trsnmDptyDcdNm>한국예탁결제원</trsnmDptyDcdNm>
            </item>
```

1) 배당 지급일 (분기 배당)

2) 주식일반배당금액

3) 배당 기준일

**장점**

분기 배당까지 알 수 있다.

**단점**

여러 종목 불러올 경우 페이지 조작 필요

한 종목만 불러올 경우 dart api와 차이가 없다.