+ weui-alert-dialog组件的使用方法
  - 首先要引入这个组件
  - 在组件的外层控制器中(**记住不是组件的控制器**)进行组件的初始化，示例代码如下：
  ```
  constructor() {
    // 初始化alert-dialog
    this.alert_dialog_title = '标题';
    this.alert_dialog_content = '这里是弹出框的内容';
    this.alert_dialog_btn_text = '确定';
    this.show_alert_dialog = false;
  }

  // 处理alert-dialog
  showAlertDialog() {
    this.show_alert_dialog = true;
  }

  alertDialogAction() {
    console.log('from home controller, and trigger by component!');
    this.show_alert_dialog = false;
  }
  ```
  - 在页面中使用：
  ```
  <weui-alert-dialog
        alert-dialog-title="home.alert_dialog_title"
        alert-dialog-content="home.alert_dialog_content"
        alert-dialog-btn-text="home.alert_dialog_btn_text"
        show="home.show_alert_dialog"
        btn-action="home.alertDialogAction()"></weui-alert-dialog>
  ```
+ weui-confirm-dialog组件的使用方法
  - 基本和`weui-alert-dialog`组件的使用方法一样
  - 首先要引入这个组件
  - 在组件的外层控制器中(**记住不是组件的控制器**)进行组件的初始化，示例代码如下：
  ```
  constructor() {
    // 初始化confirm-dialog
    this.confirm_dialog_title = 'confirm标题';
    this.confirm_dialog_content = 'confirm内容';
    this.confirm_dialog_left_btn_text = 'c取消';
    this.confirm_dialog_right_btn_text = 'd确定';
    this.show_confirm_dialog = false;
  }
  ```
  - 在页面中使用：
  ```
  <weui-confirm-dialog
        confirm-dialog-title="home.confirm_dialog_title"
        confirm-dialog-content="home.confirm_dialog_content"
        confirm-dialog-left-btn-text="home.confirm_dialog_left_btn_text"
        confirm-dialog-right-btn-text="home.confirm_dialog_right_btn_text"
        show="home.show_confirm_dialog"
        left-btn-action="home.leftBtnAction()"
        right-btn-action="home.rightBtnAction()"></weui-confirm-dialog>
  ```