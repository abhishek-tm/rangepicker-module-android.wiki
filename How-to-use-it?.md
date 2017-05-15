This range picker is an 'Activity for Results'. So simply launch it with a response code like below...

```java
startActivityForResult(new Intent(this, TimePicker.class), 1992);
```
And obtain the results in 'onActivityResult()' as following...

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    if (resultCode == Activity.RESULT_OK && requestCode == 1992) {
        Calendar from = (Calendar) data.getSerializableExtra(TimePicker.FROM);
        Calendar to = (Calendar) data.getSerializableExtra(TimePicker.TO);
    }
}
```
That's all! :wink: