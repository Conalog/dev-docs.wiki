> svelte: 5.19.7, echarts: 5.6.0

# 개요

svelte에서 echart를 쓸때, 기본적인 bind 및 필수로 쓰이는 리사이즈 이벤트, 옵션을 반응형으로 업데이트 하는 컴포넌트만들어 사용하는 방법. 
이벤트가 많은 차트는 따로 고민해야 하나, 보여주기만 하는 차트는 가볍게 가져다 쓸 수 있음.

# 코드

`today-energy-chart.svelte`

```svelte
<script>
import Echart from '$components/echart.svelte';

let { max = 1, current = 0 } = $props();

const baseOption = {
  series: [
    {
      type: 'gauge',
      startAngle: 180,
      endAngle: 0,
      min: 0,
      max,
      title: { offsetCenter: [0, '-10%'], fontSize: 16, show: false },
      detail: { fontSize: 24, offsetCenter: [0, '-10%'], color: 'inherit', formatter: (v) => v.toLocaleString() },
    },
  ],
};
let updateOption = $derived({
  series: [{ data: [{ value }] }],
});
</script>

<div>
  <header>오늘 발전량 kWh</header>
  <Echart {baseOption} {updateOption} class="h-32" />
</div>
```

`echart.svelte`

```svelte
<script>
import * as echarts from 'echarts';
import { onMount } from 'svelte';
import { twMerge } from 'tailwind-merge';

let { baseOption, updateOption, class: className } = $props();

let chartElement;
let chart;

const resizeHandler = () => {
  if (!chart || chart.isDisposed()) return;
  chart?.resize();
};

onMount(() => {
  if (!chartElement) return;
  chart = echarts.init(chartElement);
  chart.setOption(baseOption || {});

  window?.addEventListener('resize', resizeHandler);

  return () => {
    chart?.dispose();
    window?.removeEventListener('resize', () => resizeHandler);
  };
});

$effect(() => {
  if (!chart || !updateOption) return;
  chart.setOption(updateOption, { lazyUpdate: true });
});
</script>

<div bind:this={chartElement} class={twMerge("h-20", className)} ></div>
```