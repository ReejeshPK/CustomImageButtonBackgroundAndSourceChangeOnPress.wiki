# **Custom ImageButton Background And Source Change OnPress**
If you need to change both the background and the Image source (srcCompat or src) at the same time during button press, this will help.

_Normal State vs Button Pressed State_

![Normal View](https://i.ibb.co/4phYBZz/Webp-net-resizeimage-1.png)
![Pressed State](https://i.ibb.co/TbFdX9s/Webp-net-resizeimage-2.png)

Steps to try:

1. Add the implementation

2. Use the ImageButtonView

```xml
<com.blogspot.cavemanbacktocave.buttonpressbgsrc.MyImageButton
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintDimensionRatio="2:1"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintWidth_percent="0.4"
        app:normalBackground="@drawable/my_background_normal_state"
        app:normalSrc="@drawable/ic_arrow_forward_normal"
        app:pressedBackground="@drawable/my_background_pressed_state"
        app:pressedSrc="@drawable/ic_arrow_forward_pressed" />
```


