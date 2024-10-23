# Day-Night

The TimeController is globally loaded in Godot and emits events whenever the in-game time or day changes.this:

```c#
TimeController.Instance.TimeTick += YourOwnFunctionTime;
TimeController.Instance.DayChanged += YourOwnFunctionDay;
```

```c#
private void YourOwnFunctionTime(int day, int hour, int minute)
private void YourOwnFunctionDay(int day)
```

# Weather

The WeatherCycle is also globally loaded in Godot and emits an Event whenever the weather changes.

```c#
WeatherCycle.Instance.WeatherChanged += HandleWeatherChange;
```

```c#
private void HandleWeatherChange(Weather newWeather)
```