## NAME

loading层


## OPTIONS

Name | Type | Necessary | Description | Default | Arguments
---- | ---- | --------- | ----------- | ------- | ---------
shade| array | false | 遮罩颜色和透明度  |[0.7,'#ffffff'] | -
msg  | String| false | 提示文字  |'loading...' | -
color| String| false | 文字颜色  |'#000000'| -
time | int   | false | 等待时间  | 0 | 
closeLoading| Function | false | 关闭loading层的方法  | - | 

>实例化对象会自动弹出loading层；
> 如果等待时间为0，则loading层不会关闭，需要调用closeLoading方法来关闭。

## EXAMPLE

``` js
var loading = new Finfosoft.Loading({
        shade:['0.7','#ffffff'],
        color:'#000000',
        msg:'loading...',
        time:4000
    });
```

## LIVE-DEMO
[https://codefine.github.io/finfosoft/examples/Loading.html](https://codefine.github.io/finfosoft/examples/Loading.html)