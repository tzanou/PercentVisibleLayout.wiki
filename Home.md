



##OnVisibilityPercentChangedListener


  ```java    
mCustomLayout.setOnVisibilityPercentChangedListener(new PercentVisibleLayout.OnVisibilityPercentChanged() {
 @Override
public void onVisibilityChange(int verticalClip, int horizontalClip, int percentageHeight, int percentageWidth) {


 if(verticalClip==PercentVisibleLayout.TOP){
 // top part is not visible

 }else if (verticalClip==PercentVisibleLayout.BOTTOM){
 // bottom part is not visible

 }else if (verticalClip==PercentVisibleLayout.TOP_AND_BOTTOM){
 // both parts (top and bottom) are not visible

 }else if (verticalClip==PercentVisibleLayout.NOWHERE && percentageHeight==0){
 // view is completely invisible vertically 

 }else if (verticalClip==PercentVisibleLayout.NOWHERE && percentageHeight==100){
 // view is completely visible vertically 

 }

  mText.setText("Visible height percentage is " + percentageHeight +"%");


  if(horizontalClip==PercentVisibleLayout.LEFT){
   // left part is not visible

  }else if (horizontalClip==PercentVisibleLayout.RIGHT){
   // right part is not visible

  }else if (horizontalClip==PercentVisibleLayout.LEFT_AND_RIGHT){
   // both parts ( left and right ) are not visible

  }else if (horizontalClip==PercentVisibleLayout.NOWHERE && percentageWidht==0 ){
    // view is completely invisible horizontally

   }else if (horizontalClip==PercentVisibleLayout.NOWHERE && percentageWidht==100 ){
    // view is completely visible horizontally

   }

  mText.setText("Visible width percentage is " + percentageWidht  +"%");

            }
        });

```


##OnVisibilityPixelChangedListener


  ```java    
   mCustomLayout.setOnVisibilityPixelChangedListener(new PercentVisibleLayout.OnVisibilityPixelChanged() {
            @Override
            public void onVisibilityChange(int fromHeight, int fromWidth, int pixelHeight, int pixelWidth) {
  //Same use as above.Only the pixelHeight/pixelWidth are representing visible pixels and not visible percentage
            }
        });

 ```
##Other Methods


  ```java    
  
    
        mCustomLayout.setMaxHorizontalPercentage(66);
        //listener will be called only if percentageWidth is  <= 66
        

        mCustomLayout.setMinHortizontalPercentage(50);
       //listener will be called only if percentageWidth is  >=50

        mCustomLayout.setMaxVerticalPercentage(44);
       //listener will be called only if percentageHeight is  <=44

        mCustomLayout.setMinVerticalPercentage(88);
      //listener will be called only if percentageHeight is  >=88

      /* IMPORTANT !! if you set more than one limit then BOTH must be
         reached in order for the listener to get called!!

       ex. if you set setMaxHORIZONTALPercentage(66) 
       and layout reaches 80 ,
       if VERTICAL visibility is changed listener WONT be called */ 

        mCustomLayout.allowDuplicates(false);
    /* Sometimes if layout is too big it might have same visibility as the layout scrolls.If you dont want                   the listener to be called if last percentage value is the same set allowDuplicates to false (is true by default) */


        mCustomLayout.resetPercentageLimits();
     //Resets all limits

 ```