## NAME

开关

## ATTENTION

容器推荐宽高比： **4 : 1**

## OPTIONS

Name | Type | Necessary | Description | Default | Arguments
---- | ---- | --------- | ----------- | ------- | ---------
el | String | true | 容器DOM选择器 | - | -
ui | Array | false | 左右状态内容 | ["LEFT", "RIGHT"] | -
mainColor | String | false | 主色调 | "#1ab394" | -
sliderColor | String | false | 滑块色 | `mainColor` | -
status| Number | false | 开关状态  | 0 | -
onChanged| Function | false| 状态改变后的回调  | - | `status`

## METHODS

* `reset()` 重置，回到上次记录值的状态

## EXAMPLE

``` js
new Finfosoft.OnOff({
    el: '.app',
    ui: ['LEFT', 'RIGHT'],
    mainColor: '#1ab394',
    sliderColor: '#ff4400',
    status: 1,
    onChanged: function(status) {
        console.log(status);
    }
});
```

## LIVE-DEMO
[https://codefine.github.io/finfosoft/examples/OnOff.html](https://codefine.github.io/finfosoft/examples/OnOff.html)