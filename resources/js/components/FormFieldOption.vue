<template>
  <span>
    {{ option.$isLabel ? option.$groupLabel : option.label }}
    <span v-if="option.subtitle" class="o1-block o1-mt-1.5 o1-text-xs o1-opacity-70">{{ option.subtitle }}</span>
  </span>
</template>
<script>
export default {
  props: ['option', 'search', 'index'],
};
</script>
