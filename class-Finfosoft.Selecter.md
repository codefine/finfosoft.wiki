## NAME

自定义下拉菜单

## ATTENTION

容器推荐宽高比： 无

## OPTIONS

Name | Type | Necessary | Description | Default | Arguments
---- | ---- | --------- | ----------- | ------- | ---------
el | String | true | 容器DOM选择器 | - | -
initVal | Array | true | 初始下拉菜单数据  | - | -
headerText | String | false | 头部输出初始内容  | initVal[0] | -
layoutCount | Number | false | 显示的下拉菜单个数  | 5 | -
textIndent | Number | false | 内容首字母/汉字缩进  | 30 | -
headerBg | String | false | 头部输出初始背景色  | ‘#f9f8e8’ | -
headerHeight | Number | false | 头部输出初始高度  | 30 | -
optionBg | String | false | 下拉菜单初始背景色  | ‘#ffe1b6 | -
isBottomPull | Boolean | false | 是否创建底部下拉按钮  | true | -
bottomPullHeight | Number | false | 下拉按钮初始高度 | 20 | -
bottomPullBg | String | false | 下拉按钮初始背景色  | ‘#f9f8e8’ | -
unfload | Boolean | false | 初始是否展开下拉菜单  | false | -
onChanged | Function | false | 选择改变回调  | - | index,value


## EXAMPLE

``` js
new Finfosoft.Selecter({
	el : "#test",                              
	initVal : [1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20],
	headerText : "测试",
	layoutCount : 5,
	textIndent : 50,
	headerBg : "#f9f8e8",
	headerHeight : 30,
	optionBg : "#ffe1b6",
	isBottomPull : true,
	bottomPullHeight : 20,
	bottomPullBg : "#f9f8e8", 
	unfload : true,                              
	onChanged: function(index,value) {
		console.log("index ==" + index + "---" + typeof(index));
		console.log("value ==" + value + "---" + typeof(value));
	}
})
```

## LIVE-DEMO
[https://codefine.github.io/finfosoft/examples/Selecter.html](https://codefine.github.io/finfosoft/examples/Selecter.html)