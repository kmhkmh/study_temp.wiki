<br>편하게 작성하였습니다. 말투는 양해 부탁드립니다.</br>
<br>감사합니다.</br>

---

<br>회사에 첫 입사를 하게 되면 제일 처음 직면하게되는 문제가 vim 적응일 것이다.</br>
<br>vim 을 회사에 입사하며 처음 접해본 사람으로서 후에 새롭게 입사하게될 사람들의 적응에 도움이 되길 바라며 적응기를 남긴다.</br>


## vim 의 첫인상
<br>무조건 vim 으로 작업을 한다는 이야기를 들었을 때, 이걸로 대체 어떻게 코딩을? 이라는 생각을 하였다.</br>
<br>내가 아는 vim 은 마치 메모장으로 코딩하는 것과 같은 것이었기 때문이었다.</br>
<br>그러나 점차 vim 에 익숙해지고 vim 을 알아가면서 vim 을 알게된 것에 대해서 감사하게 되었다.</br>
<br>조금 과장해서 말하자면, 마치 vim 을 알게되면서 새로운 세계가 열린 것 같은 기분이다.</br>

## 느낀점
vim 을 왜 사용해야하는가? 라는 의문을 가졌었는데, 다음과 같은 것들을 느끼면서
<br>왜 vim 을 사용해야하는지 답을 구할 수 있었다.</br>

1. ### IDE 통일
  작업을 하다보면 도움을 구할일이 많다.
  <br>이 때, 모든 프로그래머들이 통일된 IDE 를 사용하는 것은 불필요한 시간 낭비를 줄여준다.</br>

2. ### vim key binding
코딩속도를 높이기 위해서는 무시할 수 없는 요소 중 하나라고 생각된다.
<br>다양한 IDE 에서 vim key binding 을 따로 지원하기도 한다.</br>
<br>심지어 메모장 앱들이 vim key binding 을 지원하기도 하는데, 현재 내가 이 글을 작성하고 있는
Quiver 또한 vim key binding 을 지원하고 있다.</br>
<br>또한, 개인적으로는 vim 을 알게되면서 이전보다 더 코딩일 즐거워졌다고 생각한다.</br>

3. ### 터미널 환경 위주의 작업
  회사에서 작업이 진행될 때 거의 모든 행위들이 터미널을 중심으로 이루어진다. 처음에는 불편할 수 도 있지만,
<br>터미널을 중심으로 거의 모든 일을 처리할 수 있게 되면서 불필요한 움직임을 줄일 수 있었다고 생각된다.</br>
<br>터미널과 잘 어울리는 vim 을 사용하는 것이 어찌보면 자연스러운 것도 같다. </br>

4. ### 코딩 작업 개선
  vim 에 적응하려고 애쓰다보면 코딩 작업을 하면서 내가 어떤 기능들을 주로 사용하고, 무엇이 필요한지 되돌아보게되는 계기가 된다. 
<br>이런 계기를 거치면서 자연스럽게 세밀한 부분이 개선되어지는 느낌을 받았다.</br>

## vim 적응 과정
1. ### 걸음마
  기본적인 vim 의 특징, 사용법 습득 (이동키 정도)

2. ### 개선
  주로 키를 익히는데 집중하였다. 여기서 익히는 것은 단순히 인지하는 것이 아니라 몸에 체득시키는 것인데, <br>내 경우에는 한번에 여러개를 체득시키기 힘들어서 하루에 1~2 개씩만 의식적으로 체득시키려고 하였다.</br>
<br>이 때, 내가 작업하면서 불편한 점은 무엇인가? 생각해보고 해당하는 불편한 점을 개선할 수 있는 키를 찾아서 체득하였다. (ex: w 키를 여러번 눌러서 문자열의 끝에 가는 것을 단축시키고 싶다. -> $ 키 체득)</br>

3. ### 흥미 붙이기
  어느정도 키가 체득되면 슬슬 코드를 짜는것이 즐거워지고 여유가 생기면서 vim 을 더 좋게 만들고 싶은 욕심이 생겼다. <br>더 예쁘게 꾸미고 싶고, 더 편하게 vim 을 사용하고 싶어지면서 자연스럽게 vim 설정과 Plugin 에 대해서 알아보고 적용하게 되었다.</br>

## Tip

1. ### key
  회사에 있는 '손에 잡히는 vim' 이라는 책의 맨 뒤에 있는 부록이 짧게 편하게 볼 수 있어서 좋았다.
<br>처음에는 키가 너무 많은 것 같았는데, 결국 중요한 카테고리들을 생각해보면 '이동', '삭제', '검색', '선택', '복사', '삽입', '창 컨트롤' 정도 인 것 같다. (하단에 걸음마용 키 요약을 첨부하였다.)</br>
<br>키를 습득하는데 있어서 다음과 같은 사이트들도 나쁘지않았다.(하지만 결국은 많은 양의 코딩을 하는 것이 가장 효과가 좋았다.)</br>
> http://www.openvim.com/
<br> http://vim-adventures.com/</br>

2. ### 기억에 남는 실수
  ctags -R . 로 tags 파일을 만들었다면, 해당 tags 파일을 만든 곳 (보통 Assets 폴더에서 만든다.) 에서 vim 을 실행해야 tj (tag jump) 가 제대로 작동한다.

3. ### vim 설정
  보통 '.vimrc' 파일이 설정 파일인데, 찾기 어렵다면 vim 을 실행해서 명령 실행줄에서 'edit $MYVIMRC' 를 입력하면 바로 vim 을 통해서 '.vimrc' 를 수정할 수 있다.
<br>자세한 설정 방법은 vimrc 로 구글링을 하거나 명령 실행줄에서 'help usr_05' 를 입력하면 확인할 수 있다.</br>

4. ### vim plugin
  vim 에 기능을 추가하고싶다면 plugin 을 통해서 추가할 수 있다.
<br>plugin 에 대한 정보들은 하단의 사이트들에서 얻을 수 있었다.</br>
<br>plugin 을 설치하는 방법에는 여러가지가 있는데, 나는 Vim-Plug 를 이용하였다. (https://github.com/junegunn/vim-plug) </br>
> http://www.vim.org/
<br>http://vimawesome.com/</br>
<br>http://vimcasts.org/</br>

5. ### 내 vim 설정
하단에 첨부

6. ### 내가 사용중인 plugin

---

* vim-move (Plug 'matze/vim-move')
<br>
http://vimawesome.com/plugin/move
</br>
<br>
ctrl 키 + j, k 로 사용하고 싶다면.. (default 는 alt 인 듯)
let g:move_key_modifier = 'C'
</br>

---

  * oceanic-next
<br>
http://vimawesome.com/plugin/oceanic-next
</br>
<br>
눈이 편안한 colorscheme
</br>

---

* Auto Pairs
<br>
http://vimawesome.com/plugin/auto-pairs
</br>
<br>
괄호 종류들 알아서 잘 잠궈주는.. 
</br>

---

* Indent Guides
<br>
http://vimawesome.com/plugin/indent-guides
</br>
<br>
indent 를 알아보기 쉽게 보조해주는 plugin. '\ig' 를 눌러 on/off 가능.
<br>
다음은 사용중인 설정.
</br>
<br>let g:indent_guides_auto_colors = 1</br>
<br>let g:indent_guides_start_level = 2</br>
<br>let g:indent_guides_guide_size = 1</br>
<br>nmap <silent> <Leader>ig <Plug>IndentGuidesToggle</br>

---

* vim-bookmarks
<br>http://vimawesome.com/plugin/vim-bookmarks</br>
<br>말 그대로 북마크. 원하는 지점에서 mm 을 누르면 해당 지점에 북마크를 남긴다.</br>
<br>mn 을 눌러 다음 북마크로 이동 가능하며, mc 를 누르면 해당 파일의 모든 북마크를 삭제한다.</br>

---

* vim-expand-region
<br>http://vimawesome.com/plugin/vim-expand-region</br>
<br>텍스트 선택을 간편하게 단계적으로 할 수 있도록 해주는 플러그인</br>
<br>그냥 커서 대고 '+' 버튼 누르면 누를 때 마다 조금씩 선택 범위를 넓혀준다.</br>
<br>'-' 누르면 다시 좁혀준다.</br>
<br>'_' 누르면 한줄씩 위로 올려준다</br>

---

* SuperTab
<br>http://vimawesome.com/plugin/supertab</br>
<br>자동완성 플러그인. 유명한 youCompleteMe 는 약간 강제적인 느낌인데,</br>
<br>SuperTab 은 내가 Tab 을 누를 때만 작동해서 내 스타일에 잘 맞아서 사용 중.</br>
<br>어찌보면 ctrl + n 을 Tab 키로 바꿔줬을 뿐인 것 같기도 하다.</br>

---

* tagbar
<br>http://vimawesome.com/plugin/tagbar</br>
<br>tag 목록 보여주는 플러그인. 심플하다. 가끔 분석에 유용함.</br>

---

* EasyGrep
<br>
http://vimawesome.com/plugin/easygrep
</br>
<br>
Grep 을 터미널에 가지 않고 사용할 수 있다. Grep 의 다양한 옵션까지 가능한지는 시도해보지 않아서 모르겠다. 
</br>

---

# 현재 사용중인 Vim 설정
##* (!! 주의 !! - vim-plug 를 먼저 설치해야만 합니다!)
vim-plug : https://github.com/junegunn/vim-plug

```
""""""""""""""""""""""""""""""""
" Plugin                       "
""""""""""""""""""""""""""""""""
call plug#begin('~/.vim/plugged')

Plug 'matze/vim-move'
Plug 'mhartington/oceanic-next'
Plug 'jiangmiao/auto-pairs'
Plug 'nathanaelkane/vim-indent-guides'
Plug 'mattesgroeger/vim-bookmarks'
Plug 'terryma/vim-expand-region'
Plug 'ervandew/supertab'
Plug 'majutsushi/tagbar'
Plug 'dkprice/vim-easygrep'
Plug 'easymotion/vim-easymotion'
Plug 'terryma/vim-multiple-cursors'
Plug 'junegunn/vim-easy-align'
Plug 'vasconcelloslf/vim-interestingwords'
Plug 'SearchComplete'

Plug 'sirver/ultisnips'
Plug 'unblevable/quick-scope'

call plug#end()

""""""""""""""""""""""""""""""""
" Plugin Detail Setting        "
""""""""""""""""""""""""""""""""
" vim-move
let g:move_key_modifier = 'C'

" auto-pairs
let g:AutoPairsShortcutToggle = '<Leader>ap'

" vim-indent-guided
let g:indent_guides_auto_colors = 1
let g:indent_guides_start_level = 2
let g:indent_guides_guide_size = 1
nmap <silent> <Leader>ig <Plug>IndentGuidesToggle

" tagbar
nmap <F8> :TagbarToggle<CR>

" vim-easy-align
" Start interactive EasyAlign in visual mode (e.g. vipga)
xmap ga <Plug>(EasyAlign)

" Start interactive EasyAlign for a motion/text object (e.g. gaip)
nmap ga <Plug>(EasyAlign)

" Map the leader key + q to toggle quick-scope's highlighting in normal/visual mode.
" Note that you must use nmap/vmap instead of their non-recursive versions (nnoremap/vnoremap).
nmap <leader>q <plug>(QuickScopeToggle)
vmap <leader>q <plug>(QuickScopeToggle)



""""""""""""""""""""""""""""""""
" Vim Setting                  "
""""""""""""""""""""""""""""""""
filetype plugin on
set ai
set encoding=utf8
set expandtab
set hls
set ic
set is
set nocompatible
set nu
set shiftwidth=4
set sts=4
set ts=4
syntax on
set t_Co=256
set background=dark
colorscheme OceanicNext
```

---
# 걸음마용 Key 요약
## 이동
- h, j, k, l (좌, 하, 상, 우)
- w, b (단어 단위 이동)
- $, 0 (줄의 맨끝, 맨앞으로 이동)
- e (단어의 끝으로 이동)
- gg, G (문서의 맨앞, 맨끝으로 이동)
- :line number (해당 줄로 이동 ex: :100 -> 100번째 줄로 이동)

## 점프
- tj tag (tag jump - 해당 tag 로 점프, ctags -R . 로 tags 파일 생성 필요하며 tags 파일이 있는 곳에서만 사용 가능)
- :e . (directory 탐색)
- ctrl + ] (Go to declaration)
- ctrl + o (jump 이전으로 돌아가기)
 
## 삭제
- x (한글자 삭제)
- dd (한줄 삭제)
- dw (한 단어 삭제)
- 삭제에서 기억해야할 점은 vim 의 삭제는 잘라내기와 같다는 점이다. p 를 누르면 삭제했던 내용을 붙여넣기 할 수 있다. 역으로 말하면 삭제한 내용이 복사했던 내용을 덮어쓸 수 도 있다는 이야기이다.

## 검색
- /검색어 엔터 (검색)
- :%s/replace 대상/replace 할 내용/g (현재 문서에서 replace 대상을 replace 할 내용으로 전체 변경)

## 선택
- v (visual mode 시작. 선택범위를 지정하는 모드라고 보면 됨)
- visual mode 에서 이동키로 범위 선택 가능
- shift + v (한줄 단위로 선택 범위 지정 가능한 visual mode 시작)

## 복사
- y (복사, visual mode 로 범위를 선택한 후 y 를 눌러야 복사가 됨)
- yy (한줄 복사)
- p (붙여넣기)

## 삽입
- a (커서의 다음에서 insert mode 시작)
- i (커서의 앞에서 insert mode 시작)
- s (커서가 위치한 곳의 문자를 삭제하면서 insert mode 시작)

## 창 컨트롤
- :vs (vertical split? 현재 문서를 좌우로 나눠준다.)
- :sp (split? 현재 문서를 상하로 나눠준다.)
- ctrl + ww (split 한 다음 문서로 이동)
- ctrl + w 후 이동키 'h, j, k, l' (원하는 문서로 이동)
- cmd + t (새로운 탭 생성)
- cmd + shift + '[' or ']' (탭 간 이동)

---

## Vim Plugin 추가 (2017. 03. 24)
* easy motion <br>
(http://vimawesome.com/plugin/easymotion)
<br>
\ \ +  w, b, j, k 등 <Leader> + motion 키를 누르면 이동 대상 영역의 각 위치별로
각기 다른 알파벳이 표시되고, 알파벳을 누르면 알파벳이 있던 위치로 커서가 이동되는 플러그인

* quick-scope <br>
(http://vimawesome.com/plugin/quick-scope)
<br>
숫자 + w, b 를 대신해줄 plugin
quick-scope 를 On 하면, 현재 커서가 위치한 줄의 특정 포인트에 위치한 알파벳이 하이라이팅된다.
이 때 f 혹은 t + 하이라이팅된 알파벳, F 혹은 T + 하이라이팅된 알파벳 을 입력하여
하이라이팅된 알파벳의 위치로 이동할 수 있다.
자세한 것은 플러그인 소개 페이지를 참고..
quick-scope Toggle On/Off 를 위한 설정
<br>
" Map the leader key + q to toggle quick-scope's highlighting in normal/visual mode.<br>
" Note that you must use nmap/vmap instead of their non-recursive versions (nnoremap/vnoremap).<br>
nmap \<leader\>q \<plug\>(QuickScopeToggle)<br>
vmap \<leader\>q \<plug\>(QuickScopeToggle)<br>


* vim multiple cursors <br>
(http://vimawesome.com/plugin/vim-multiple-cursors)
<br>
sublime text 에서 지원하는 multiple cursors 기능을 지원하는 플러그인
(sublime text 처럼 편하게 마우스로 사용할 수 는 없지만..)
자세한 사용법은 플러그인 소개 페이지를 참고

* vim easy align <br>
 (http://vimawesome.com/plugin/vim-easy-align)
<br>
줄 맞추기 관련 플러그인
vimrc 에 다음과 같이 설정을 추가해 준 후
<br>
" vim-easy-align
<br>
" Start interactive EasyAlign in visual mode (e.g. vipga)
<br>
xmap ga \<Plug\>(EasyAlign)
<br>
" Start interactive EasyAlign for a motion/text object (e.g. gaip)
<br>
nmap ga \<Plug\>(EasyAlign)

범위 지정해서 ga 누른 후 규칙 지정해주면, 규칙에 따라서 정렬
더 자세한 사용법은 플러그인 소개 페이지를 참고

* vim-interestingwords <br>
(http://vimawesome.com/plugin/vim-interestingwords)
<br>
특정 단어들을 하이라이팅 해주는 플러그인
특정 단어에 커서를 위치한 후 \<Leader\> + k (\ + k) 해주면
해당 단어의 하이라이팅 on/off
그 후 해당 단어 위에서 n, N 으로 다음 위치로 커서 이동 가능

* searchcomplete <br>
(http://vimawesome.com/plugin/searchcomplete)
<br>
tj [tag] 시 tag 자동완성은 지원되지만
검색시 (/[검색어]) 검색어는 자동완성이 되지 않는데
이 때 자동완성을 지원해주는 플러그인 (tab 을 눌러 자동완성)

* UltiSnips <br>
(http://vimawesome.com/plugin/ultisnips) <br>
Snippet 플러그인
':UltiSnipsEdit' 타이핑하면 ~/.vim/UltiSnips/cs.snippets 파일 열어 snippet 추가 (C# 기준, 미리 폴더 및 파일 만들어야 함)
다음과 같은 형식으로 snippet 추가

```
snippet fmatter
---
title: $1
date: $2
tags: $3
---
//$1
$0
endsnippet
```

위와 같이 추가한 후 keyword (여기서는 fmatter) 타이핑 후 tab 을 누르면 해당 snippet 삽입<br>
그 후 ctrl + j, k 로 입력칸 이동하며 값 입력 ($1, $2 .. 위치에)<br>
자세한 것은 플러그인 소개 페이지에 링크된 페이지들 참고
