With the latest changes from [#3003](https://github.com/jashkenas/backbone/issues/3003), Backbone is now even further decoupled from jQuery. You can use your favorite non-jQuery DOM manipulation library with Backbone.View, or even forgo a DOM manipulation library entirely. Backbone.View now exposes a hooks that allow a View "adapter" to easily overwrite a few key Backbone.View methods that leave the rest of the public interface mostly the same.

For most users, the changes should be minimal. If you like using jQuery please by all means continue using it. If you're interested in using something other than jQuery with your project, take a look at [Backbone.D3View](https://github.com/akre54/Backbone.D3View) for [D3](http://d3js.org/)-backed Views, and [Backbone.NativeView](https://github.com/akre54/Backbone.NativeView) for going full native. You can also use a server-side DOM library like [jsdom](https://github.com/tmpvar/jsdom) or [cheerio](https://github.com/MatthewMueller/cheerio) as in [this gist example](https://gist.github.com/nhunzaker/9676031).

View Hooks:
------

There are 8 total overridable methods:
* `$` for view-scoped element lookup. Takes a string `selector` and returns an array-like object (i.e. an object with a numeric `length` property, like an NodeList, an Array, or a jQuery context) for easy iteration. See [Backbone.View](http://git.io/XYHxvQ) and [Backbone.NativeView](http://git.io/qlzRUQ) implementations.
* `_createElement` creates an element given a `tagName`. Useful for out-of-browser DOM creation (for instance server-side rendering). [Backbone.View](http://git.io/4N4XLQ) and Backbone.NativeView use the same method.
* `_removeElement` to remove the view's element from the DOM. [Backbone.View](http://git.io/UO8Haw) and [Backbone.NativeView](http://git.io/7yH_TQ).
* `delegate` to add a single event listener to the view's `this.el` property, with the benefit of easy bookkeeping for later event removal. [Backbone.View](http://git.io/ZTa8Yw) and [Backbone.NativeView](http://git.io/X1hFxg).
* `undelegate` to remove a single event listener, the inverse of `delegate`. The `selector` and `listener` arguments are optional. [Backbone.View](http://git.io/WKi1dQ) and [Backbone.NativeView](http://git.io/gZBkTA).
* `undelegateEvents` to remove all events added by `delegate`. [Backbone.View](http://git.io/VOA8kA) and [Backbone.NativeView](http://git.io/nJSeCg).
* `_setElement` sets the view's `this.el` property from a string of HTML, a string selector, or a string element. [Backbone.View](http://git.io/c4xZ0w) and [Backbone.NativeView](http://git.io/rhXZhA).
* `_setAttributes` applies a hash of attributes to the element. [Backbone.View](http://git.io/bHcCtw) and [Backbone.NativeView](http://git.io/_MlC1Q).

Ajax methods:
-------------
A number of drop-in replacements for `Backbone.ajax` provide feature parity with `jQuery.ajax` without jQuery. A native implementation is available as [Backbone.NativeAjax](https://github.com/akre54/Backbone.NativeAjax).

For Plugin Authors:
-------------------

Since we can no longer rely on the existence of the jQuery-friendly interface of `view.$el.on` to be present on all Views, Backbone.View exposes two new hooks for event delegation, `view.delegate` and `view.undelegate`. It also requires that the return value from `view.$` be an array-like object (a 0-indexed element list with a numeric `length` property, like an Array, a NodeList, or a jQuery context). You should iterate over the return value of `view.$` with Underscore methods like `_.each` and `_.map` and use native element methods on the results:

```js
_.each(view.$('.title'), function(el) {
  el.classList.add('active');
});
```