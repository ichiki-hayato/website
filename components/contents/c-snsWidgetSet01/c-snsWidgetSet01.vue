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
<style lang="stylus">
@import "~/assets/stylus/_s_config"
@import "~/assets/stylus/_s_mixin"

.c-snsWidgetSet01
	container-type inline-size
	padding clamp(80px, 8%, 160px) clamp(20px, 3%, 40px) clamp(50px, 6%, 80px)
	.componentWrapper
		display flex
		justify-content center
		max-width 1360px
		margin 0 auto

		+MQ_MAX(RES_WID_SMALL01)
			flex-direction column
			justify-content center
			align-items center

		.group
			width 48%
			+MQ_MAX(RES_WID_SMALL01)
				width 100%

			&.is-youtube
				.block.is-youtube
					position relative
					width 100%
					padding-top 56.25%
					border-radius 10px
					overflow hidden
					iframe
						position absolute
						top 0
						right 0
						width 100%
						height 100%
</style>
