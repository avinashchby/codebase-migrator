# Vue Options API to Composition API Migration Reference

## Why Migrate

Composition API (Vue 3) enables better TypeScript support, logic extraction into composables (replacing mixins), and colocating related logic that Options API spreads across `data`, `computed`, `methods`, and `watch` blocks. Components with complex logic become easier to read when related code is grouped together.

## Coexistence

Vue 3 supports both APIs in the same project. Components using Options API continue to work alongside Composition API components. Migrate one component at a time with no interop issues.

## Translation Table

### Component Definition

```vue
<!-- Before: Options API -->
<script>
export default {
  props: { title: String },
  data() {
    return { count: 0, name: '' };
  },
  computed: {
    doubled() { return this.count * 2; },
  },
  methods: {
    increment() { this.count++; },
  },
  watch: {
    count(newVal) { console.log('count changed:', newVal); },
  },
  mounted() { console.log('mounted'); },
};
</script>

<!-- After: Composition API with <script setup> -->
<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue';

const props = defineProps<{ title: string }>();
const count = ref(0);
const name = ref('');
const doubled = computed(() => count.value * 2);

function increment() { count.value++; }

watch(count, (newVal) => { console.log('count changed:', newVal); });

onMounted(() => { console.log('mounted'); });
</script>
```

### Full API Mapping

| Options API | Composition API |
|-------------|----------------|
| `data() { return { x: 1 } }` | `const x = ref(1)` (primitives) or `const state = reactive({ x: 1 })` (objects) |
| `computed: { y() { return this.x * 2 } }` | `const y = computed(() => x.value * 2)` |
| `methods: { doThing() { ... } }` | `function doThing() { ... }` (plain function) |
| `watch: { x(newVal, oldVal) { ... } }` | `watch(x, (newVal, oldVal) => { ... })` |
| `watch: { 'obj.deep.prop'(v) {} }` | `watch(() => obj.deep.prop, (v) => {})` |
| `props: { msg: String }` | `defineProps<{ msg: string }>()` |
| `emits: ['update']` | `defineEmits<{ update: [value: string] }>()` |
| `this.$emit('update', val)` | `const emit = defineEmits(...); emit('update', val)` |
| `this.$refs.input` | `const input = ref<HTMLInputElement \| null>(null)` + `ref="input"` in template |
| `this.$nextTick()` | `import { nextTick } from 'vue'; await nextTick()` |
| `provide: { key: 'value' }` | `provide('key', 'value')` |
| `inject: ['key']` | `const key = inject('key')` |
| `mixins: [myMixin]` | Extract to composable: `const { x, y } = useMyLogic()` |

### Lifecycle Hooks

| Options API | Composition API |
|-------------|----------------|
| `beforeCreate` | Not needed (`<script setup>` runs at this time) |
| `created` | Not needed (`<script setup>` runs at this time) |
| `beforeMount` | `onBeforeMount(() => { ... })` |
| `mounted` | `onMounted(() => { ... })` |
| `beforeUpdate` | `onBeforeUpdate(() => { ... })` |
| `updated` | `onUpdated(() => { ... })` |
| `beforeUnmount` | `onBeforeUnmount(() => { ... })` |
| `unmounted` | `onUnmounted(() => { ... })` |
| `errorCaptured` | `onErrorCaptured((err) => { ... })` |

## Replacing Mixins with Composables

Mixins are the primary reason to migrate — they cause namespace collisions, implicit dependencies, and make it impossible to trace where a property comes from.

```typescript
// Before: mixin
export const paginationMixin = {
  data() { return { page: 1, pageSize: 20 }; },
  computed: {
    offset() { return (this.page - 1) * this.pageSize; },
  },
  methods: {
    nextPage() { this.page++; },
    prevPage() { if (this.page > 1) this.page--; },
  },
};

// After: composable
export function usePagination(initialPageSize = 20) {
  const page = ref(1);
  const pageSize = ref(initialPageSize);
  const offset = computed(() => (page.value - 1) * pageSize.value);

  function nextPage() { page.value++; }
  function prevPage() { if (page.value > 1) page.value--; }

  return { page, pageSize, offset, nextPage, prevPage };
}

// Usage in component
const { page, offset, nextPage, prevPage } = usePagination(10);
```

## Automated Codemod

```bash
npx vue-codemod src/ -t composition-api
```

The codemod handles straightforward conversions. Review every file because it does not handle:
- Mixins (must be manually converted to composables)
- Complex `watch` with `deep: true` or `immediate: true` options
- `this.$router` and `this.$route` (convert to `useRouter()` and `useRoute()`)
- Vuex `mapState`/`mapGetters`/`mapActions` (convert to `useStore()` or migrate to Pinia)

## Vuex to Pinia

If the project uses Vuex, migrate to Pinia alongside the Composition API migration. Pinia is the official Vue 3 state management library and has a Composition API-native design.

```typescript
// Before: Vuex store
export default {
  state: () => ({ users: [] }),
  mutations: { SET_USERS(state, users) { state.users = users; } },
  actions: { async fetchUsers({ commit }) { const users = await api.getUsers(); commit('SET_USERS', users); } },
  getters: { activeUsers: (state) => state.users.filter(u => u.active) },
};

// After: Pinia store
export const useUserStore = defineStore('users', () => {
  const users = ref([]);
  const activeUsers = computed(() => users.value.filter(u => u.active));
  async function fetchUsers() { users.value = await api.getUsers(); }
  return { users, activeUsers, fetchUsers };
});
```

## Common Gotchas

- **`ref` vs `reactive`:** Use `ref` for primitives and `reactive` for objects you want to destructure. Avoid wrapping large objects in `ref` — accessing deeply nested properties requires `.value` at every access point.
- **Template refs in `<script setup>`:** The ref variable name must match the `ref` attribute in the template. If the template has `ref="formEl"`, the script must have `const formEl = ref(null)`.
- **`this` does not exist in `<script setup>`.** All `this.` references must be replaced with direct variable access. This is the most common source of migration bugs.
- **Expose:** In Options API, all data/methods are accessible from parent via ref. In `<script setup>`, nothing is exposed by default. Use `defineExpose({ method })` to expose methods to parent components.
