A small plugin that allow to scroll to a target element on click.

The minimum configuration requires an element to watch against click event and an element to scroll to.

Simply add a property named _data-scroll-target_ to the trigger element, the value of the property will be the jquery expression used to acquire the target element.

It's possible to define a scroll offset, to do so, just add a property named _data-scroll-target_, the value has to be declared in pixels.

It's possible to alter the animation duration, to do so, just add a property named _data-scroll-duration_, the value has to be declared in milliseconds.


    <button id="scroll-to-content" data-scroll-target="#main-container" data-scroll-offset="200" data-scroll-duration="200">
        <?php _e('Scroll down','cerulean'); ?>
    </button>`