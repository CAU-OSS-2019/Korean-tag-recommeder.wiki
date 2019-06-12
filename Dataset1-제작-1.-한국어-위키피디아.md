본 문서는 위키피디아 한국어 덤프파일을 이용, Word2Vec 데이터셋을 제작하는 방법에 대해 서술하고 있습니다.  
Windows를 기준으로 작성되었습니다.  

<br>

* 참고자료:  
<https://konlpy-ko.readthedocs.io/ko/v0.4.3/install/>  
<https://wikidocs.net/22660>  
<https://wayhome25.github.io/cs/2017/04/04/cs-04/>
***
<br><br>
## KoNLPy 설치
한국어 형태소 처리를 위해 KoNLPy를 먼저 설치합니다.

### Windows  
* Java 1.7+이 설치되어 있나요?  
* [JAVA_HOME](https://docs.oracle.com/cd/E19182-01/820-7851/inst_cli_jdk_javahome_t/index.html) 설정하기  
* [JPype1 (>=0.5.7)을 다운로드](https://www.lfd.uci.edu/~gohlke/pythonlibs/#jpype) 받고 설치. 다운 받은 .whl 파일을 설치하기 위해서는 pip 을 업그레이드 해야할 수 있습니다.  
```
pip install --upgrade pip
pip install JPype1-0.5.7-cp27-none-win_amd64.whl
```
* 명령 프롬프트로 KoNLPy 설치하기 
``` 
pip install konlpy  
```

<br><br>
***

**덤프파일이 아닌 txt 파일을 이용한다면 [5)](https://github.com/CAU-OSS-2019/team-project-team18/wiki/Dataset1-%EC%A0%9C%EC%9E%91-1.-%ED%95%9C%EA%B5%AD%EC%96%B4-%EC%9C%84%ED%82%A4%ED%94%BC%EB%94%94%EC%95%84#5-word2vec-%EC%9E%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%84%EC%B2%98%EB%A6%AC) 로 이동하십시오.**  

<br>

## 1) 위키피디아 한국어 덤프 파일 다운로드

<https://dumps.wikimedia.org/kowiki/latest/>

위 링크에서 *kowiki-latest-pages-articles.xml.bz2* 파일을 다운받습니다.  
해당 파일은 xml 파일이기 대문에, Word2Vec을 원활하게 진행하기 위해서는 텍스트 형식의 파일로 변환해야 합니다.  
<br><br>

## 2) 위키피디아 익스트랙터 다운로드

위키피디아 덤프 파일을 텍스트 형식으로 변환시켜주는 오픈소스인 '위키피디아 익스트랙터'를 사용할 것입니다.  
'위키피디아 익스트랙터'를 다운로드 받기 위해서는 윈도우의 명령 프롬프트나 MAC과 리눅스의 터미널에서 아래의 git clone 명령어를 통해 다운로드 받을 수 있습니다. 

    git clone "https://github.com/attardi/wikiextractor.git"

<br><br>

## 3) 위키피디아 한국어 덤프 파일 변환

위키피디아 익스트랙터와 위키피디아 한국어 덤프 파일을 동일한 디렉토리 경로에 두고,  
아래 명령어를 실행하면 위키피디아 덤프 파일이 텍스트 파일로 변환됩니다. 컴퓨터마다 다르지만 보통 10분 내외의 시간이 걸립니다. 

    python WikiExtractor.py kowiki-latest-pages-articles.xml.bz2

텍스트 파일로 변환된 위키피디아 한국어 덤프는 총 7개의 디렉토리(2019년 5월 10일 기준)로 구성되어져 있습니다. AA ~ AG의 디렉토리로 각 디렉토리 내에는 wiki_00 ~ wiki_90이라는 파일들이 들어있습니다.  
**우리는 AA 디렉토리의 파일들로만 모델을 제작합니다.**  
우선 AA 안의 wiki00 ~ wiki90 파일들을 Word2Vec의 편의를 위해 하나의 텍스트 파일로 통합합니다.  

<br><br>

## 4) 훈련 데이터 만들기(윈도우)

AA 디렉토리 안의 모든 파일인 wiki00 ~ wiki90에 대해서 wikiAA.txt로 통합하겠습니다.

    copy AA디렉토리의 경로\wiki* wikiAA.txt

해당 커맨드는 AA디렉토리 안의 wiki로 시작되는 모든 파일을 wikiAA.txt 파일에 전부 복사하라는 의미를 담고있습니다.  
결과적으로 wiki00 ~ wiki90파일의 모든 내용은 wikiAA.txt 파일이라는 하나의 파일에 내용이 들어가게 됩니다.  
<br>

이렇게 되면 현재 경로에는 AA 디렉토리의 파일들을 하나로 합친 wikiAA.txt라는 파일이 생깁니다.  

<br><br>

## 5) Word2Vec 작업을 위한 데이터 전처리

* `kowiki_data_tokenizing.py`: 주어진 txt파일(wiki_data.txt) 내에 명사만을 추출, 저장
* `test_kowiki_data_tokenizing.py`: 10000줄만 읽어와 처리하는 test code  

이때 wikiAA.txt는 kowiki_data_tokenizing.py가 있는 폴더에 존재하거나, data_dir의 값을 wiki_data.txt가 있는 디렉토리의 경로로 수정해야 합니다.

우선 파일이 정상적으로 읽히고 있는지 확인하기 위해 5개의 줄이 출력됩니다.  

    1번째 줄 :<doc id="5" url="https://ko.wikipedia.org/wiki?curid=5" title="지미 카터">
    2번째 줄 :지미 카터
    3번째 줄 :제임스 얼 "지미" 카터 주니어(, 1924년 10월 1일 ~ )는 민주당 출신 미국 39번째 대통령 (1977년 ~ 1981년)이다.
    4번째 줄 :지미 카터는 조지아주 섬터 카운티 플레인스 마을에서 태어났다. 조지아 공과대학교를 졸업하였다. 그 후 해군에 들어가 전함·원자력·잠수함의 승무원으로 일하였다. 1953년 미국 해군 대위로 예편하였고 이후 땅콩·면화 등을 가꿔 많은 돈을 벌었다. 그의 별명이 "땅콩 농부" (Peanut Farmer)로 알려졌다.
    5번째 줄 :1962년 조지아 주 상원 의원 선거에서 낙선하나 그 선거가 부정선거 였음을 입증하게 되어 당선되고, 1966년 조지아 주 지사 선거에 낙선하지만 1970년 조지아 주 지사를 역임했다. 대통령이 되기 전 조지아주 상원의원을 두번 연임했으며, 1971년부터 1975년까지 조지아 지사로 근무했다. 조지아 주지사로 지내면서, 미국에 사는 흑인 등용법을 내세웠다.

위와 같이 출력되었다면 정상적으로 출력된 것입니다.  

이후 형태소 분석을 통해 Word2Vec을 위한 학습 데이터를 만듭니다. 형태소 분석기로는 KoNLPy의 Okt를 사용하였습니다.  
약 40분의 시간이 소요됩니다.  (`test_kowiki_data_tokenizing.py`는 1분 미만 소요)  

형태소 분석이 끝나면 명사 토큰화가 되어있는 `result`의 길이와 소요시간이 출력됩니다.  
286611줄(line)이 명사 토큰화가 되어 저장되어 있습니다.  

    286611
    WorkingTime: 2236.04 sec


`wikiAA.txt`에서 명사만이 추출된 `result`리스트가 `wiki_tokened.bin`으로 저장됩니다.  
제대로 저장되었는지 확인하기 위해, 저장한 `wiki_tokened.bin`을 일부 출력합니다.  

	['지미', '카터']
	['지미', '카터']
	['제임스', '얼', '지미', '카터', '주니어', '민주당', '출신', '미국', '대통령']
	['지미', '카터', '조지아주', '섬터', '카운티', '플레인스', '마을', '조지아', '공과', '대학교', '졸업', '해군', '전함', '원자력', '잠수함', '승무원', '미국', '해군', '대위', '이후', '땅콩', '면화', '돈', '별명', '땅콩', '농부']
	['조지아', '주', '상원', '의원', '선거', '낙선', '선거', '부정선거', '음', '입증', '당선', ' 조지아', '주', '지사', '선거', '낙선', '조지아', '주', '지사', '역임', '대통령', '전', '조지 아주', '상원의원', '번', '임', '조지아', '지사', '근무', '조지아', '지사', '미국', '흑인', ' 용법']

이후 `wiki_tokened.bin` 파일과 인스타그램 데이터를 합쳐 Model 1을 제작합니다.  
<br>

created by @EJLEE5826 @nh7881 @choijihyuk