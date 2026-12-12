<script lang="ts">
  import { App, View, Page, List, ListInput, Block, Button } from 'framework7-svelte';
  import { Temporal } from '@js-temporal/polyfill';
  import { z } from 'zod';
  import DayGrid from './DayGrid.svelte';

  let today = $state(Temporal.Now.plainDateISO().toString());

  $effect(() => {
    const midnight = new Date();
    midnight.setHours(24, 0, 0, 0);

    const timer = setTimeout(() => today = Temporal.Now.plainDateISO().toString(), +midnight - Date.now());
    return () => clearTimeout(timer);
  });

  const date = z.iso.date().transform(value => Temporal.PlainDate.from(value));
  const schema = z.object({ from: date, to: date })
    .transform(s => ({ ...s, total: s.from.until(s.to).days }))
    .refine(s => s.total > 0 && Temporal.PlainDate.compare(s.to, s.from.add({ years: 100 })) <= 0);

  let hash = $state(location.hash);
  let params = $derived(Object.fromEntries(new URLSearchParams(hash.slice(1))));
  let settings = $derived(schema.safeParse(params).data);
  let title = $derived(params.title || 'Daymap');
  let shuffle = $derived(params.shuffle !== 'false');

  function submit(event: SubmitEvent & { currentTarget: HTMLFormElement }) {
    event.preventDefault();
    location.hash = new URLSearchParams(
      Array.from(new FormData(event.currentTarget), ([k, v]) => [k, String(v)])
    ).toString();
  }
</script>

<svelte:head><title>{title}</title></svelte:head>
<svelte:window onhashchange={() => hash = location.hash} />

<App name="Daymap" theme="auto" darkMode="auto">
  <View main router={false}>
    <Page>
      <main>
        <h1>{title}</h1>

        {#if settings}
          {@const { from, to, total } = settings}
          {@const elapsed = Math.max(0, Math.min(total, from.until(today).days))}

          {#if params.description}<p class="description">{params.description}</p>{/if}
          <p>{from.toLocaleString()} – {to.toLocaleString()}</p>

          <div class="progress">
            <span>{elapsed.toLocaleString()} / {total.toLocaleString()} days · {(100 * elapsed / total).toFixed(2)}%</span>
            <label class="shuffle">
              <span class="checkbox">
                <input type="checkbox" checked={shuffle}
                  onchange={() => location.hash = new URLSearchParams({ ...params, shuffle: String(!shuffle) }).toString()} />
                <i class="icon-checkbox"></i>
              </span>
              Shuffle
            </label>
          </div>

          {#key `${from}/${to}`}
            <DayGrid {from} {total} {shuffle} {today} />
          {/key}
        {:else}
          <form onsubmit={submit}>
            {#if params.from && params.to}
              <p>Choose a valid date range of up to 100 years.</p>
            {/if}

            <List strong inset dividers>
              <ListInput label="From" name="from" type="date" value={params.from ?? ''} required />
              <ListInput label="To" name="to" type="date" value={params.to ?? ''} required />
              <ListInput label="Title (optional)" name="title" type="text" value={params.title ?? ''} />
              <ListInput label="Description (optional)" name="description" type="textarea" value={params.description ?? ''} />
            </List>
            <Block><Button fill large type="submit">Show grid</Button></Block>
          </form>
        {/if}
      </main>
    </Page>
  </View>
</App>
