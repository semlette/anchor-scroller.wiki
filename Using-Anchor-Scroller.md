## Download

### As module
```shell
npm install anchor-scroller --save
# or use yarn
yarn add anchor-scroller
```

```javascript
import AnchorScroller from 'anchor-scroller';

new AnchorScroller();
```

### As global variable
```html
<script src="https://unpkg.com/anchor-scroller@1.2.0/distribution/AnchorScroller.js"></script>
<script>
 new AnchorScroller();
</script>
```


## Usage

Anchor Scroller needs to be initialised to work. To do so, use the `new` keyword

```javascript
const scroller = new AnchorScroller(/* options parameter */);
```

### Options

You can pass an optional options object to tweak Anchor Scroller's behaviour.


#### Animation

###### Type: `function(time: number, start: number, change: number, duration: number): number`

###### Default:
```javascript
function (time, start, change, duration) {
  return ((time /= duration / 2) < 1)
    ? change / 2 * time * time * time + start
    : change / 2 * ((time -= 2) * time * time + 2) + start;
}
```

###### Example: 
```javascript
new AnchorScroller({
  animation: function (time, start, change, duration) {}
})
```

Anchor Scroller provides an easing animation out of the box, but can be replaced with the animation option. [Robert Penner has made some good ones](http://robertpenner.com/easing/).

#### Check parent element

###### Type: `boolean`

###### Default: `false`

###### Example:
```javascript
new AnchorScroller({
  checkParent: true 
})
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

###### Type: `string | undefined`

###### Default: `undefined`

###### Example:
```javascript
new AnchorScroller({
  class: 'anchor-scroll'
})
```

You can make Anchor Scroller only react on elements with a certain class by passing a string to the `class` option.

#### Timing

##### Increment

###### Type: `number`

###### Default: `25`

###### Example:
```javascript
new AnchorScroller({
  time: {
    increment: 25
  }
)}
```

##### Duration

###### Type: `number`

###### Default: `1500`

###### Example:
```javascript
new AnchorScroller({
  time: {
    duration: 1500
  }
)}
```

### Methods

#### `.destroy`
If you no longer need Anchor Scroller to run, just run the `destroy` method and it will stop.

###### Usage:
```typescript
declare function destroy(): void;
```

###### Example:
```javascript
const scroller = new AnchorScroller();

scroller.destroy();
```

#### `.scroll`
Scrolls the page to given position.

###### Usage:
```typescript
declare function scroll(to: number): void;
```

###### Example:
```javascript
const scroller = new AnchorScroller();

scroller.scroll(1000);
```