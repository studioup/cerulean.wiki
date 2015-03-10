A set of classes to force the aspect ratio of an html element, written in pure CSS.
credits: http://www.mademyday.de/css-height-equals-width-with-pure-css.html

    <div class="box">
        <div class="content"></div>
    </div>`

This will force a div to assume a 1:1 proportion, content is optional.

***

    <div class="box ratio2_1">
        <div class="content"></div>
    </div>`
it's also possible to specify other formats 

`ratio2_1`
will will force a div to assume a 2:1 proportion (height is half of the width)

`ratio1_2`
will will force a div to assume a 1:2 proportion (height is twice the width)

`ratio4_3`
will will force a div to assume a 4:3 proportion (like older TVs)

`ratio16_9`
will will force a div to assume a 16:9 proportion (like modern TVs)

