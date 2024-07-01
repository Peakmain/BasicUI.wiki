#### 效果
![dialog的使用](https://github.com/Peakmain/BasicUI/assets/26482737/60d76935-3867-4c83-b6bd-68d14767b694)

#### 使用
支持从底部弹出，支持宽度全屏，可设置动画
```
      AlertDialog dialog = new AlertDialog.Builder(ImagePreviewActivity.this)
                .setContentView(R.layout.dialog_show_image_deal)
                .fromBottom(true)
                // Set click events for view
                .setOnClickListener(R.id.bt_logout, new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {
                    }
                })
                //set animation
                .setAnimation(R.style.dialog_from_bottom_anim)
                //Eject from bottom
                .fromButtom(true)
                //set width  MATCH_PARENT
                .setFullWidth()
                .show();
```
或
```
       AlertDialog dialog = new AlertDialog.Builder(ImagePreviewActivity.this)
                                    .setContentView(R.layout.dialog_show_image_deal)
                                    .fromButtom(true)
                                    // Set click events for view
                                    .addOnClickListener(R.id.bt_logout, new Function1<AlertDialog, Unit>() {
                                        @Override
                                        public Unit invoke(AlertDialog alertDialog) {
                                            //alertDialog
                                            return null;
                                        }
                                    })
                                    //set animation
                                    .setAnimation(R.style.dialog_from_bottom_anim)
                                    //Eject from bottom
                                    .fromButtom(true)
                                    //set width  MATCH_PARENT
                                    .setFullWidth()
                                    .show();
```