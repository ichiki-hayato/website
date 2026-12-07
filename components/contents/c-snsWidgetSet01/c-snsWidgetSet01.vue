<template lang="pug">
	section.c-snsWidgetSet01
		.componentWrapper
			.group.is-youtube
				.block.is-youtube
					.
						<iframe width="560" height="315" src="https://www.youtube.com/embed/A-yrhZGx3lg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

			.group.is-twitter
				.block.is-twitter
					.
						<a class="twitter-timeline" data-width="100%" data-height="359" href="https://x.com/hayatoichiki?ref_src=twsrc%5Etfw">Posts by hayatoichiki</a>
					.fallback(v-if="showTwitterFallback")
						a(href="https://x.com/hayatoichiki" target="_blank" rel="noopener noreferrer") Xで市来ハヤトの投稿を見る

</template>
<script>
	export default {
		name: 'c-snsWidgetSet01',
		data() {
			return {
				// data: [],
				showTwitterFallback: false,
			};
		},
		props: {},
		created() {},
		mounted() {
			this.loadTwitterWidget();
		},
		beforeDestroy() {
			clearTimeout(this.twitterFallbackTimer);
		},
		methods: {
			loadTwitterWidget() {
				const SRC = 'https://platform.twitter.com/widgets.js';
				const fail = () => {
					if (!this._isDestroyed) this.showTwitterFallback = true;
				};
				const hasTwitterIframe = () =>
					!!this.$el.querySelector('.block.is-twitter iframe, iframe.twitter-timeline, iframe[id^="twitter-widget"]');

				// 一定時間経ってもTwitter用iframeが生成されなければフォールバックを表示
				this.twitterFallbackTimer = setTimeout(() => {
					if (!hasTwitterIframe()) fail();
				}, 8000);

				// 公式の twttr.ready パターン
				window.twttr = (function (d, s, id) {
					const t = window.twttr || {};
					let js = d.getElementById(id) || d.querySelector('script[src="' + SRC + '"]');
					if (!js) {
						js = d.createElement(s);
						js.id = id;
						js.src = SRC;
						js.async = true;
						js.charset = 'utf-8';
						js.addEventListener('error', fail);
						d.head.appendChild(js);
					}
					if (!t.ready) {
						t._e = t._e || [];
						t.ready = function (f) { t._e.push(f); };
					}
					return t;
				})(document, 'script', 'twitter-wjs');

				window.twttr.ready((twttr) => {
					if (this._isDestroyed) return;
					if (!twttr || !twttr.widgets || typeof twttr.widgets.load !== 'function') {
						fail();
						return;
					}
					if (twttr.events && typeof twttr.events.bind === 'function') {
						twttr.events.bind('rendered', (e) => {
							if (!this._isDestroyed && e && e.target && this.$el.contains(e.target)) {
								clearTimeout(this.twitterFallbackTimer);
								this.showTwitterFallback = false;
							}
						});
					}
					twttr.widgets.load(this.$el);
				});
			},
		},
		computed:{},
	}
</script>
<style lang="stylus">
	@import "~/assets/stylus/_s_config"
	@import "~/assets/stylus/_s_mixin"

	.c-snsWidgetSet01
		container-type inline-size
		padding clamp(80px, 8%, 160px) clamp(20px, 3%, 40px) clamp(50px, 6%, 80px)
		.componentWrapper
			display flex
			justify-content space-between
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

					&:nth-of-type(n + 2)
						margin-top 6%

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
				&.is-twitter
					.block.is-twitter
						position relative
						width 100%
						padding-top 56.25%
						border-radius 10px
						overflow hidden
						+MQ_MAX(RES_WID_SMALL01)
							padding-top 80%
							
						&:after
							content ''
							display inline-block
							position absolute
							top 0
							left 0
							width 100%
							height 100%
							border-radius 10px
							box-sizing border-box
							border 1px solid rgb(207, 217, 222)
							pointer-events none
						.twitter-timeline
							position absolute
							top 0
							right 0
							width 100%
							height 100%
							iframe
								height 100% !important
						.fallback
							position absolute
							top 0
							left 0
							display flex
							justify-content center
							align-items center
							width 100%
							height 100%
							padding 20px
							box-sizing border-box
							background #fff
							text-align center
							a
								color rgb(29, 155, 240)
								font-weight bold
								text-decoration underline
</style>
