Simply reference the proxy endpoint provided inside your HTML and you're good to go:
```html
<script src="/api/proxies" type="text/javascript"></script>
```
It allows you to use it in JavaScript like this:
```javascript
$.proxies.person.get()
  .done(function(people) {
    //do something with people
});

$.proxies.person.get(2)          //get person with id = 2
  .done(function(person) {
    //do something with person
});
```

> This functionality was adopted from [ProxyApi](https://github.com/stevegreatrex/ProxyApi) - kudos to Stephen Greatrex :)