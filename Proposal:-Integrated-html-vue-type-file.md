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


A file format spec specifically suited for frontend designers especially, since it only contains markup and CSS only.

Format is similar to `.vue` spec (at a very basic level), but the `<css>` imports part is under consideration: to support importing CSS module singleton-cached instances as component class's `static var {{name}}` references accordingly. 

But of course, the Haxe codebase is still in a seperate .hx file that coders will have to view split screen in their IDEs.

The `.vue`-like template is parsed as a form of HTML to XML conversion, than analysed accordingly to validate against the relevant HaxeVx component codebase according to spec https://github.com/Glidias/haxevx/wiki/Proposal:-Lint-Vue-templates-and-check-bindings-against-Haxe-codebase , so you get full strict-typed compiling when doing development builds, and, depending on your IDE, quick jumping to compile-time error locations in the `.vue` file, useful for any developer/designer hopefully. So, no more typos or mismatched types with CSS modules and template code bindings.

By default, the build macro will use following file extension priority: `.vue` `.html`,  if file extension is left undefined.