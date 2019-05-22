### 본 문서는 데이터셋2 제작시 키워드 추출법에 대한 설명입니다.  
<br>

* 파일명: `keyword_recomend_by_data1-2.py`  
* 기능: 크롤링한 데이터에서 빈도수와 if_else문을 통하여 키워드를 선정하고 출력하는 .py파일이다.<br>

***
### 실질적 계산 메소드인 `search_key`에 대한 코드 설명:  
<br>

1) while문

<pre><code>
word = list(count_list) #count_list에서 명사들을 list로 만듦
max_freq = count_list.most_common(1)[0][1] # 한 게시글 내에서 가장 많이 등장한 단어의 빈도
while i < len(word) :
    if  max_freq == count_list[word[i]] : # word[i]가 가장 많이 등장했다면
        keep.append(word[i])
        del count_list[word[i]] # count_list에서 word[i] 삭제 
        count = count + 1
    i= i+1
</code></pre>
`count_list`(insta_noun)속 원소 중 어떤 원소(`word[i]`)가 가장 많이 등장했을 경우 `keep`에 해당 원소를 저장합니다.<br> 그리고 `count_list`에서 해당 원소를 제거합니다.<br> while문을 반복하여 각각의 게시글 내에서 가장 많이 등장한 원소들을 `keep`에 저장합니다. <br> `keep`에 저장된 원소들은 출력할 값의 후보들입니다.<br><br>


2)if_else문

<pre><code>
if count > keyword_num - loop : # 게시글 내에서 가장 많이 등장한 단어가 뽑아야할 키워드의 수보다 많을 경우
    for m in keep :
        freq.append(freq_data[m]) 
    for v in range(0, keyword_num - loop) :
        index = freq.index(max(freq)) # 전체 게시글에서 가장 많이 등장한 단어의 index를 뽑는다
        del freq[index]
        key.append(keep.pop(index)) # 전체 게시글에서 가장 많이 등장한 단어를 keyword로 선정한다
    keyword.append(key)
elif count == keyword_num - loop : # 게시글 내에서 가장 많이 등장한 단어가 뽑아야할 키워드의 수와 같을 경우
    keyword.append(keep)
elif count < keyword_num - loop : # 게시글 내에서 가장 많이 등장한 단어가 뽑아야할 키워드의 수보다 적을 경우
    keyword.append(keep)
    search_error = search_key(count_list, freq_data, loop + count) # 더 키워드를 뽑는다.
    if(type(search_error) == type(keyword)) : # return값이 list가 아니면
        keyword.extend(search_error) # keyword에 추가하지 않는다.

return keyword

</code></pre>
  `keep`에 저장한 출력값 후보들 중 어떤 식으로 출력값인 `keyword`를 결정해야 하는 지에 대한 계산이다.<br>  총 3가지 경우로 나뉜다.<br>
1. 첫번째 케이스는 ‘게시글 내에서 가장 많이 등장한 단어가 뽑아야 하는 키워드의 수보다 많을 경우’이다. 이럴 때 전체 게시글에서 가장 많이 등장한 단어를 `keyword`로 결정한다.<br>
1. 두번째 케이스는 ‘게시글 내에서 가장 많이 등장한 단어가 뽑아야 하는 키워드의 수와 같을 경우’이다. 이 경우에는 특별한 추가 연산 없이 `keyword`로 출력하면 된다.<br>
1. 세번째 케이스는 첫번째 케이스와는 반대로 ‘게시글 내에서 가장 많이 등장한 단어가 뽑아야 하는 키워드의 수보다 적을 경우’이다. <br >이럴 때는 키워드를 더 뽑기 위한 연산을 행한다.<br>
