***

* 结巴分词

```
# encoding
encoding = 'utf8'

# 停用词
stop_words = ['http']

# 中,英标点符号
filter_content = "[\s+\.\:\!\/_,$%^*(+\"\']+|[+——！，；。？、~@#￥%……&*（）]+"


def _filter_symbol(sentence):
    '''
    过滤中,英标点符号
    :param sentence:
    :return:
    '''
    return re.sub(filter_content.decode(encoding), "".decode(encoding), sentence)


def _filter_stop_words(seg, word_len=1):
    '''
    过滤停用词,默认过滤长度小于2的词
    :param seg: 分词结果,数组
    :param word_len:过滤长度<=word_len词组
    :return:过滤后的分词结果,数组
    '''
    if not seg or not word_len:
        raise Exception("seg is None")
    out = []
    for word in stop_words:
        for se in seg:
            if word not in se and len(se) > word_len:
                out.append(se)

    return out


def segment(sentence):
    '''
    中文分词
    :param sentence: 分词的内容
    :return:数组
    @jieba分词模式
    seg = jieba.cut(sentence, cut_all=True) #默认精确模式
    seg = jieba.cut_for_search(sentence) #搜索模式
    '''
    if not sentence:
        raise Exception("sentence is None")

    sentence = sentence.decode(encoding)
    sentence = _filter_symbol(sentence)
    seg = jieba.cut(sentence)  # 默认精确模式

    return _filter_stop_words(seg) if seg else []
```


***