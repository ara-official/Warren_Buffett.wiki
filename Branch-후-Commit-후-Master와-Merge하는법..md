Welcome to the Warren_Buffett wiki!


**처음에 들고올 git 주소(필수 X)**
<pre><code> git clone "git 주소" 
</code></pre>

**## branch 따는 법**
<pre><code> git checkout -b "브랜치명"
</code></pre>

**## branch에 푸쉬**
<pre><code>git add .
git commit -m "커밋설명"
git push origin  "브랜치명"
</code></pre>

**## branch를 마스터에  merge**
<pre><code>git checkout "작업 branch"
해당 브랜치로 간다음 git log를 치면 뜸
git checkout master
git merge 'commit log' // commit 로그를 보려면 해당 브랜치로 간다음 git log를 치면 뜸
git push origin master
</code></pre>