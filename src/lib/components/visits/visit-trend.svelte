<script lang="ts">
	import { formatInt } from '#lib/utils';
	import type { VisitDay } from '#lib/types/api';

	interface Props {
		/** Chronological daily counts, newest last. */
		days: VisitDay[];
		error?: string | null;
	}

	let { days, error = null }: Props = $props();

	const WIDTH = 1000;
	const HEIGHT = 248;
	const PAD = { top: 14, right: 8, bottom: 38, left: 48 };

	const WEEKDAY_ZH: Record<string, string> = {
		Monday: '周一',
		Tuesday: '周二',
		Wednesday: '周三',
		Thursday: '周四',
		Friday: '周五',
		Saturday: '周六',
		Sunday: '周日'
	};

	let activeDate = $state<string | null>(null);

	/**
	 * The chart is computed, not drawn by hand: bars for every day, five ruled
	 * gridlines, one label every few days. Weekends print in the spot colour
	 * with a baseline dot marker so a month reads without relying on colour alone.
	 */
	const chart = $derived.by(() => {
		const max = Math.max(1, ...days.map((day) => day.visit_count));
		const plotW = WIDTH - PAD.left - PAD.right;
		const plotH = HEIGHT - PAD.top - PAD.bottom;
		const slot = plotW / Math.max(1, days.length);
		const barW = Math.max(2, slot * 0.62);

		const bars = days.map((day, index) => {
			const height = (day.visit_count / max) * plotH;
			const weekdayLabel = WEEKDAY_ZH[day.day_of_week] ?? day.day_of_week;
			return {
				...day,
				weekdayLabel,
				slotX: PAD.left + index * slot,
				slotW: slot,
				x: PAD.left + index * slot + (slot - barW) / 2,
				y: PAD.top + plotH - height,
				w: barW,
				h: Math.max(day.visit_count > 0 ? 2 : 0, height),
				weekend: day.day_of_week === 'Saturday' || day.day_of_week === 'Sunday'
			};
		});

		const ticks = Array.from({ length: 5 }, (_, index) => ({
			value: Math.round((max / 4) * (4 - index)),
			y: PAD.top + (plotH / 4) * index
		}));

		// One date label every few days, and always the last one.
		const step = Math.max(1, Math.ceil(days.length / 6));
		const labels = bars
			.filter((_, index) => index % step === 0 || index === bars.length - 1)
			.map((bar) => ({ key: bar.date, x: bar.x + bar.w / 2, text: bar.date.slice(5) }));

		const total = days.reduce((sum, day) => sum + day.visit_count, 0);
		const peak = bars.reduce<(typeof bars)[number] | null>(
			(top, bar) => (top === null || bar.visit_count > top.visit_count ? bar : top),
			null
		);

		return {
			plotH,
			bars,
			ticks,
			labels,
			total,
			average: days.length ? Math.round(total / days.length) : 0,
			peak
		};
	});

	const activeBar = $derived(
		activeDate ? (chart.bars.find((bar) => bar.date === activeDate) ?? null) : null
	);
</script>

{#if days.length}
	{@const c = chart}
	<figure>
		<svg
			viewBox={`0 0 ${WIDTH} ${HEIGHT}`}
			class="h-auto w-full"
			role="img"
			aria-label={`近 ${days.length} 日每日访问量柱状图`}
			onmouseleave={() => (activeDate = null)}
		>
			<!-- Grid: ruled lines with the count set in the left margin. -->
			{#each c.ticks as tick (tick.y)}
				<line
					x1={PAD.left}
					x2={WIDTH - PAD.right}
					y1={tick.y}
					y2={tick.y}
					class="stroke-rule"
					stroke-width="1"
				/>
				<text
					x={PAD.left - 8}
					y={tick.y + 3.5}
					text-anchor="end"
					class="fill-ink-faint font-mono"
					font-size="11">{formatInt(tick.value)}</text
				>
			{/each}

			{#each c.bars as bar (bar.date)}
				{@const selected = activeDate === bar.date}
				<!-- Full-height interactive column so even short bars are easy to tap or focus. -->
				<g
					role="button"
					tabindex="0"
					aria-label={`${bar.date}（${bar.weekdayLabel}）：${formatInt(bar.visit_count)} 次`}
					aria-pressed={selected}
					class="cursor-pointer outline-none focus-visible:[&>rect.bar-fill]:stroke-[var(--ink)] focus-visible:[&>rect.bar-fill]:stroke-2"
					onmouseenter={() => (activeDate = bar.date)}
					onfocus={() => (activeDate = bar.date)}
					onblur={() => {
						if (activeDate === bar.date) activeDate = null;
					}}
					onclick={() => (activeDate = selected ? null : bar.date)}
					onkeydown={(event) => {
						if (event.key === 'Enter' || event.key === ' ') {
							event.preventDefault();
							activeDate = selected ? null : bar.date;
						}
					}}
				>
					<title>{bar.date}（{bar.weekdayLabel}）：{formatInt(bar.visit_count)} 次</title>
					<rect
						x={bar.slotX}
						y={PAD.top}
						width={bar.slotW}
						height={c.plotH}
						class={selected ? 'fill-accent/40' : 'fill-transparent'}
					/>
					<rect
						x={bar.x}
						y={bar.y}
						width={bar.w}
						height={bar.h}
						class="bar-fill {bar.weekend ? 'fill-spot' : 'fill-rule-strong'}"
					/>
					{#if bar.weekend}
						<circle
							cx={bar.x + bar.w / 2}
							cy={PAD.top + c.plotH + 6}
							r="2.2"
							class="fill-spot"
							aria-hidden="true"
						/>
					{/if}
				</g>
			{/each}

			<line
				x1={PAD.left}
				x2={WIDTH - PAD.right}
				y1={PAD.top + c.plotH}
				y2={PAD.top + c.plotH}
				class="stroke-rule-strong"
				stroke-width="1"
			/>

			{#each c.labels as label (label.key)}
				<text
					x={label.x}
					y={HEIGHT - 10}
					text-anchor="middle"
					class="fill-ink-faint font-mono"
					font-size="11">{label.text}</text
				>
			{/each}
		</svg>

		<figcaption
			class="border-rule text-ink-faint mt-1 flex flex-wrap items-baseline justify-between gap-x-6 gap-y-1 border-t pt-2 font-mono text-xs"
		>
			<p>墨色＝平日 · 朱砂与圆点＝周末</p>
			<p aria-live="polite">
				{#if activeBar}
					<span class="text-spot font-semibold">
						{activeBar.date}（{activeBar.weekdayLabel}）
					</span>
					<b class="text-ink font-semibold tabular-nums">{formatInt(activeBar.visit_count)}</b> 次
				{:else}
					日均 <b class="text-ink font-semibold tabular-nums">{formatInt(c.average)}</b> 次
					{#if c.peak}
						· 峰值 {c.peak.date.slice(5)}
						<b class="text-ink font-semibold tabular-nums">{formatInt(c.peak.visit_count)}</b> 次
					{/if}
				{/if}
			</p>
		</figcaption>
	</figure>
{:else}
	<p class="text-ink-faint text-sm">暂无访问记录{error ? `：${error}` : ''}。</p>
{/if}
