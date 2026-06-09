## Critical Performance Issues

### 1. **Inefficient DOM Manipulation with innerHTML**
The `render()` function rebuilds **entire sections** of the DOM every time any state changes. The `buildGanttRows()`, `buildMonthHeaders()`, `buildListView()`, and `buildBoardView()` functions generate large HTML strings that completely replace the DOM.

- **Line 516-524**: All view content is regenerated via `innerHTML` assignment
- **Impact**: Causes unnecessary reflows, repaints, and loses DOM state (scroll position, focus)

### 2. **Unbounded Gantt Row Rendering**
The `buildGanttRows()` function renders **every visible task** regardless of viewport.

- **Line 282-325**: No virtual scrolling; all rows rendered even if off-screen
- **Lines 287-289**: Week background lines rendered for all 56 days
- **Impact**: Performance degrades linearly with task count; with 100+ tasks, rendering becomes slow

### 3. **String Concatenation in Loops**
Heavy use of `+=` for HTML string building, especially in nested loops:

- **Lines 267-277** (month/week headers): Loop concatenation
- **Lines 291-322** (Gantt rows): Loop concatenation for each task
- **Lines 398-407** (board view tasks): Loop concatenation
- **Impact**: Creates intermediate strings, increasing memory churn

### 4. **Search/Filter Re-renders Everything**
Every keystroke or filter change re-renders the entire view:

- **Lines 451-458**: `setSearch()` and `setStatusFilter()` call `render()`
- **Line 181**: `oninput` handler on search box triggers immediate render
- **Impact**: Sluggish search experience with lag on each keystroke

### 5. **Dependency Lookup is O(n)**
Finding dependencies requires linear searches through the TASKS array:

- **Line 329**: `task.deps.map()` with nested `TASKS.find()` for each dependency
- **Impact**: Scales poorly; O(n²) for tasks with many dependencies

### 6. **No CSS `will-change` or `contain`**
Complex layouts with gradients and shadows recalculate on every render:

- **Lines 32, 45, 46, 47**: Multiple `linear-gradient()` backgrounds
- **Lines 97, 104-106**: Transitions on hover; no `will-change` hints
- **Impact**: Wasted paint operations

### 7. **Large Inline CSS in Generated HTML**
Every generated element includes inline styles that must be parsed:

- **Lines 286-302**: Repeated inline style strings in loop
- **Impact**: Larger HTML output; slower parsing

### 8. **No Event Delegation**
Individual click handlers on sidebar items instead of delegated events:

- **Lines 528-530**: Attaches separate listener to each `.sb-item`
- **Impact**: More memory, slower initial render

## Recommendations

1. **Implement virtual scrolling** for Gantt rows
2. **Use event delegation** for button clicks
3. **Debounce search input** (add 150-300ms delay)
4. **Use a Map for task lookup** instead of repeated `find()` calls
5. **Replace innerHTML with DOM APIs** (createElement, appendChild) for dynamic content
6. **Precompute month/week headers** once during initialization
7. **Add `contain: layout`** CSS to reduce reflow scope
8. **Memoize `getVisibleTasks()`** to avoid recalculation

The code is a static HTML prototype, so optimizations would require JavaScript refactoring rather than HTML changes.
