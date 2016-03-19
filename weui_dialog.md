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
        alert-dialog-title="vm.alert_dialog_title"
        alert-dialog-content="vm.alert_dialog_content"
        alert-dialog-btn-text="vm.alert_dialog_btn_text"
        show="vm.show_alert_dialog"
        btn-action="vm.alertDialogAction()"></weui-alert-dialog>
  ```