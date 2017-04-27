### Proposal: Integrated `.html`/`.vue`-type file for HaxeVx components' markup + CSS modules  (with compile-time strict-typed checking).

	<template>
	 <div class="dot-big">
		<div @click="doClickMe()" :wonderful="123" class="${STYLE.abc} ${dddStyle.wonderFl} dot-big-pulse"></div>
		<div class="dot-big-shape"></div>
	</div>
	</template>

	<style name="STYLE">
	.abc {
		color:#ff0000;
	}
	.wonder-fl {

	}
	</style>

	<css>
		<i file="filename/fawf.css" name="GLOBAL" />
		<i file="blahblah/awfaw/ffss.scss" name="CSTYLE"/>
		<i className="com.blahblah.some.StaticClass" name="dddStyle"/>
	</css>


A file format spec specifically suited for frontend designers only to focus on markup and CSS only.

Format is similar to `.vue` spec (at a very basic level), but this also includes `<css>` imports to import CSS modules as component class's `static var {{name}}` accordingly. 

But of course, the Haxe codebase is still in a seperate .hx file that you have to view split screen.

Template is parsed as a form of HTML to XML conversion, than analysed accordingly to validate against the relevant HaxeVx component codebase, in a strict-typed manner when doing development builds. So, no more typos/mismatched types with CSS modules and code bindings.