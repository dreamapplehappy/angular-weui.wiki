+ 父控制器中：
```
 constructor() {
    // 初始化search-bar
    this.click_search_bar = false;
 }
// 处理search-bar
  focusSearchBar() {
    this.click_search_bar = true;
  }

  blurSearchBar() {
    this.click_search_bar = false;
  }
```
+ html页面中：
```
<weui-search-bar
        click="home.click_search_bar"
        focus-search-bar="home.focusSearchBar()"
        blur-search-bar="home.blurSearchBar()"></weui-search-bar>
```