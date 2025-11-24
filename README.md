# Vue 3 - Патч для исправления приоритета атрибутов

## Описание проблемы

В Vue 3 существует проблема приоритета атрибутов при проброске через несколько компонентов:

### Текущее (некорректное) поведение

Когда атрибут не объявлен в `props` промежуточного компонента, он попадает в `$attrs` и автоматически перезаписывает явно переданные props в дочерний компонент.

### Пример проблемы

**App.vue** (родительский):
```vue
<template>
  <Comp1 disabled /> <!-- disabled=true передается как атрибут -->
</template>
```

**Comp1.vue** (промежуточный):
```vue
<template>
  <!-- Явно передаем :disabled="false", но он игнорируется! -->
  <Comp2 :disabled="false" />
</template>
```

**Comp2.vue** (конечный):
```vue
<script setup lang="ts">
defineProps({
  disabled: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  {{ disabled }} <!-- Отображается: true ❌ -->
  <button :disabled="disabled">Кнопка</button> <!-- Заблокирована ❌ -->
</template>
```

**Результат:** Кнопка заблокирована (`disabled=true`), хотя явно передано `:disabled="false"`.

---

## Решение

Этот проект содержит патч для Vue 3, который исправляет логику мерджа атрибутов:

### Требуемое поведение

Явно переданные props должны иметь **приоритет** над fallthrough атрибутами (`$attrs`).

### Приоритет (от высшего к низшему):
1. Явно переданные props (`:disabled="false"`)
2. Fallthrough атрибуты (`$attrs.disabled`)
3. Значение по умолчанию из `defineProps`

---

## Технические детали патча

### Что было изменено

В файле `@vue/runtime-core/dist/runtime-core.esm-bundler.js` (и других сборках):

**До:**
```javascript
// Строка 7662 в cloneVNode()
const mergedProps = extraProps ? mergeProps(props || {}, extraProps) : props;
```

**После:**
```javascript
// Приоритет изменен: props теперь перезаписывают extraProps
const mergedProps = extraProps ? mergeProps(extraProps, props || {}) : props;
```

### Почему это работает

1. В функции `mergeProps()` последний аргумент перезаписывает предыдущие значения
2. До патча: `mergeProps(props, extraProps)` → `extraProps` (fallthrough attrs) перезаписывали `props`
3. После патча: `mergeProps(extraProps, props)` → `props` (явные) перезаписывают `extraProps`

### Затронутые файлы

Патч применяется к трем файлам пакета `@vue/runtime-core@3.5.25`:
- `runtime-core.esm-bundler.js` (для Vite/Webpack)
- `runtime-core.cjs.js` (для CommonJS)
- `runtime-core.cjs.prod.js` (для production CommonJS)

---

## Установка и использование

### 1. Клонирование репозитория

```bash
git clone https://github.com/MrFokus/stack-test
cd stack-test
```

### 2. Установка зависимостей

```bash
npm install
```

При установке автоматически применится патч благодаря `postinstall` хуку:

```json
{
  "scripts": {
    "postinstall": "patch-package"
  }
}
```

### 3. Запуск проекта

```bash
npm run dev
```

Откройте http://localhost:5173 в браузере.

### 4. Проверка результата

После применения патча:
- ✅ Кнопка должна быть **разблокирована** (disabled=false)
- ✅ Явно переданные props имеют приоритет над fallthrough атрибутами

---

## Структура проекта

```
german-test/
├── patches/
│   └── @vue+runtime-core+3.5.25.patch    # Патч для Vue 3
├── src/
│   ├── components/
│   │   ├── Comp1.vue                     # Промежуточный компонент
│   │   └── Comp2.vue                     # Конечный компонент
│   └── App.vue                           # Демонстрация проблемы/решения
├── package.json                          # Зависимости + postinstall хук
└── README.md                             # Эта документация
```
