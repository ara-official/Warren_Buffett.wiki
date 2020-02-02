Welcome to the Warren_Buffett wiki!


**처음에 들고올 git 주소(필수 X)**
git clone "git 주소"

**## branch 따는 법**
git checkout -b "브랜치명"


**## branch에 푸쉬**
git add .
git push origin  "브랜치명"
git commit -m "커밋설명"

**## branch를 마스터에  merge**
git checkout "작업 branch"
해당 브랜치로 간다음 git log를 치면 뜸
git checkout master
git merge 'commit log' // commit 로그를 보려면 해당 브랜치로 간다음 git log를 치면 뜸
git push origin master
