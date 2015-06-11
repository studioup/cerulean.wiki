It's possible to block cookies from iframes by wrapping them like this:

`<?php if(cookie_enabled()) {  ?>`
    `<a class="twitter-timeline" href="https://twitter.com/studioup" data-widget-id="605305928662020096">Tweet di @studioup</a>`
`<script>!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://platform.twitter.com/widgets.js";fjs.parentNode.insertBefore(js,fjs);}}(document,"script","twitter-wjs");</script>`
`<?php } ?>`