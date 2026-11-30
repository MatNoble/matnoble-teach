---
layout: doc
title: 高等数学(A)I (2026秋季)
breadcrumb: 高等数学(A)I (2026秋季)
description: 理工科核心基础必修课《高等数学(A)I》（2026秋季学期）教学大纲、章节课件与授课讲义。涵盖函数与极限、一元函数导数与微分、微分中值定理与导数应用、不定积分与定积分及其应用。
keywords: 高等数学I, 高等数学AI, 微积分, 函数与极限, 初等函数, 数列极限, 函数极限, 无穷小与无穷大, 极限存在准则, 两个重要极限, 无穷小比较, 函数连续性, 导数与微分, 微分中值定理, 不定积分, 换元积分法, 分部积分法, 有理函数积分, 定积分, 高数课件, 课件下载, MatNoble
prev: false
next: false
---

<script setup>
import { computed, ref } from 'vue'

const CDN_BASE = '/pdf/calculus/2026_fall'

const chapters = [
  {
    id: 'ch1',
    num: '01',
    shortLabel: '第 1 章',
    title: '第 1 章：函数与极限',
    lectures: [
      { chap: '1.0', title: '初等函数', href: CDN_BASE + '/1-0_elementary_functions.pdf' },
      { chap: '1.1', title: '数列极限', href: CDN_BASE + '/1-1_sequence_limits.pdf' },
      { chap: '1.2', title: '函数极限', href: CDN_BASE + '/1-2_function_limits.pdf' },
      { chap: '1.3', title: '无穷小与无穷大', href: CDN_BASE + '/1-3_infinitesimal_infinity.pdf' },
      { chap: '1.4', title: '极限存在准则', href: CDN_BASE + '/1-4_limit_criteria.pdf' },
      { chap: '1.5', title: '两个重要极限', href: CDN_BASE + '/1-5_important_limits.pdf' },
      { chap: '1.6', title: '无穷小的比较', href: CDN_BASE + '/1-6_infinitesimal_comparison.pdf' },
      { chap: '1.7', title: '函数的连续性与间断点', href: CDN_BASE + '/1-7_continuity.pdf' }
    ]
  },
  {
    id: 'ch2',
    num: '02',
    shortLabel: '第 2 章',
    title: '第 2 章：导数与微分',
    lectures: [
      { chap: '2.1', title: '导数的概念与函数的微分', href: CDN_BASE + '/2-1_derivative_and_differential.pdf' },
      { chap: '2.2', title: '导数的求导法则与求导技巧', href: CDN_BASE + '/2-2_differentiation_rules.pdf' },
      { chap: '2.3', title: '非显式函数求导：隐函数与参数方程', href: CDN_BASE + '/2-3_implicit_and_parametric.pdf' },
      { chap: '2.4', title: '高阶导数与全章总结', href: CDN_BASE + '/2-4_higher_derivatives_and_summary.pdf' }
    ]
  },
  {
    id: 'ch3',
    num: '03',
    shortLabel: '第 3 章',
    title: '第 3 章：微分中值定理与导数的应用',
    lectures: [
      { chap: '3.1', title: '微分中值定理', href: CDN_BASE + '/3-1_mean_value_theorem.pdf' },
      { chap: '3.2', title: '洛必达法则', href: CDN_BASE + '/3-2_lhopital.pdf' },
      { chap: '3.3', title: '泰勒公式与近似计算', href: CDN_BASE + '/3-3_taylor.pdf' },
      { chap: '3.4', title: '函数的单调性与曲线的凹凸性', href: CDN_BASE + '/3-4_monotonicity_concavity.pdf' },
      { chap: '3.5', title: '函数的极值与最大最小值', href: CDN_BASE + '/3-5_extrema.pdf' },
      { chap: '3.6', title: '函数图形的描绘', href: CDN_BASE + '/3-6_curve_sketching.pdf' },
      { chap: '3.7', title: '曲率', href: CDN_BASE + '/3-7_curvature.pdf' }
    ]
  },
  {
    id: 'ch4',
    num: '04',
    shortLabel: '第 4 章',
    title: '第 4 章：不定积分',
    lectures: [
      { chap: '4.1', title: '不定积分的概念与性质', href: CDN_BASE + '/4-1_indefinite_integral.pdf' },
      { chap: '4.2', title: '换元积分法', href: CDN_BASE + '/4-2_substitution.pdf' },
      { chap: '4.3', title: '分部积分法', href: CDN_BASE + '/4-3_integration_by_parts.pdf' },
      { chap: '4.4', title: '有理函数的积分', href: CDN_BASE + '/4-4_rational_functions.pdf' }
    ]
  },
  {
    id: 'ch5',
    num: '05',
    shortLabel: '第 5 章',
    title: '第 5 章：定积分及其应用',
    lectures: [
      { chap: '5.1', title: '定积分的概念与性质', href: CDN_BASE + '/5-1_definite_integral.pdf' },
      { chap: '5.2', title: '微积分基本公式（牛顿-莱布尼茨公式）', href: CDN_BASE + '/5-2_fundamental_theorem.pdf' },
      { chap: '5.3', title: '定积分的换元法与分部积分法', href: CDN_BASE + '/5-3_definite_integration_techniques.pdf' },
      { chap: '5.4', title: '反常积分及其敛散性判定', href: CDN_BASE + '/5-4_improper_integrals.pdf' },
      { chap: '5.5', title: '定积分的应用（面积、体积与弧长）', href: CDN_BASE + '/5-5_geometric_applications.pdf' }
    ]
  }
]

const activeChapter = ref('all')
const searchQuery = ref('')

const totalLectures = computed(() =>
  chapters.reduce((sum, ch) => sum + ch.lectures.length, 0)
)

const publishedLectures = computed(() =>
  chapters.reduce(
    (sum, ch) => sum + ch.lectures.filter((item) => Boolean(item.href)).length,
    0
  )
)

const filteredChapters = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  return chapters
    .filter((ch) => activeChapter.value === 'all' || ch.id === activeChapter.value)
    .map((ch) => {
      if (!q) return ch
      const matched = ch.lectures.filter(
        (lec) =>
          lec.title.toLowerCase().includes(q) ||
          lec.chap.toLowerCase().includes(q)
      )
      return { ...ch, lectures: matched }
    })
    .filter((ch) => ch.lectures.length > 0)
})

function resetFilters() {
  activeChapter.value = 'all'
  searchQuery.value = ''
}
</script>

# 高等数学(A)I <span class="subtitle">2026 秋季学期</span>

《高等数学(A)I》是理工科各专业核心基础必修课，内容涵盖函数与极限、一元函数导数与微分、微分中值定理与导数应用、不定积分与定积分及其应用。本页面提供 2026 秋季学期授课课件下载，随教学进度逐步开放更新。

<div class="course-meta-bar" aria-label="课程概览">
  <span class="meta-chip">
    <svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M12 2 2 7l10 5 10-5-10-5Z" />
      <path d="m2 17 10 5 10-5" />
      <path d="m2 12 10 5 10-5" />
    </svg>
    <span>{{ chapters.length }} 个知识模块</span>
  </span>
  <span class="meta-chip">
    <svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2Z" />
      <polyline points="14 2 14 8 20 8" />
    </svg>
    <span>{{ totalLectures }} 讲授课课件</span>
  </span>
  <span class="meta-chip meta-chip-accent">
    <svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14" />
      <polyline points="22 4 12 14.01 9 11.01" />
    </svg>
    <span>已开放 {{ publishedLectures }} / {{ totalLectures }} 讲</span>
  </span>
</div>

<p class="mobile-desktop-hint">建议使用电脑桌面端访问，以获得更佳的课件浏览与下载体验。</p>

## 章节大纲与课件下载 {.syllabus-heading}

<div class="syllabus-toolbar" role="region" aria-label="章节筛选与搜索">
  <div class="chapter-pills" role="tablist" aria-label="按章节筛选">
    <button
      type="button"
      class="filter-pill"
      :class="{ active: activeChapter === 'all' }"
      :aria-pressed="activeChapter === 'all'"
      @click="activeChapter = 'all'"
    >
      全部
    </button>
    <button
      v-for="ch in chapters"
      :key="ch.id"
      type="button"
      class="filter-pill"
      :class="{ active: activeChapter === ch.id }"
      :aria-pressed="activeChapter === ch.id"
      @click="activeChapter = ch.id"
    >
      {{ ch.shortLabel }}
    </button>
  </div>

  <div class="search-box">
    <svg class="search-icon" viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <circle cx="11" cy="11" r="8" />
      <path d="m21 21-4.3-4.3" />
    </svg>
    <input
      v-model="searchQuery"
      type="search"
      class="search-input"
      placeholder="筛选章节或知识点…"
      aria-label="筛选章节或知识点"
    />
    <button
      v-if="searchQuery"
      type="button"
      class="search-clear"
      aria-label="清除搜索"
      @click="searchQuery = ''"
    >
      <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M18 6 6 18" />
        <path d="m6 6 12 12" />
      </svg>
    </button>
  </div>
</div>

<div v-if="filteredChapters.length === 0" class="empty-state">
  <p>未找到与“{{ searchQuery }}”匹配的课件章节。</p>
  <button type="button" class="reset-btn" @click="resetFilters">重置筛选</button>
</div>

<section
  v-for="ch in filteredChapters"
  :key="ch.id"
  class="chapter-card"
  :aria-labelledby="ch.id + '-heading'"
>
  <div class="chapter-header">
    <div class="chapter-heading-wrap">
      <span class="chapter-index" aria-hidden="true">{{ ch.num }}</span>
      <h3 :id="ch.id + '-heading'" class="chapter-title">{{ ch.title }}</h3>
    </div>
    <span class="chapter-count">{{ ch.lectures.length }} 讲</span>
  </div>

  <ul class="lecture-list">
    <li v-for="lec in ch.lectures" :key="lec.chap" class="lecture-row">
      <div class="lecture-info">
        <span class="lecture-num">{{ lec.chap }}</span>
        <span class="lecture-title">{{ lec.title }}</span>
      </div>
      <div class="lecture-action">
        <a
          v-if="lec.href"
          :href="lec.href"
          target="_blank"
          rel="noopener"
          class="btn-pdf"
          :aria-label="`打开 ${lec.chap} ${lec.title} PDF 课件`"
        >
          <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2Z" />
            <polyline points="14 2 14 8 20 8" />
            <path d="M12 18v-6" />
            <path d="m9 15 3 3 3-3" />
          </svg>
          <span>PDF</span>
        </a>
        <span v-else class="btn-locked">
          <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <rect width="18" height="11" x="3" y="11" rx="2" ry="2" />
            <path d="M7 11V7a5 5 0 0 1 10 0v4" />
          </svg>
          <span>待更新</span>
        </span>
      </div>
    </li>
  </ul>
</section>


<style scoped>
/* 局部语义化变量：确保浅色与深色模式均满足 WCAG AA 对比度 */
.course-meta-bar,
.syllabus-toolbar,
.chapter-card,
.empty-state {
  --cm-accent: #0284c7;
  --cm-accent-soft: rgba(2, 132, 199, 0.08);
  --cm-accent-border: rgba(2, 132, 199, 0.24);
  --cm-surface: var(--vp-c-bg-soft);
  --cm-surface-hover: rgba(2, 132, 199, 0.035);
  --cm-border: rgba(15, 23, 42, 0.08);
  --cm-border-subtle: rgba(15, 23, 42, 0.055);
}

.dark .course-meta-bar,
.dark .syllabus-toolbar,
.dark .chapter-card,
.dark .empty-state {
  --cm-accent: #38bdf8;
  --cm-accent-soft: rgba(56, 189, 248, 0.11);
  --cm-accent-border: rgba(56, 189, 248, 0.28);
  --cm-surface: rgba(22, 27, 34, 0.65);
  --cm-surface-hover: rgba(56, 189, 248, 0.05);
  --cm-border: rgba(255, 255, 255, 0.08);
  --cm-border-subtle: rgba(255, 255, 255, 0.05);
}

/* 课程概览指标条 */
.course-meta-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 18px 0 8px;
}

.syllabus-heading {
  margin-top: 28px !important;
  padding-top: 22px !important;
}

.meta-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  font-size: 0.84rem;
  font-weight: 500;
  color: var(--mn-text-soft);
  background: var(--cm-surface);
  border: 1px solid var(--cm-border);
  border-radius: 999px;
  line-height: 1.4;
}

.meta-chip-accent {
  color: var(--cm-accent);
  background: var(--cm-accent-soft);
  border-color: var(--cm-accent-border);
}

/* 筛选工具栏 */
.syllabus-toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin: 20px 0 24px;
}

.chapter-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.filter-pill {
  padding: 6px 13px;
  font-size: 0.84rem;
  font-weight: 500;
  color: var(--mn-text-soft);
  background: var(--cm-surface);
  border: 1px solid var(--cm-border);
  border-radius: 999px;
  cursor: pointer;
  touch-action: manipulation;
  transition: background-color 150ms ease, color 150ms ease, border-color 150ms ease;
}

.filter-pill:hover {
  color: var(--mn-text);
  border-color: var(--cm-accent-border);
}

.filter-pill.active {
  color: var(--cm-accent);
  background: var(--cm-accent-soft);
  border-color: var(--cm-accent-border);
  font-weight: 600;
}

.filter-pill:focus-visible,
.search-clear:focus-visible,
.reset-btn:focus-visible,
.btn-pdf:focus-visible {
  outline: 2px solid var(--cm-accent);
  outline-offset: 2px;
}

/* 轻量搜索框 */
.search-box {
  position: relative;
  display: flex;
  align-items: center;
  min-width: 220px;
  flex: 0 1 260px;
}

.search-icon {
  position: absolute;
  left: 11px;
  color: var(--mn-text-muted);
  pointer-events: none;
}

.search-input {
  width: 100%;
  height: 36px;
  padding: 0 30px 0 33px;
  font-size: 0.86rem;
  color: var(--mn-text);
  background: var(--cm-surface);
  border: 1px solid var(--cm-border);
  border-radius: 10px;
  transition: border-color 150ms ease, box-shadow 150ms ease;
}

.search-input::placeholder {
  color: var(--mn-text-muted);
}

.search-input:focus {
  outline: none;
  border-color: var(--cm-accent);
  box-shadow: 0 0 0 3px var(--cm-accent-soft);
}

.search-input::-webkit-search-cancel-button {
  display: none;
}

.search-clear {
  position: absolute;
  right: 6px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  color: var(--mn-text-muted);
  background: transparent;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.search-clear:hover {
  color: var(--mn-text);
  background: var(--cm-border-subtle);
}

/* 章节卡片容器 */
.chapter-card {
  margin: 0 0 22px;
  background: var(--cm-surface);
  border: 1px solid var(--cm-border);
  border-radius: 14px;
  overflow: hidden;
}

.chapter-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 14px 20px;
  border-bottom: 1px solid var(--cm-border);
  background: rgba(15, 23, 42, 0.015);
}

.dark .chapter-header {
  background: rgba(255, 255, 255, 0.015);
}

.chapter-heading-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.chapter-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 28px;
  height: 24px;
  padding: 0 6px;
  font-family: var(--vp-font-family-mono);
  font-size: 0.76rem;
  font-weight: 700;
  color: var(--cm-accent);
  background: var(--cm-accent-soft);
  border-radius: 6px;
  flex-shrink: 0;
}

.chapter-title {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-size: 1.02rem !important;
  font-weight: 650 !important;
  line-height: 1.4 !important;
  color: var(--mn-text);
}

.chapter-count {
  font-size: 0.78rem;
  font-weight: 500;
  color: var(--mn-text-muted);
  white-space: nowrap;
  flex-shrink: 0;
}

/* 讲次列表 */
.lecture-list {
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

.lecture-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: 50px;
  padding: 11px 20px;
  margin: 0 !important;
  border-bottom: 1px solid var(--cm-border-subtle);
  transition: background-color 150ms ease;
}

.lecture-row:last-child {
  border-bottom: none;
}

.lecture-row:hover {
  background: var(--cm-surface-hover);
}

.lecture-info {
  display: flex;
  align-items: baseline;
  gap: 14px;
  min-width: 0;
}

.lecture-num {
  font-family: var(--vp-font-family-mono);
  font-size: 0.86rem;
  font-weight: 600;
  color: var(--cm-accent);
  min-width: 2.3rem;
  flex-shrink: 0;
}

.lecture-title {
  font-size: 0.95rem;
  font-weight: 450;
  line-height: 1.5;
  color: var(--mn-text);
}

.lecture-action {
  flex-shrink: 0;
}

/* 克制的 PDF 操作按钮 */
.btn-pdf {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  min-height: 34px;
  padding: 0 13px;
  font-size: 0.82rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  color: var(--cm-accent) !important;
  background: var(--cm-accent-soft);
  border: 1px solid var(--cm-accent-border);
  border-radius: 8px;
  text-decoration: none !important;
  touch-action: manipulation;
  transition: background-color 150ms ease, color 150ms ease, border-color 150ms ease;
}

.btn-pdf:hover {
  background: var(--cm-accent);
  color: #ffffff !important;
  border-color: var(--cm-accent);
}

.dark .btn-pdf:hover {
  color: #0e1117 !important;
}

.btn-locked {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  min-height: 32px;
  padding: 0 11px;
  font-size: 0.8rem;
  font-weight: 500;
  color: var(--mn-text-muted);
  border: 1px dashed var(--cm-border);
  border-radius: 8px;
}

/* 空状态 */
.empty-state {
  text-align: center;
  padding: 36px 20px;
  background: var(--cm-surface);
  border: 1px solid var(--cm-border);
  border-radius: 14px;
  color: var(--mn-text-soft);
}

.empty-state p {
  margin: 0 0 14px;
  font-size: 0.94rem;
}

.reset-btn {
  padding: 6px 16px;
  font-size: 0.84rem;
  font-weight: 600;
  color: var(--cm-accent);
  background: var(--cm-accent-soft);
  border: 1px solid var(--cm-accent-border);
  border-radius: 8px;
  cursor: pointer;
}

@media (max-width: 640px) {
  .syllabus-toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .search-box {
    flex: 1 1 auto;
    min-width: 0;
  }

  .chapter-header {
    padding: 12px 16px;
  }

  .lecture-row {
    padding: 10px 16px;
    gap: 12px;
  }

  .lecture-info {
    gap: 10px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .filter-pill,
  .search-input,
  .lecture-row,
  .btn-pdf {
    transition: none;
  }
}
</style>
