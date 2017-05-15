### Default Implementation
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

### Customizations
* If you want to set custom date and time format for preview, you can simply pass it to intent.

```java
  intent.putExtra(TimePicker.TIME_FORMAT, new SimpleDateFormat("hh:mm a"));
  intent.putExtra(TimePicker.DATE_FORMAT, new SimpleDateFormat("dd MMM yyyy"));
```

* To set a particular date for custom selection, pass **Calendar** instance of any date to intent.
```java
  Calendar calendar = Calendar.getInstance();
  calendar.set(Calendar.DATE, 12);
  calendar.set(Calendar.MONTH, 1);
  intent.putExtra(TimePicker.DAY, calendar);
```

* To select particular preset, pass enumeration. 
```java
  intent.putExtra(TimePicker.FILTER, TimePicker.Filter.TODAY);
```

That's all!