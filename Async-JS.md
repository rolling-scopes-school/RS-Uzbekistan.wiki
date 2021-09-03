# Async JS

## Task
- Find any free API with weather info (GET Request), City and temperature will be enough(some of them may ask you for logging to get token. Try to find something without request limits or with high limits) If somebody find something good - share it with a group :)
- Create 3 functions (`getWeatherXmlHttpRequest`, `getWeatherPromise`, `getWeatherAsync`) [NOTE!!!] Each function is doing WHOLE process and they are INDEPENDENT, so you may run them in parallel. You are creating 3 functions that are doing SAME job but with different implementation. Consider it as you are solving one task in 3 different ways.
- Each function should return array of 3 arrays containing info as objects:
1. 3 constant cities (New York, Paris, Sidney);
2. 1 city (Tashkent);
3. 1 of 3 cities where request will be executed FASTER (Minsk, Moscow, Kyiv, means if request for Minsk took 1s, for Kyiv - 1.5s, for Moscow - 2s - Minsk should be chosen);

Result may look something like this:
```
[
    [
        { city: 'New York', weather: '+16'},
        { city: 'Paris', weather: '+24'},
        { city: 'Sidney', weather: '+26'}
    ], 
    [
        { city: 'Tashkent', weather: '+33'}
    ],
    [
        {city: 'Kyiv', weather: '+20’} // Beacause result for Kyiv came faster
    ]
]
```
- Array should be filled sequentially. You can fetch result for next item only when previous one is already filled (e.g. you can not request weather for Tashkent until you get weather for 3 cities in previous array)
- Create simple ui with 3 buttons to call each function on click and display results in console or UI (additional complexity: create decent looking UI for weather display)
- Your functions should be able to handle errors. If Error occurs, all process should be abandoned and retried after 5 seconds from the very beginning (e.g. you may implicitly turn of connection in dev tools and turn it on after some time, code should not fail and get results after several retries until connection is ok. API or other errors should be handled as well. Function Button should clicked ONCE, retires should be scheduled automatically, without additional user actions
- Timers may be used, but don’t use them where things may be done without them (requests and etc.)

Function restrictions:
- `getWeatherXmlHttpRequest`: usage of `XMLHttpRequest` ONLY (no promises, async/await, no fetch() or other libs)
- `getWeatherPromise`: usage of promises (`fetch()` or equal), all Promise API (`Promise.all()`, `Promise.race()`) is necessary. `async/await` functions are FORBIDDEN. Additional complexity: instead of `fetch()` write `myCustomFetch(url)` that will wrap `XMLHttpRequest` functionality into promise and make it possible to work with promises (`.then()`, etc)
- `getWeatherAsync`: `async` function should be used, usage of `Promise.all()` and `Promise,race()` is allowed, `Promise.then()` and `Promise.catch()` are FORBIDDEN

These rules applies not only for 3 root functions, but for all functions that is used by one of them. In general, you should implement 3 ways of solving this task with 3 sets of rules for each.

