It's possible to block cookies from iframes by wrapping them like this:

`<?php if(cookie_enabled()) {  ?>`<br>
    Content to block like a twitter widget<br>
`<?php } ?>`