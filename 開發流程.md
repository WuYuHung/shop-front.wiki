( 有 $ 字號者即是要在終端機打的指令)

1.  先開一個issue，標題打這次改動大概的方向

2.  在專案首頁創一個branch，名稱可隨意取但一定要包含issue編號 ex. hotfix #6

3. 
```
$ git fetch origin / git checkout '分支名稱'
(git status)
Branch ‘#5’ set up to track remote branch ‘#5’ from ‘origin’.
Switched to a new branch ‘#5’
```

4. 做事情！！！

5. 切記要把issue上的內容都完成後再進行此動作
```
$ git add .
$ git commit -m "改動內容說明，千萬別亂打”
$ git push
```
6. 建立一個 pull request，然後密我

並不是每次打完code要睡覺前就要call我merge一次，做完一個段落再統一發pull request就好

注意：別亂改別人負責的component，一定要先通知該component的負責人，否則版本會亂掉