我們偉大的Angular因為安全問題，所以在任何component.html裡面的<script>會一律被忽視掉！！(真的很偉大)
解法如下：
1. 把那些JavaScript變成一個檔案，放到assets/js底下

2. 接著在component.ts的最上面加上`declare var require: any;`

3. 在component.ts裡面有個ngOnInit的function，在裡面加上`require('src/assets/js/檔名');`

如此一來，Javascript就能正確運作了。