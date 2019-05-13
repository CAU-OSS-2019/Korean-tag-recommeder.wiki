### 본 제작방법은 Window를 기준으로 작성되었습니다.  
<br>

## txt 파일 통합
wiki dump 파일을 이용하여 Dataset1을 만든다.  

\<Window\>  

    copy wikiAA~AG가 있는 디렉토리의 경로\wikiA* wiki_data.txt

위 명령어를 이용하여 다운 받은 txt파일들을 하나의 txt파일(wiki_data.txt)로 통합시킨다. 
 
<br><br>

### 아래 코드는 아나콘다 환경 파이썬3에서 개발되었습니다.

##txt 파일을 이용하여 Data set 저장

kowiki_data_tokenizing.py는 주어진 txt파일(wiki_data.txt) 내에 명사만을 추출 저장하는 코드이다.

kowiki_data_tokenizing.py 코드를 실행한다.

이때 wiki_data.txt는 kowiki_data_tokenizing.py가 있는 폴더에 존재하거나 
data_dir의 값을 wiki_data.txt가 있는 디렉토리의 경로로 수정해주어야 한다.

wiki_data.txt에서 명사만이 추출된 wiki_tokened.bin 현재 디렉토리내에 저장된다.