<template lang="pug">
	section.c-snsWidgetSet01
		.componentWrapper
			.group.is-youtube
				.block.is-youtube
					.
						<iframe width="560" height="315" src="https://www.youtube.com/embed/A-yrhZGx3lg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</template>
<script>
export default {
	name: 'c-snsWidgetSet01',
};
</script>
<style lang="stylus" scoped>
@import "~assets/css/foundation/_s-variables"
@import "~assets/css/foundation/_s-mixins"
.c-snsWidgetSet01
	margin-bottom 120px
	+MQ_MAX(SP_RES_W)
		margin-bottom 0
	.componentWrapper
		.group
			width 48%
			margin-right auto
			margin-left auto
			+MQ_MAX(SP_RES_W)
				width 100%
				margin-bottom 40px
			.block
				position relative
				width 100%
				padding-top 56.25%
				iframe
					position absolute
					top 0
					left 0
					width 100%
					height 100%
</style>
