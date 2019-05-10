### 본 제작방법은 Window를 기준으로 작성되었습니다.  
<br>

## KoNLPy 설치
KoNLPy를 먼저 설치한 후 데이터셋 제작을 시작하겠습니다.  

\<Window\>  
1 Java 1.7+이 설치되어 있나요?  
2 [JAVA_HOME](https://docs.oracle.com/cd/E19182-01/820-7851/inst_cli_jdk_javahome_t/index.html) 설정하기  
3 JPype1 (>=0.5.7)을 다운로드 받고 설치. 다운 받은 .whl 파일을 설치하기 위해서는 pip 을 업그레이드 해야할 수 있습니다.  

    pip install --upgrade pip
    pip install JPype1-0.5.7-cp27-none-win_amd64.whl

4 명령 프롬프트로 KoNLPy 설치하기 
 
    pip install konlpy  
<br><br>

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
이 AA ~ AG 안의 wiki00 ~ wiki90 파일들을 Word2Vec의 편의를 위해 하나의 텍스트 파일로 통합할 것입니다.
작업은 각 디렉토리의 파일에 대해서 우선적으로 하나의 파일로 만든 다음에, 그렇게 생긴 6개의 파일을 하나의 파일로 만드는 순서로 진행할 것입니다.   
<br><br>

## 4) 훈련 데이터 만들기(윈도우)

우선 AA 디렉토리 안의 모든 파일인 wiki00 ~ wiki90에 대해서 wikiAA.txt로 통합해보도록 하겠습니다. 

    copy AA디렉토리의 경로\wiki* wikiAA.txt

해당 커맨드는 AA디렉토리 안의 wiki로 시작되는 모든 파일을 wikiAA.txt 파일에 전부 복사하라는 의미를 담고있습니다.  
결과적으로 wiki00 ~ wiki90파일의 모든 내용은 wikiAA.txt 파일이라는 하나의 파일에 내용이 들어가게 됩니다.  
<br>
각 디렉토리에 대해서도 동일하게 진행합니다. 

    copy AB디렉토리의 경로\wiki* wikiAB.txt
    copy AC디렉토리의 경로\wiki* wikiAC.txt
    copy AD디렉토리의 경로\wiki* wikiAD.txt
    copy AE디렉토리의 경로\wiki* wikiAE.txt
    copy AF디렉토리의 경로\wiki* wikiAF.txt
    copy AG디렉토리의 경로\wiki* wikiAG.txt

이렇게 되면 현재 경로에는 각 디렉토리의 파일들을 하나로 합친 wikiAA.txt 부터 wikiAG.txt라는 7개의 파일이 생깁니다.  
그럼 이제 이 파일들에 대해서도 하나의 파일로 합치는 작업을 진행해보도록 하겠습니다. 

    copy 현재 디렉토리의 경로\wikiA* wiki_data.txt

이제 모든 텍스트 파일을 하나로 만든 훈련 데이터가 완성되었습니다.  
<br><br>

## 5) Word2Vec 작업을 위한 데이터 전처리

우선 파일을 불러오고, 줄단위로 파일을 읽을텐데,  
파일이 정상적으로 읽히고 있는지 확인하기 위해 5개의 줄만 출력해보겠습니다.

    f = open('wiki_data.txt 파일의 경로', 'r', encoding="utf-8")
    
    i=0
    while True:
        line = f.readline()
        if line != '\n':
            i=i+1
            print("%d번째 줄 :"%i + line)
        if i==5:
            break 
    f.close()

결과:

    1번째 줄 :<doc id="5" url="https://ko.wikipedia.org/wiki?curid=5" title="지미 카터">
    2번째 줄 :지미 카터
    3번째 줄 :제임스 얼 "지미" 카터 주니어(, 1924년 10월 1일 ~ )는 민주당 출신 미국 39번째 대통령 (1977년 ~ 1981년)이다.
    4번째 줄 :지미 카터는 조지아주 섬터 카운티 플레인스 마을에서 태어났다. 조지아 공과대학교를 졸업하였다. 그 후 해군에 들어가 전함·원자력·잠수함의 승무원으로 일하였다. 1953년 미국 해군 대위로 예편하였고 이후 땅콩·면화 등을 가꿔 많은 돈을 벌었다. 그의 별명이 "땅콩 농부" (Peanut Farmer)로 알려졌다.
    5번째 줄 :1962년 조지아 주 상원 의원 선거에서 낙선하나 그 선거가 부정선거 였음을 입증하게 되어 당선되고, 1966년 조지아 주 지사 선거에 낙선하지만 1970년 조지아 주 지사를 역임했다. 대통령이 되기 전 조지아주 상원의원을 두번 연임했으며, 1971년부터 1975년까지 조지아 지사로 근무했다. 조지아 주지사로 지내면서, 미국에 사는 흑인 등용법을 내세웠다.

위와 같이 출력되었다면 정상적으로 출력된 것입니다.  
이제 본격적으로 Word2Vec을 위한 학습 데이터를 만들어보겠습니다.

    from konlpy.tag import Okt  
    okt=Okt()
    fread = open('wiki_data.txt 파일의 경로', encoding="utf8")
    # 파일을 다시 처음부터 읽음.
    n=0
    result = []
    
    while True:
        line = fread.readline() #한 줄씩 읽음.
        if not line: break # 모두 읽으면 while문 종료.
        n=n+1
        if n%5000==0: # 5,000의 배수로 While문이 실행될 때마다 몇 번째 While문 실행인지 출력.
            print("%d번째 While문."%n)
        tokenlist = okt.pos(line, stem=True, norm=True) # 단어 토큰화
        temp=[]
        for word in tokenlist:
            if word[1] in ["Noun"]: # 명사일 때만
                temp.append((word[0])) # 해당 단어를 저장함
    
        if temp: # 만약 이번에 읽은 데이터에 명사가 존재할 경우에만
          result.append(temp) # 결과에 저장
    fread.close()

여기서는 형태소 분석기로 KoNLPy의 Okt를 사용하였습니다. 해당 코드를 통해 학습을 위한 데이터를 만드는 시간은 기본적으로 몇 시간이 걸립니다.(google colab gpu 사용 기준 약 2시간 소요)  
<br>
학습 데이터를 모두 만들었다면, 학습 데이터의 길이를 확인해보겠습니다.

    len(result)

약 ___만여개 줄(line)이 명사 토큰화가 되어 저장되어 있는 상태입니다.  
<br><br>  

## 6) 저장

명사 토큰화가 저장되어있는 result를 리스트 형태로 저장하기 위해 *pickle*를 사용합니다.  
pickle 모듈을 이용하면 원하는 데이터를 자료형의 변경없이 파일로 저장하여 그대로 로드할 수 있습니다.

    import pickle
    
    with open('wiki_tokened.bin', 'wb') as f:
        pickle.dump(result, f)


이후 *wiki_tokened.bin* 파일과 크롤링한 데이터를 합쳐 word2vec를 이용하여 Model 1을 제작합니다.  
<br><br><br><br>
참고자료:  
<https://konlpy-ko.readthedocs.io/ko/v0.4.3/install/>  
<https://wikidocs.net/22660>  
<https://wayhome25.github.io/cs/2017/04/04/cs-04/>