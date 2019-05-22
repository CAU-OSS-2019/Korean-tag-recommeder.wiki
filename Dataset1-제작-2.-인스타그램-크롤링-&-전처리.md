# 인스타그램 크롤러
이 크롤러는 Instagram Private API를 사용하며 웹 드라이버나 개발자 계정이 필요가 없습니다.

참고 [simonseo/instacrawler-privateapi](https://github.com/simonseo/instagram-hashtag-crawler)

## 설치
먼저 Instagram Private API 설치
```
$ pip install git+https://github.com/ping/instagram_private_api.git
```

설치 후 `__init__.py`.를 실행
```
$ python __init__.py
usage: __init__.py [-h] -u USERNAME -p PASSWORD [-f TARGETFILE] [-t TARGET]
```

## 크롤링 시작
크롤링을 하기 위해서는 인스타그램 아아디와 비밀번호가 필요합니다. 크롤링이 성공하면 hashtags 폴더안에 태그_rawfeed.json파일과 태그.json 파일이 생성됩니다.

## Options
__init__.py 안에서 크롤링하는 양을 조절 할 수 있습니다.
```
config = {
	'profile_path' : './hashtags',                          # 결과 데이터가 저장되는 path
	'min_collect_media' : 1,                                # how many media items to be collected per hashtag. If time is specified, this is ignored
	'max_collect_media' : 2000,                             # 한 해쉬태그마다 얼마나 많은 데이터를 모을 것 인지
	# 'min_timestamp' : int(time() - 60*60*24*30*2)           # 얼마나 최근 글을 크롤링 할 것인지
	'min_timestamp' : None
}
```

# 전처리
위 크롤러를 돌려서 나온 태그_rawfeed.json 파일을 바탕으로 제작되었습니다.
json파일을 텍스트 파일로 바꾸어 실행 했습니다.

## 데이터셋

EX)

게시글1 : 안녕하세요 저는 사과를 좋아하는 최지혁입니다 사과 최고 #사과 #셀카 #필카

게시글2 : 안녕하세요 저는 바나나를 좋아하는 남헌입니다 바나나 너무 좋아 #셀스타그램 #셀카 #필카 #바나나

insta_noun : 게시글 본문의 명사들

    [[안녕, 사과, 최지혁, 사과, 최고],

     [안녕, 바나나, 남헌, 바나나]]


insta_counted : 각 단어에 대해서 해당 단어가 등장한 게시글의 수 저장

    안녕 2

    사과 1

    최지혁 1

    최고 1

    바나나 1

    ...

## Data_Preprocessing1.py

태그_rawfeed.json 파일을 안에서 #태그 들어있는 게시물만 뽑습니다.
D4.txt가 태그_rawfeed.json 파일을 텍스트로 바꾼 파일 이고 data4.txt가 target 파일입니다.
```
with open('D4.txt') as f:
    line_num=1
    line = f.readline()
    while line:
        f2 = open('data4.txt','a')
        if '#필카' in line:
            f2.write(line)
        line=f.readline()
        line_num+=1
```

## Data_Preprocessing2.py

게시글의 본문 명사만 받아오기 위해서 본문과 태그를 분리합니다.

위의 test.py에서 나온 data4.txt를 바탕으로 실행됩니다.

각 게시글을 #을 기준으로 head, sep, tail로 나누면 head부분이 게시글의 본문이 되고 tail부분이 게시글의 태그가 됩니다. 따라서 게시글의 본문인 head만 새로운 파일 DATT.txt에 써서 저장합니다.
```
with open('data4.txt') as f:
    line_num=1
    line = f.readline()
    while line:
        f2 = open('DATT.txt','a')
        head, sep, tail = line.partition('#')
        f2.write(head+"\n")
        
        line=f.readline()
        line_num+=1
```

## Data_Preprocess3ing.py

test2.py의 결과물인 DATT.txt를 바탕으로 위에서 설명한 insta_noun과 insta_counted를 만듭니다.

한국에 명사를 추출하기 위해 konlpy를 사용하고 의미있는 명사를 추출하기 위해 불용어 리스트인 stopwords.txt를 사용하였습니다.
 
insta_noun은 게시글을 하나씩 받아오면서 우선 konlpy로 명사만 추출 한 후 불용어를 제거하여 배열 형태로 저장됩니다.

insta_counted는 counter를 이용하여 각 단어가 등장한 게시물의 개수를 저장하였습니다.
```
import pickle
from konlpy.tag import Okt
from collections import Counter

okt = Okt()

with open('DATT.txt') as f:
    line_num=1
    line = f.readline()
    totalPostList = []
    totalCountList = []
    while line:
        resultList =  okt.nouns(line)
        with open('stopwords.txt','r') as f3:
            b=f3.read().split()
            for i in b:
                if i in resultList:
                    resultList.remove(i)
        line=f.readline()
        line_num+=1

        if resultList:
            totalPostList.append(resultList)
            totalCountList += (list(set(resultList)))

    with open('insta_noun.bin','wb') as f2:
        pickle.dump(totalPostList, f2)

    countList  = (Counter(totalCountList))
    with open('insta_counted.bin', 'wb') as f4:
        pickle.dump(countList, f4)
```
## bintest.py

위에서 나온 데이터셋1-1과 데이터셋1-2의 값을 테스트


```
import pickle

print ('insta_noun:')
with open('insta_noun.bin', 'rb') as f:
    data = pickle.load(f)
print (data[:20])   
print ()

print ('insta_counted:')
with open('insta_counted.bin', 'rb') as f:
    data = pickle.load(f)
    for i in data.most_common(10):
        print(i)
print ()

```
*결과*

insta_noun:


[['현상', '오늘', '사진', '먹방', '위해', '경주로', '출발', '비소'], ['왼쪽', '빈티', '필름', '오른쪽', '필름'], ['계속', '필카', '성'], ['계속', '필카', '성'], ['텐진', '냄새'], ['요코하마'], ['주차', '차', '피해', '느낌', '사진'], ['앞', '부타케'], ['올핸', '피어'], ['장롱', '캡슐', '남', '얘기', '데', '상태', '나중', '인스타'], ['산책'], ['종로', '소방'], ['재'], ['공간', '느낌'], ['교회', '귀신'], ['필름', '매력', '일회용', '맛'], ['자연'], ['마음', '물', '그릇', '모양'], ['필름', '왕창', '노무', '미세먼지'], ['출근', '급똥', '하 차', '지각', '속편', '출근길']]

insta_counted:


('사진', 6314)
('필름', 5768)
('카메라', 3903)
('필카', 3144)
('롤', 3114)
('날', 2601)
('오늘', 2240)
('사람', 1600)
('생각', 1458)
('여행', 1448)
