<template>
  <svg
    :class="{ growing: active }"
    shape-rendering="crispEdges"
    :viewBox="`0 0 ${WIDTH} ${HEIGHT}`"
    xmlns="http://www.w3.org/2000/svg"
  >
    <!-- 植物，倒數中會左右搖擺 -->
    <!-- key 綁定階段，換階段時重新播放長大的動畫 -->
    <g :key="stage" class="plant">
      <rect
        v-for="pixel in plantPixels"
        :key="pixel.key"
        :fill="pixel.color"
        height="1"
        width="1"
        :x="pixel.x"
        :y="pixel.y"
      />
    </g>

    <!-- 花盆，固定不動 -->
    <g>
      <rect
        v-for="pixel in potPixels"
        :key="pixel.key"
        :fill="pixel.color"
        height="1"
        width="1"
        :x="pixel.x"
        :y="pixel.y"
      />
    </g>
  </svg>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  // 倒數進度，0 = 剛開始，1 = 結束
  progress: Number,
  // 是否倒數中
  active: Boolean,
  // 是否休息時間，休息時直接顯示成熟的番茄
  isBreak: Boolean,
})

const WIDTH = 16
const HEIGHT = 20

// 每個字元代表的顏色，. 代表透明
const PALETTE = {
  k: '#E8C07D', // 種子
  g: '#66BB6A', // 葉子
  G: '#2E7D32', // 莖、深色葉子
  y: '#FFEB3B', // 花瓣
  o: '#FF9800', // 花心
  l: '#9CCC65', // 未成熟的番茄
  r: '#E53935', // 成熟的番茄
  R: '#B71C1C', // 番茄陰影
  w: '#FFCDD2', // 番茄反光
  s: '#4E342E', // 土
  b: '#A1572E', // 花盆
  B: '#6D3A1E', // 花盆深色
}

// 花盆，佔第 14 ~ 19 列
const POT = [
  '...ssssssssss...',
  '..BBBBBBBBBBBB..',
  '...bbbbbbbbbb...',
  '...bbbbbbbbbb...',
  '....bbbbbbbb....',
  '....BBBBBBBB....',
]

// 植物各階段，佔第 0 ~ 13 列
const EMPTY = Array.from({ length: 14 }, () => '.'.repeat(WIDTH))

const SEED = [...EMPTY.slice(0, 13), '.......kk.......']

const SPROUT = [
  ...EMPTY.slice(0, 10),
  '.....gg..gg.....',
  '......gGGg......',
  '.......GG.......',
  '.......GG.......',
]

const YOUNG = [
  ...EMPTY.slice(0, 6),
  '......gg.gg.....',
  '.......gGg......',
  '..gg...GG...gg..',
  '.gggg..GG..gggg.',
  '..ggGG.GG.GGgg..',
  '......GGGG......',
  '.......GG.......',
  '.......GG.......',
]

const GROWN = [
  '......gggg......',
  '.....gggggg.....',
  '......gGGg......',
  '..ggg..GG..ggg..',
  '.ggggg.GG.ggggg.',
  '..gggGGGGGGggg..',
  '.......GG.......',
  '...gg..GG..gg...',
  '..gggg.GG.gggg..',
  '...ggGGGGGGgg...',
  '.......GG.......',
  '.......GG.......',
  '.......GG.......',
  '.......GG.......',
]

// 掛在植物上的花或果實，4x4
const FLOWER = ['....', '.y..', 'yoy.', '.y..']
const GREEN_FRUIT = ['..G.', '.lll', '.lll', '....']
const RIPE_FRUIT = ['.GG.', 'rwrr', 'rrrR', '.RR.']

// 花和果實的位置 [x, y]
const FRUIT_SPOTS = [
  [2, 10],
  [10, 10],
  [10, 6],
]

// 把花或果實疊到植物上
const withFruit = (base, fruit) => {
  const rows = base.map((row) => row.split(''))
  for (const [fx, fy] of FRUIT_SPOTS) {
    for (const [dy, line] of fruit.entries()) {
      for (const [dx, char] of line.split('').entries()) {
        if (char !== '.') rows[fy + dy][fx + dx] = char
      }
    }
  }
  return rows.map((row) => row.join(''))
}

// 依照順序排列的成長階段，以及進入該階段的進度門檻
const STAGES = [
  { from: 0, art: SEED },
  { from: 0.1, art: SPROUT },
  { from: 0.25, art: YOUNG },
  { from: 0.45, art: GROWN },
  { from: 0.6, art: withFruit(GROWN, FLOWER) },
  { from: 0.75, art: withFruit(GROWN, GREEN_FRUIT) },
  { from: 0.9, art: withFruit(GROWN, RIPE_FRUIT) },
]

// 目前階段的索引
const stage = computed(() => {
  if (props.isBreak) return STAGES.length - 1
  const progress = props.progress ?? 0
  return STAGES.findLastIndex((s) => progress >= s.from)
})

// 把文字圖轉成要畫的像素
const toPixels = (rows, offsetY) => {
  const pixels = []
  for (const [y, row] of rows.entries()) {
    for (const [x, char] of row.split('').entries()) {
      if (char === '.') continue
      pixels.push({ key: `${x}-${y}`, x, y: y + offsetY, color: PALETTE[char] })
    }
  }
  return pixels
}

const plantPixels = computed(() => toPixels(STAGES[stage.value].art, 0))
const potPixels = toPixels(POT, 14)
</script>

<style scoped>
svg {
  width: 160px;
  height: 200px;
  image-rendering: pixelated;
}

.plant {
  transform-box: fill-box;
  transform-origin: center bottom;
  animation: grow 0.4s steps(4);
}

/* 倒數中左右搖擺，用 steps 做出像素風的一格一格感 */
.growing .plant {
  animation:
    grow 0.4s steps(4),
    sway 2s steps(1) 0.4s infinite;
}

@keyframes grow {
  from {
    transform: scale(0.6);
  }
  to {
    transform: scale(1);
  }
}

@keyframes sway {
  0% {
    transform: skewX(0deg);
  }
  25% {
    transform: skewX(-6deg);
  }
  50% {
    transform: skewX(0deg);
  }
  75% {
    transform: skewX(6deg);
  }
}
</style>
