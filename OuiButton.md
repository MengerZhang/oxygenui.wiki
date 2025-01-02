Sure like what ur think, just a button

Usage:
```dart
OuiButton(
  children: [
    Text(
      "Button",
      style: TextStyle(color: Colors.white),
    )
  ],
)
```

Properties:
|Name|Type|Description|
|:---:|:---:|:---:|
|width|double|Button Width|
|height|double|Button Height|
|radius|double|Button BorderRadius|
|size|[OuiButtonSize](https://github.com/MengerZhang/oxygenui/wiki/OuiButton)|Button Size|
|theme|[OuiButtonTheme](https://github.com/MengerZhang/oxygenui/wiki/OuiButton)|Button Theme|
|color|[OuiColorSet](https://github.com/MengerZhang/oxygenui/wiki/OuiButton)|Button Color|
|activeColor|[OuiColorSet](https://github.com/MengerZhang/oxygenui/wiki/OuiButton)|Button Active Color|

  // Active Color
  final OuiColorSet? activeColor;
  // BoxShadow
  final List<BoxShadow>? boxShadow;
  // Gap between icon and text
  final double? gap;
  // Click Event
  final void Function()? onTap;
  // Status Change Event
  final OuiButtonStatusChangedCallback? onStatusChange;
  // MainAxisAlignment, default is center
  final MainAxisAlignment mainAxisAlignment;
  // CrossAxisAlignment, default is center
  final CrossAxisAlignment crossAxisAlignment;
  // Icon
  final Icon? icon;
  // Text
  final String text;