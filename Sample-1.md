Requested in #54 issue

```dart
class MyHomePage extends StatefulWidget {
  MyHomePage({Key key, this.title}) : super(key: key);

  final String title;

  @override
  _MyHomePageState createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  List<FlutterSliderHatchMarkLabel> labels = [];
  List<Map<dynamic, dynamic>> mLabels = [];
  double lowerValue = 3;
  double upperValue = 8;

  void initState() {
    super.initState();

    for (int i = 0; i < 26; i++) {
      mLabels
          .add({"percent": i * 100 / 25, "label": String.fromCharCode(i + 65)});
    }
    labels = updateLabels(lowerValue * 100 / mLabels.length, upperValue * 100 / mLabels.length);
  }

  @override
  Widget build(BuildContext context) {

    return Scaffold(
      appBar: AppBar(
        title: Text(widget.title),
      ),
      body: Container(
        height: 300,
        child: FlutterSlider(
            rangeSlider: true,
            min: 0,
            max: labels.length.toDouble(),
            values: [lowerValue, upperValue],
            axis: Axis.vertical,
            handler: FlutterSliderHandler(
                decoration: BoxDecoration(),
                child: Container(
                  decoration: BoxDecoration(
                      borderRadius: BorderRadius.circular(5),
                      color: Color(0xffFBCA45),
                      border:
                          Border.all(color: Colors.deepOrange, width: 1)),
                )),
            rightHandler: FlutterSliderHandler(
                decoration: BoxDecoration(),
                child: Container(
                  decoration: BoxDecoration(
                      borderRadius: BorderRadius.circular(5),
                      color: Color(0xffFBCA45),
                      border:
                          Border.all(color: Colors.deepOrange, width: 1)),
                )),
            handlerWidth: 30,
            handlerHeight: 17,
            touchSize: 20,
            tooltip: FlutterSliderTooltip(
                direction: FlutterSliderTooltipDirection.right,
                boxStyle: FlutterSliderTooltipBox(
                    decoration:
                        BoxDecoration(color: Colors.orangeAccent))),
            hatchMark: FlutterSliderHatchMark(
                labels: labels,
                distanceFromTrackBar: 3,
                smallLine: FlutterSliderSizedBox(height: 1, width: 1),
                bigLine: FlutterSliderSizedBox(height: 1, width: 1)),
            trackBar: FlutterSliderTrackBar(
                activeTrackBarHeight: 25,
                inactiveTrackBarHeight: 25,
                activeTrackBar: BoxDecoration(color: Colors.deepOrange)),
            onDragging: (a, b, c) {
              setState(() {
                labels = updateLabels(
                    b * 100 / mLabels.length, c * 100 / mLabels.length);
              });
            },
            onDragCompleted: (a, b, c) {
              setState(() {
                labels = updateLabels(
                    b * 100 / mLabels.length, c * 100 / mLabels.length);
              });
            }),
      ),
    );
  }

  List<FlutterSliderHatchMarkLabel> updateLabels(
      double leftPercent, double rightPercent) {
    List<FlutterSliderHatchMarkLabel> newLabels = [];
    for (Map<dynamic, dynamic> label in mLabels) {
      if (label['percent'] >= leftPercent && label['percent'] <= rightPercent) {
        newLabels.add(FlutterSliderHatchMarkLabel(
            percent: label['percent'],
            label: Text(
              label['label'],
              style: TextStyle(
                  color: Colors.white,
                  fontSize: 13,
                  fontWeight: FontWeight.bold),
            )));
      } else {
        newLabels.add(FlutterSliderHatchMarkLabel(
            percent: label['percent'],
            label: Text(
              label['label'],
              style: TextStyle(
                  color: Colors.grey,
                  fontSize: 13,
                  fontWeight: FontWeight.bold),
            )));
      }
    }
    return newLabels;
  }
}

```

and the result
![result](http://flutterdev.site/public/images/slider.gif)

