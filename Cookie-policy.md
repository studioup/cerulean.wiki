It's possible to block cookies from iframes from php by wrapping them like this:

```<?php if(cookie_enabled()) {  ?>`<br>
    Content to block like a twitter widget<br>
`<?php } ?>```


2 - Add the class "ce-elm" and type="text/plain" to scripts that install cookies

