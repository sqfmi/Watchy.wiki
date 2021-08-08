# Timezones

## Daylight savings time

The RTC in Watchy doesn't know anything about timezones. You can set it to your local time, like the default `Watchy.cpp` does, but that doesn't handle daylight savings time well. To adjust for daylight savings time, that means something has to set the RTC to the new time when the time changes. Until you do, your Watchy will have the wrong time. This may not be a big issue for you, but if it is, read on.

## Localtime

The `localtime` function knows how to convert UTC to your local time, using timezone rules to know when DST starts and ends. It uses the `TZ` environment variable and the `tzset()` function. This is explained in the [Espressif documentation for timezones](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/system_time.html#timezones). To use this, you set the RTC to UTC, and convert UTC to your local time using `localtime` or `localtime_r` whenever you need it.

## System time

When Watchy wakes up from deep sleep, the system clock is not set. If you never use `now()` or `time()` this is not a problem but if you want `now()` and `time()` to return correct results, you will need to set the system time. The easiest way is probably something like:

```c++
  tmElements_t currentTime;
  if (RTC.read(currentTime) == 0) {
    time_t t = makeTime(currentTime);
    setTime(t);
    timeval tv = {t, 0};
    settimeofday(&tv, nullptr);
  }
```
in your Watchy `init()` function.