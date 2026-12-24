# 優先度 D: 注意深く使用する {#priority-d-rules-use-with-caution}

Vue のいくつかの機能は、まれなエッジケースに対応するため、またはレガシーコードベースからの移行をよりスムーズにするために存在します。しかし使いすぎると、コードのメンテナンスが難しくなったり、バグの原因になったりすることがあります。これらのルールは、潜在的にリスクの高い機能に注目し、いつ、なぜ、それらを避けるべきかを説明します。

## `scoped` 付きの要素セレクター {#element-selectors-with-scoped}

**要素セレクターは `scoped` で使わないようにしてください。**

大量の要素セレクターは遅いので `scoped` スタイルでは要素セレクターよりもクラスセレクターを使うようにしてください。

::: details 詳しい説明
scope スタイルに対し、Vue はコンポーネント要素に `data-v-f3f3eg9` のようなユニークな属性を追加します。そしてセレクターはこの属性にマッチする要素のみが選択されるように修正されます（例: `button[data-v-f3f3eg9]`）。

大量の要素属性セレクター（例: `button[data-v-f3f3eg9]`）はクラス属性セレクター（例: `.btn-close[data-v-f3f3eg9]`）に比べてかなり遅いという問題があるので、できる限りクラスセレクターを使うようにしてください。
:::

<div class="style-example style-example-bad">
<h3>悪い例</h3>

```vue-html
<template>
  <button>×</button>
</template>

<style scoped>
button {
  background-color: red;
}
</style>
```

</div>

<div class="style-example style-example-good">
<h3>良い例</h3>

```vue-html
<template>
  <button class="btn btn-close">×</button>
</template>

<style scoped>
.btn-close {
  background-color: red;
}
</style>
```

</div>

## 暗黙の親子間通信 {#implicit-parent-child-communication}

**親子間のコンポーネントの通信には、props を変更したり `this.$parent` を使うのではなく、props とイベントを使うようにしてください。**

理想的な Vue アプリケーションは props down, events up です。この規約に従うことでコンポーネントはより理解しやしくなります。しかし、props の変更や `this.$parent` を使うことですでに深く結合している 2 つのコンポーネントを単純化できるようなエッジケースが存在します。

問題はこれらのパターンが便利になる _シンプル_ なケースも多く存在することです。注意: 短期的な利便性（書くコードが少なくなること）と引き換えに、単純さ（状態の流れを理解できること）を手放すよう誘惑されないでください。

<div class="options-api">

<div class="style-example style-example-bad">
<h3>悪い例</h3>

```js
app.component('TodoItem', {
  props: {
    todo: {
      type: Object,
      required: true
    }
  },

  template: '<input v-model="todo.text">'
})
```

```js
app.component('TodoItem', {
  props: {
    todo: {
      type: Object,
      required: true
    }
  },

  methods: {
    removeTodo() {
      this.$parent.todos = this.$parent.todos.filter(
        (todo) => todo.id !== vm.todo.id
      )
    }
  },

  template: `
    <span>
      {{ todo.text }}
      <button @click="removeTodo">
        ×
      </button>
    </span>
  `
})
```

</div>

<div class="style-example style-example-good">
<h3>良い例</h3>

```js
app.component('TodoItem', {
  props: {
    todo: {
      type: Object,
      required: true
    }
  },

  emits: ['input'],

  template: `
    <input
      :value="todo.text"
      @input="$emit('input', $event.target.value)"
    >
  `
})
```

```js
app.component('TodoItem', {
  props: {
    todo: {
      type: Object,
      required: true
    }
  },

  emits: ['delete'],

  template: `
    <span>
      {{ todo.text }}
      <button @click="$emit('delete')">
        ×
      </button>
    </span>
  `
})
```

</div>

</div>

<div class="composition-api">

<div class="style-example style-example-bad">
<h3>悪い例</h3>

```vue
<script setup>
defineProps({
  todo: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <input v-model="todo.text" />
</template>
```

```vue
<script setup>
const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
})

function renameTodo() {
  // props 経由で親のリアクティブオブジェクトを変更している
  // つまり、子が親の所有するステートに手を出して変更している。
  props.todo.text = 'renamed by child'
}
</script>

<template>
  <span>
    {{ todo.text }}
    <button @click="renameTodo">rename</button>
  </span>
</template>
```

</div>

<div class="style-example style-example-good">
<h3>良い例</h3>

```vue
<script setup>
defineProps({
  todo: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['input'])
</script>

<template>
  <input :value="todo.text" @input="emit('input', $event.target.value)" />
</template>
```

```vue
<script setup>
const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['update:todo'])

function renameTodo() {
  // 新しいオブジェクトを emit する — 更新は親側で行う。
  emit('update:todo', { ...props.todo, text: 'renamed by parent' })
}
</script>

<template>
  <span>
    {{ todo.text }}
    <button @click="renameTodo">rename</button>
  </span>
</template>
```

</div>

</div>
