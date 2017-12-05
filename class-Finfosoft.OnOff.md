## NAME

开关

## SUPPORT

IE9.0及以上浏览器

## OPTIONS

Name | Type | Necessary | Description | Default | Arguments
---- | ---- | --------- | ----------- | ------- | ---------
el | String | true | 容器DOM选择器 | - | -
status| Number | false | 开关状态  | 0 | -
onChanged| Function | false| 状态改变后的回调  | - | status

## METHODS

* `reset()` 重置，回到上次记录值的状态

## EXAMPLE

``` js
new Finfosoft.OnOff({
    el: '.finfosoft-onoff',
    status: 1,
    onChanged: function(status) {
        console.log(status);
    }
});
```