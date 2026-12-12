<script lang="ts">
  import type { Temporal } from '@js-temporal/polyfill';
  import { range, shuffler } from 'd3-array';
  import { randomLcg } from 'd3-random';
  import { MediaQuery } from 'svelte/reactivity';

  let { from, total, shuffle, today }: {
    from: Temporal.PlainDate; total: number; shuffle: boolean; today: string;
  } = $props();

  const mobile = new MediaQuery('(max-width: 600px)');
  let columns = $derived(mobile.current ? 26 : 52);
  let days = $derived(shuffle ? shuffler(randomLcg(42))(range(total)) : range(total));
  let selected = $state<number | null>(null);
  let selectedCell = $derived(selected === null ? -1 : days.indexOf(selected));

  let paths = $derived.by(() => { // Generate three SVG path strings for the three layers of the grid
    const paths = ['', '', '']; // 0 = past, 1 = today, 2 = future
    const todayIndex = from.until(today).days;

    days.forEach((day, i) => {
      const x = (i % columns) * 10 + 1, y = Math.floor(i / columns) * 10 + 1;
      const layer = day < todayIndex ? 0 : day === todayIndex ? 1 : 2;

      paths[layer] += `M${x} ${y}h8v8h-8z`;
    });

    return paths;
  });

  function inspect(event: PointerEvent & { currentTarget: SVGSVGElement }) {
    const rect = event.currentTarget.getBoundingClientRect();
    const size = rect.width / columns;
    const x = Math.floor((event.clientX - rect.left) / size), y = Math.floor((event.clientY - rect.top) / size);

    selected = x >= 0 && x < columns && y >= 0 ? days[y * columns + x] ?? null : null;
  }
</script>

<p class="readout">
  {selected === null ? '\u00a0' : from.add({ days: selected }).toLocaleString()}
</p>

<svg class="day-grid" viewBox={`0 0 ${columns * 10} ${Math.ceil(total / columns) * 10}`}
  role="img" aria-label="Calendar visualization"
  onpointermove={e => { if (e.pointerType === 'mouse') inspect(e); }}
  onpointerdown={inspect}>
  <path d={paths[0]} fill="currentColor" opacity=".75" />
  <path d={paths[1]} fill="#e58b39" class="today" />
  <path d={paths[2]} fill="none" stroke="currentColor" stroke-width=".6" opacity=".25" />

  {#if selectedCell !== -1}
    <rect x={selectedCell % columns * 10 + 1} y={Math.floor(selectedCell / columns) * 10 + 1}
      width="8" height="8" fill="none" stroke="currentColor" stroke-width="1.2" pointer-events="none" />
  {/if}
</svg>
