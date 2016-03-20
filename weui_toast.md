+ weui-toast以及weui-loading-toast组件的使用方法
  - 首先要引入这个组件
  - 在组件的外层控制器中**(记住不是组件的控制器)**进行组件的初始化，示例代码如下：
  ```
  const _Timeout = new WeakMap();
  constructor($timeout) {
    _Timeout.set(this, $timeout);
  // 初始化toast
    this.show_toast = false;
    this.toast_info = '操作成功';
    // 初始化loading-toast
    this.show_loading_toast = false;
    this.loading_toast_info = '正在加载中...';
  }
  // 处理toast
  showToast() {
    this.show_toast = true;
    _Timeout.get(this)(() => {
      this.show_toast = false;
    }, 2000)
  }
  // 处理loading-toast
  showLoadingToast() {
    this.show_loading_toast = true;
    _Timeout.get(this)(() => {
      this.show_loading_toast = false;
    }, 2000)
  }
  ```
  - 在页面中使用：
  ```
  <a ng-click="home.showToast()" class="weui_btn weui_btn_primary">点击弹出toast</a>
  <weui-toast
        show="home.show_toast"
        toast-info="home.toast_info"></weui-toast>

  <a ng-click="home.showLoadingToast()" class="weui_btn weui_btn_primary">点击弹出loading-toast</a>
  <weui-loading-toast
        show="home.show_loading_toast"
        loading-toast-info="home.loading_toast_info"></weui-loading-toast>
  ```
