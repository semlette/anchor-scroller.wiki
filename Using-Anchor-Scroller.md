## Download

### As module
```shell
npm install anchor-scroller --save
```

or with yarn

```shell
yarn add anchor-scroller
```

### As global variable
```html
<script src="https://unpkg.com/anchor-scroller@1.0.0/distribution/AnchorScroller.js"></script>
```

Will be available as `AnchorScroller`


## Usage

Anchor Scroller needs to be initialised to work. To do so, use the `new` keyword

```javascript
const scroller = new AnchorScroller(/* options parameter */);
```

### Options

You can pass an optional options object to tweak Anchor Scroller's behaviour.


#### Animation
```typescript
{
  'animation': function (time: number, start: number, change: number, duration: number): number {}
}
```
Anchor Scroller provides an easing animation out of the box, but can be replaced with the animation key. [Robert Penner has made some good ones](http://robertpenner.com/easing/).

#### Check Parent element
```typescript
{
  'checkParent': true 
}
```

If you have markup like this and click on `Scroll to my anchor`, you will click on the `<li>` and not the `<a>`. Anchor Scroller will then ignore the click. But with the `checkParent` option, you can make it check the parent element and make it scroll as if you clicked on the `<a>`.

```html
<ul>
  <a href="#my-anchor">
    <li> Scroll to my anchor </li>
  </a>
</ul>
```

#### Class
You can make Anchor Scroller on react on elements with a certain class

```typescript
{
  'class': 'anchor-scroll'
}
```

### Methods

#### destroy
```typescript
const scroller = new AnchorScroller();

scroller.destroy();
```
If you no longer need Anchor Scroller to run, just run the `destroy` method and it will stop.