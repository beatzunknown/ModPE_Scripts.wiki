## GUI Scripting Templates
If you use any of these templates, please make sure that you use different variables for your layout, buttons and popup windows. The only variable that you may keep as it is "ctx" which is the Minecraft PE activity.
### Custom UI Setup:
```
var GUI;

function newLevel(){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
        try{
            var layout = new android.widget.LinearLayout(ctx);
            layout.setOrientation(1);

            var button = new android.widget.Button(ctx);
            button.setText("Button");
            button.setOnClickListener(new android.view.View.OnClickListener({
                onClick: function(viewarg){
                    //Your Code;
                }
            }));
            layout.addView(button);

            GUI = new android.widget.PopupWindow(layout, android.widget.RelativeLayout.LayoutParams.WRAP_CONTENT, android.widget.RelativeLayout.LayoutParams.WRAP_CONTENT);
            GUI.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.TRANSPARENT));
            GUI.showAtLocation(ctx.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.TOP, 0, 0);
        }catch(err){
            print("An error occured: " + err);
        }
    }}));
}

function leaveGame(){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
        if(GUI != null){
            GUI.dismiss();
            GUI = null;
        }
    }}));
}
```
### Custom UI + Menu Setup:
```
var GUI;
var menu;
var exitUI;

function dip2px(dips){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    return Math.ceil(dips * ctx.getResources().getDisplayMetrics().density);
}

function newLevel(){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
        try{
            var layout = new android.widget.LinearLayout(ctx);
            layout.setOrientation(1);

            var menuBtn = new android.widget.Button(ctx);
            menuBtn.setText("Menu");
            menuBtn.setOnClickListener(new android.view.View.OnClickListener({
                onClick: function(viewarg){
                    mainMenu();
                }
            }));
            layout.addView(menuBtn);

            GUI = new android.widget.PopupWindow(layout, android.widget.RelativeLayout.LayoutParams.WRAP_CONTENT, android.widget.RelativeLayout.LayoutParams.WRAP_CONTENT);
            GUI.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.TRANSPARENT));
            GUI.showAtLocation(ctx.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.BOTTOM, 0, 0);
        }catch(err){
            print("An error occured: " + err);
        }
    }}));
}

function mainMenu(){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
        try{
            var menuLayout = new android.widget.LinearLayout(ctx);
            var menuScroll = new android.widget.ScrollView(ctx);
            var menuLayout1 = new android.widget.LinearLayout(ctx);
            menuLayout.setOrientation(1);
            menuLayout1.setOrientation(1);

            menuScroll.addView(menuLayout);
            menuLayout1.addView(menuScroll);

            var button = new android.widget.Button(ctx);
            button.setText("Button");
            button.setOnClickListener(new android.view.View.OnClickListener({
                onClick: function(viewarg){
                    //Your Code
                }
            }));
            menuLayout.addView(button);

            //Add more buttons in this section

            menu = new android.widget.PopupWindow(menuLayout1, ctx.getWindowManager().getDefaultDisplay().getWidth()/2, ctx.getWindowManager().getDefaultDisplay().getHeight());
            menu.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.BLACK));
            menu.showAtLocation(ctx.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.TOP, 0, 0);
        }catch(error){
            print("An error occured: " + error);
        }
    }}));
}

function exit(){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
        try{
            var xLayout = new android.widget.LinearLayout(ctx);
			
            var xButton = new android.widget.Button(ctx);
            xButton.setText("x");
            xButton.setTextColor(android.graphics.Color.WHITE);
            xButton.setOnClickListener(new android.view.View.OnClickListener({
                onClick: function(viewarg){
                    exitUI.dismiss();
                    menu.dismiss();
                }
            }));
            xLayout.addView(xButton);
			
            exitUI = new android.widget.PopupWindow(xLayout, dip2px(40), dip2px(40));
            exitUI.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.TRANSPARENT));
            exitUI.showAtLocation(ctx.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.TOP, 0, 0);
        }catch(exception){
            print(exception);
        }
    }}));
}

function leaveGame(){
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
    ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
        if(GUI != null){
            GUI.dismiss();
            GUI = null;
        }
        if(menu != null){
            menu.dismiss();
            menu = null;
        }
        if(exitUI != null){
            exitUI.dismiss();
            exitUI = null;
        }
    }}));
}
```
### Standard Custom UI Template:
```
var button = new android.widget.Button(ctx);
button.setText("Button");
button.setOnClickListener(new android.view.View.OnClickListener({
    onClick: function(viewarg){
        //Your Code
    }
}));
layout.addView(button);
```
### Custom UI with OnTouchListener Template:
```
var active = false;
var button = new android.widget.Button(ctx);
button.setText("Button");
button.setOnTouchListener(new android.view.View.OnTouchListener({
    onClick: function(v, event){
        switch(event.getAction()){
            case 0:
                active = true;
                break;
            case 1:
                active = false;
                break;
        }
        return true;
    }
}));
layout.addView(button);
```
### Checkbox Template:
```
var checked = false;
var button = new android.widget.CheckBox(ctx);
button.setText("Button");
button.setChecked(checked);
button.setOnClickListener(new android.view.View.OnClickListener({
    onClick: function(viewarg){
        if(!checked){
            checked = true;
        }else{
            checked = false;
        }
    }
}));
layout.addView(button);
```
### Toggle Button Template:
```
var toggled = false;
var button = new android.widget.ToggleButton(ctx);
button.setText("Button");
button.setChecked(toggled);
button.setOnClickListener(new android.view.View.OnClickListener({
    onClick: function(viewarg){
        if(!toggled){
            toggled = true;
        }else{
            toggled = false;
        }
    }
}));
layout.addView(button);
```
### ImageView Template:
```
var directory = new android.graphics.BitmapFactory.decodeFile("Your Directory");
var img = new android.graphics.drawable.BitmapDrawable(directory); 
var image = new android.widget.ImageView(ctx);
image.setImageBitmap(img);
//If you want this image to do something, put your OnClickListener here
//If you don't want this image to do anything do this:
yourpopupwindowvariable.setTouchable(false);
```
### AlertDialog.Builder Template
```
function useItem(x,y,z,itemId,blockId,side) {
  if(itemId==101) {
    var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
      ctx.runOnUiThread(new java.lang.Runnable(){run: function(){
        try{
          var alert = new android.app.AlertDialog.Builder(ctx); //Define the alert
          alert.setTitle("Hello Sun"); //Set the title of the alert

          var scroll = new android.widget.ScrollView(ctx); //Enable scrolling
          var layout = new android.widget.LinearLayout(ctx); //Allow multiple views in the alert
          layout.setOrientation(1);

          var note = new android.widget.TextView(ctx); //Define the textview
          note.setText("It is now daytime :D"); //Make it say that it's daytime
          note.setTextColor(android.graphics.Color.WHITE);
          note.setTextSize(20);

          var sethealth = new android.widget.EditText(ctx); //Define a edittext
          sethealth.setHint("Set Health"); //Allow the player to set their health

          var params =new android.view.ViewGroup.LayoutParams(-2,-2); //Define the layout parameters
  
          layout.addView(note,params); //Add the views into our alert
          layout.addView(sethealth,params);

          alert.setView(layout); //Set the alert's view to our multiple views

          alert.setPositiveButton("Ok", new android.content.DialogInterface.OnClickListener(){ //Set our positive button
            onClick: function(viewarg){
              Player.setHealth(sethealth.getText().toString());
            }});

            alert.setNegativeButton("Ok (Don't set health)", new android.content.DialogInterface.OnClickListener(){ //Set our negative button
              onClick: function(viewarg){
            }});

            alert.setNeutralButton("Set time to night",new android.content.DialogInterface.OnClickListener(){ //Set our neutral button
              onClick: function(viewarg){
                Level.setTime(13500);
            }});
       
            var dialog = alert.create();
	        dialog.show();
      
      } catch(err){
        print("The AD.Builder has had an error! \n"+err);
    }}});
  }
}
```