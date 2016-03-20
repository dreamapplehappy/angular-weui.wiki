+ 后面的使用方法都只给出代码部分
  - 父控制器中
  ```
  constructor() {
    // 初始化action-sheet
    this.show_action_sheet = false;
  }
  // 处理action-sheet
  showActionSheet() {
    this.show_action_sheet = true;
  }

  hideActionSheet() {
    this.show_action_sheet = false;
  }
  ```
  - html页面中使用
  ```
  <a ng-click="home.showActionSheet()" class="weui_btn weui_btn_primary">点击弹出Action-Sheet</a>
  <weui-action-sheet
        show="home.show_action_sheet"
        hide-action-sheet="home.hideActionSheet()"
        show-action-sheet="home.showActionSheet()"></weui-action-sheet>
  ```