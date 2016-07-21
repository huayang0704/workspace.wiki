***

###### Mac information

* [玩转Mac](https://testerhome.com/topics/3045)
* [威锋网-mac软件](http://www.feng.com)

* scala语法高亮显示

```
mkdir -p ~/.vim/{ftdetect,indent,syntax} && for d in ftdetect indent syntax ; do curl -o ~/.vim/$d/scala.vim https://raw.githubusercontent.com/gchen/scala.vim/master/scala.vim; done
echo "syntax on" >>~/.vimrc 
```
***