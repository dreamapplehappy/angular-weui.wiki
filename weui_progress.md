+ 父控制器中：
```
contructor(){
    // 初始化progress
    this.progress = 0;
}
increment() {
    _Timeout.get(this)(() => {
      if(this.progress <= 100) {
        this.progress++;
        this.increment();
      }
    }, 50);
  }
```
+ html页面中：
```
<weui-progress
        progress="home.progress"></weui-progress>
<a ng-click="home.increment()" class="weui_btn weui_btn_primary">开始上传</a>
```