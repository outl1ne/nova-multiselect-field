<template>
  <DefaultField :field="currentField" :showHelpText="showHelpText" :errors="errors">
    <template #field>
      <div class="outl1ne-multiselect-field flex flex-col">
        <!-- Multi select field -->
        <multiselect
          v-if="!reorderMode"
          @input="handleChange"
          @open="handleOpen"
          @close="handleClose"
          @search-change="tryToFetchOptions"
          track-by="value"
          label="label"
          :custom-label="getSearchableLabel"
          :group-label="isOptionGroups ? 'label' : void 0"
          :group-values="isOptionGroups ? 'values' : void 0"
          :group-select="currentField.groupSelect || false"
          ref="multiselect"
          :value="selected"
          :options="currentField.apiUrl ? asyncOptions : computedOptions"
          :internal-search="!currentField.apiUrl"
          :class="[errorClasses, { 'has-optiongroup': isOptionGroups }]"
          :disabled="currentField.readonly"
          :placeholder="currentField.placeholder || currentField.name"
          :close-on-select="currentField.max === 1 || !isMultiselect"
          :multiple="isMultiselect"
          :max="isMultiselect ? max || currentField.max || null : null"
          :optionsLimit="currentField.optionsLimit || 1000"
          :limit="currentField.limit"
          :limitText="count => __('novaMultiselect.limitText', { count: String(count || '') })"
          selectLabel=""
          :loading="isLoading"
          selectGroupLabel=""
          selectedLabel=""
          tagPlaceholder=""
          deselectLabel=""
          deselectGroupLabel=""
          :clearOnSelect="currentField.clearOnSelect || false"
          :taggable="currentField.taggable || false"
          @tag="addTag"
        >
          <template #maxElements>
            {{ __('novaMultiselect.maxElements', { max: String(currentField.max || '') }) }}
          </template>

          <template #noResult>
            {{ __('novaMultiselect.noResult') }}
          </template>

          <template #noOptions>
            {{ currentField.apiUrl ? __('novaMultiSelect.startTypingForOptions') : __('novaMultiselect.noOptions') }}
          </template>

          <template #clear>
            <div
              class="multiselect__clear"
              v-if="currentField.nullable && (isMultiselect ? value.length : value)"
              @mousedown.prevent.stop="handleChange(isMultiselect ? [] : null)"
            />
          </template>

          <template #singleLabel>
            <span>{{ value ? value.label : '' }}</span>
          </template>

          <template #tag="{ option, remove }">
            <form-multiselect-field-tag :option="option" :remove="remove" />
          </template>

          <template #option="{ option, search, index }">
            <form-multiselect-field-option :option="option" :search="search" :index="index" />
          </template>
        </multiselect>

        <!-- Reorder mode field -->
        <div v-if="reorderMode" class="form-input-bordered py-1 px-2 rounded-lg">
          <ul class="flex flex-col pl-0" style="list-style: none; margin-top: 5px">
            <VueDraggable v-model="value" tag="transition-group">
              <template #item="{ element }">
                <li class="reorder__tag text-sm mb-1 px-2 py-1 text-white">
                  {{ element.label }}
                </li>
              </template>
            </VueDraggable>
          </ul>
        </div>

        <div class="flex gap-4 ml-auto mt-2">
          <div
            v-if="currentField.showSelectAll && isMultiselect && !currentField.apiUrl"
            class="text-sm font-bold text-primary cursor-pointer dim"
            @click="selectAll"
          >
            {{ __('novaMultiselect.selectAll') }}
          </div>
          <div
            v-if="currentField.reorderable && isMultiselect"
            class="text-sm font-bold text-primary cursor-pointer dim"
            @click="reorderMode = !reorderMode"
          >
            {{ __(reorderMode ? 'novaMultiselect.doneReordering' : 'novaMultiselect.reorder') }}
          </div>
        </div>
      </div>
    </template>
  </DefaultField>
</template>

<script>
import { DependentFormField, HandlesValidationErrors } from 'laravel-nova';
import HandlesFieldValue from '../mixins/HandlesFieldValue';
import Multiselect from 'vue-multiselect/src/Multiselect';
import VueDraggable from 'vuedraggable';
import debounce from 'lodash/debounce';

export default {
  components: { Multiselect, VueDraggable },

  mixins: [HandlesValidationErrors, HandlesFieldValue, DependentFormField],

  props: ['resourceName', 'resourceId', 'field', 'mode'],

  data: () => ({
    reorderMode: false,
    options: [],
    max: void 0,
    asyncOptions: [],
    distinctValues: [],
    isLoading: false,
    isInitialized: false,
    overflowHiddenParent: null,
  }),

  mounted() {
    window.addEventListener('scroll', this.repositionDropdown);
    this.onSyncedField();

    if (this.field.optionsDependOn) {
      this.options = [];
      this.setInitialValue();

      Nova.$on(`multiselect-${this.safeDependsOnAttribute}-input`, values => {
        values = Array.isArray(values) ? values : [values]; // Handle singleSelect

        // Clear options
        this.options = [];

        const newOptions = [];
        values.forEach(option => {
          if (!option) return;

          Object.keys(this.field.optionsDependOnOptions[option.value] || {}).forEach(value => {
            // Only add unique
            if (newOptions.find(o => o.value === value)) return;

            let label = this.field.optionsDependOnOptions[option.value][value];
            newOptions.push({ label, value });
          });
        });

        this.options = newOptions;

        // Remove values that no longer apply
        const hasValue = value => this.options.find(v => v.value === value);
        if (this.isMultiselect) {
          if (Array.isArray(this.value)) {
            this.value = this.value.filter(v => !!v && !!hasValue(v.value));
          }
        } else {
          this.value = this.value && !!hasValue(this.value.value) ? this.value : void 0;
        }

        // Calculate max values
        const dependsOnMax = this.field.optionsDependOnMax;
        if (dependsOnMax) {
          const maxValues = values.map(option => {
            return option && (this.field.optionsDependOnMax[option.value] || null);
          });
          this.max = Math.max(...maxValues) || null;
        }

        // Emit new value so fields down the line also get refreshed
        Nova.$emit(`multiselect-${this.field.attribute}-input`, this.value);
      });
    }

    if (this.field.distinct) {
      // Handle distinct callback.
      Nova.$on(`multiselect-${this.field.distinct}-distinct`, callback => {
        return callback(this.value);
      });
    }

    // Emit initial value
    this.$nextTick(() => {
      Nova.$emit(`multiselect-${this.field.attribute}-input`, this.value);
    });
  },

  destroyed() {
    window.removeEventListener('scroll', this.repositionDropdown);
    if (this.field.distinct) Nova.$off(`multiselect-${this.field.distinct}-distinct`);
  },

  computed: {
    selected() {
      return this.value || [];
    },

    flexibleKey() {
      const flexRegex = /^([a-zA-Z0-9]+)(?=__)/;
      const match = this.field.attribute.match(flexRegex);
      if (match && match[0] && match[0].length === 16) return match[0];
    },

    safeDependsOnAttribute() {
      if (this.field.optionsDependOnOutsideFlexible) {
        return this.field.optionsDependOn;
      }

      const flexibleKey = this.flexibleKey;
      if (!flexibleKey) return this.field.optionsDependOn;
      return `${flexibleKey}__${this.field.optionsDependOn}`;
    },
  },

  methods: {
    setInitialValue() {
      if (this.isMultiselect) {
        const valuesArray = this.getInitialFieldValuesArray();
        this.value = valuesArray && valuesArray.length ? valuesArray.map(this.getValueFromOptions).filter(Boolean) : [];
      } else {
        this.value = this.getValueFromOptions(this.currentField.value);
      }

      // Emit new value so fields down the line also get refreshed
      this.currentField.value = this.getRawValue();
    },

    getRawValue() {
      if (!this.value) return '';
      return this.isMultiselect ? this.value.map(v => v.value) : this.value.value;
    },

    fillIfVisible(formData, attribute) {
      if (!this.currentlyIsVisible) return;

      if (this.isMultiselect) {
        if (this.value && this.value.length) {
          this.value.forEach((v, i) => {
            if(this.isRepeater) {
              formData.append(`${attribute}][${i}`, v.value);
            } else {
              formData.append(`${attribute}[${i}]`, v.value);
            }
          });
        } else {
          formData.append(attribute, '');
        }
      } else {
        formData.append(attribute, (this.value && this.value.value) || '');
      }
    },

    // Only used for searching, the visible labels are rendered in the slots
    getSearchableLabel({ label, searchText }) {
      return searchText ? `${label} ${searchText}` : label;
    },

    handleChange(value) {
      // For some reason, after upgrading to Vue 3, this callback
      // Sometimes receives an InputEvent as an argument - my only
      // fix is to filter out the InputEvent and only accept arrays
      if (this.isMultiselect) {
        if (!Array.isArray(value)) return;
      } else {
        if (value && !value.value) return;
      }

      this.value = value;
      // Nova restores the value from here when a field in dependsOn() changes
      this.currentField.value = this.getRawValue();
      this.$nextTick(() => this.repositionDropdown());
      Nova.$emit(`multiselect-${this.field.attribute}-input`, this.value);
      this.emitFieldValueChange(this.field.attribute, this.currentField.value);
    },

    handleOpen() {
      this.repositionDropdown(true);
      if (!this.isInitialized) this.isInitialized = true;
      if (this.field.distinct) this.distinctOptions();

      if (!this.overflowHiddenParent) {
        let parent = this.$refs.multiselect.$el.parentElement;
        let parentWithOverflowHidden = null;
        while (parent && !parentWithOverflowHidden) {
          if (parent.classList.contains('overflow-hidden')) parentWithOverflowHidden = parent;
          parent = parent.parentElement;
        }
        this.overflowHiddenParent = parentWithOverflowHidden;
      }

      if (this.overflowHiddenParent) this.overflowHiddenParent.style.overflow = 'visible';
    },

    handleClose() {
      if (this.overflowHiddenParent) this.overflowHiddenParent.style.overflow = null;
    },

    /**
     * Creates new array of values that have been used by another multiselect.
     * If an options is used by another multiselect, we disable it.
     */
    distinctOptions() {
      this.distinctValues = [];

      // Fetch other select values in current distinct group
      Nova.$emit(`multiselect-${this.field.distinct}-distinct`, values => {
        if (!values) return;

        // Validate that current value is not disabled.
        if (values !== this.selected) {
          // Add already used values to distinctValues
          if (Array.isArray(values)) this.distinctValues.push(...values.map(value => value.value));
          else this.distinctValues.push(values.value);
        }
      });

      this.options = this.options.map(option => {
        if (this.isOptionGroups) {
          // Support for option groups
          return {
            ...option,
            values: option.values.map(option => this.newDistinctOption(option)),
          };
        }

        return this.newDistinctOption(option);
      });
    },

    newDistinctOption(option) {
      // Only return $disabled option if values match
      if (this.distinctValues.includes(option.value)) return { ...option, $isDisabled: true };

      // Force remove $isDisabled
      delete option.$isDisabled;
      return option;
    },

    repositionDropdown(onOpen = false) {
      const ms = this.$refs.multiselect;
      if (!ms) return;

      const el = ms.$el;

      const handlePositioning = () => {
        const { top, height, bottom } = el.getBoundingClientRect();
        if (onOpen) ms.$refs.list.scrollTop = 0;

        const fromBottom = (window.innerHeight || document.documentElement.clientHeight) - bottom;

        ms.$refs.list.style.position = 'absolute';
        ms.$refs.list.style.width = `${el.clientWidth + 1}px`;

        if (fromBottom < 300) {
          ms.$refs.list.style.top = 'auto';
          ms.$refs.list.style.bottom = `${height}px`;
          ms.$refs.list.style['border-radius'] = '5px 5px 0 0';
        } else {
          ms.$refs.list.style.bottom = 'auto';
          ms.$refs.list.style.top = `${height}px`;
          ms.$refs.list.style['border-radius'] = '0 0 5px 5px';
        }
      };

      if (onOpen) this.$nextTick(handlePositioning);
      else handlePositioning();
    },

    addTag(newTag) {
      const tag = {
        label: newTag,
        value: newTag,
      };

      this.options.push(tag);

      if (this.isMultiselect) {
        this.value.push(tag);
      } else {
        this.value = tag;
      }
    },

    fetchOptions: debounce(async function (search) {
      try {
        const resourceId = this.resourceId || '';
        const { data } = await Nova.request().get(`${this.currentField.apiUrl}`, { params: { search, resourceId } });

        // Response is not an array or an object
        if (typeof data !== 'object') throw new Error('Server response was invalid.');

        // Is array
        if (Array.isArray(data)) {
          this.asyncOptions = data;
          this.isLoading = false;
          return;
        }

        // Nova resource response
        if (data.resources) {
          const newOptions = [];

          for (const resource of data.resources) {
            const label = resource.display || resource.title || '-';
            const value = resource.value || resource.id.value || null;
            newOptions.push({ value, label });
          }

          this.asyncOptions = newOptions;
          this.isLoading = false;
          return;
        }

        this.asyncOptions = Object.entries(data).map(entry => ({ label: entry[1], value: entry[0] }));
        this.isLoading = false;
      } catch (error) {
        console.error('Error performing search:', error);
        Nova.error('Error performing search: ' + error?.message || error);
      } finally {
        this.isLoading = false;
      }
    }, 500),

    tryToFetchOptions(query) {
      if (!this.currentField.apiUrl) return;

      if (query.length >= 1) {
        this.asyncOptions = [];
        this.isLoading = true;
        this.fetchOptions(query);
      } else {
        this.asyncOptions = [];
      }
    },

    onSyncedField() {
      this.options = this.currentField.options || [];
      this.setInitialValue();
    },

    selectAll() {
      if (!this.isMultiselect || this.currentField.apiUrl) return;

      let allOptions = [];

      if (this.isOptionGroups) {
        // Handle option groups - flatten all options from all groups
        allOptions = this.options.reduce((acc, group) => {
          return acc.concat(group.values || []);
        }, []);
      } else {
        // Handle regular options
        allOptions = this.options;
      }

      // Filter out any options that are disabled due to distinct functionality
      if (this.field.distinct && this.distinctValues.length > 0) {
        allOptions = allOptions.filter(option => !this.distinctValues.includes(option.value));
      }

      // Respect max limit if set
      if (this.currentField.max && allOptions.length > this.currentField.max) {
        allOptions = allOptions.slice(0, this.currentField.max);
      }

      this.handleChange(allOptions);
    },
  },
};
</script>

<style lang="scss">
$white: #fff;

$red400: #f87171;
$red500: #ef4444;

.outl1ne-multiselect-field {
  .multiselect {
    min-height: 36px;
    border: none;
    border-radius: 0;
    background: none;
    display: block;
    &.has-optiongroup {
      .multiselect__option:not(.multiselect__option--group) {
        padding-left: 24px;
      }
    }
  }

  .multiselect__tags {
    --tw-border-opacity: 1;
    border-width: 1px;

    border-color: rgba(var(--colors-gray-300));
    background-color: $white;
    color: rgba(var(--colors-gray-600));

    padding: 6px 56px 0 6px;
    min-height: 36px;

    border-radius: 4px;
    overflow: hidden;

    .dark & {
      border-color: rgba(var(--colors-gray-700));
      background-color: rgba(var(--colors-gray-900));
      color: rgba(var(--colors-gray-400));
    }
  }

  .multiselect__input {
    border: none;
    border-color: rgba(var(--colors-gray-100), var(--tw-border-opacity));
    background-color: $white;
    color: rgba(var(--colors-gray-400));

    font-size: 14px;
    line-height: 14px;

    padding-left: 8px;

    .dark & {
      background-color: rgba(var(--colors-gray-900));
      color: rgba(var(--colors-gray-400));
    }
  }

  .multiselect__tag {
    background-color: rgba(var(--colors-primary-500));
    color: $white;
    font-weight: 600;

    /* .dark & {
      color: rgba(var(--colors-gray-900), var(--tw-text-opacity));
    } */

    padding: 4px 24px 4px 8px;
    margin: 1px 8px 1px 0;

    .multiselect__tag-icon {
      &::after {
        color: $white;
      }

      &:hover {
        background: rgba(var(--colors-primary-500));

        &::after {
          color: $red500;
        }
      }
    }
  }

  .multiselect > .multiselect__clear {
    &::before,
    &::after {
      width: 2px;
      background: rgba(var(--colors-gray-400));
    }

    &:hover {
      &::before,
      &::after {
        background: rgba(var(--colors-red-400));
      }
    }
  }

  .multiselect__single {
    background-color: $white;
    color: rgba(var(--colors-gray-600));

    font-size: 14px;
    line-height: 18px;
    font-weight: 700;
    min-height: 18px;

    padding-top: 2px;
    padding-left: 8px;

    color: rgba(var(--colors-gray-600));

    .dark & {
      color: rgba(var(--colors-gray-400));
      background-color: rgba(var(--colors-gray-900));
    }
  }

  .multiselect__spinner {
    background-color: $white;
    color: rgba(var(--colors-gray-600));
    height: 34px;
    border-radius: 4px;

    .dark & {
      background-color: rgba(var(--colors-gray-900));
      color: rgba(var(--colors-gray-400));
    }

    &:before,
    &:after {
      border-color: rgba(var(--colors-primary-500)) transparent transparent;
    }
  }

  .multiselect__content-wrapper {
    border-color: rgba(var(--colors-gray-300));
    transition: none;

    .dark & {
      border-color: rgba(var(--colors-gray-700));
    }

    li > span.multiselect__option {
      background-color: #fff;
      color: rgba(var(--colors-gray-400));

      min-height: 32px;
      font-size: 14px;
      line-height: 14px;

      .dark & {
        background-color: rgba(var(--colors-gray-900));
      }
    }

    .multiselect__element {
      background-color: $white;
      color: rgba(var(--colors-gray-600));

      .dark & {
        background-color: rgba(var(--colors-gray-900));
        color: rgba(var(--colors-gray-400));
      }

      .multiselect__option {
        color: rgba(var(--colors-gray-600));

        padding: 8px 12px;
        min-height: 32px;
        font-size: 14px;
        line-height: 14px;

        .dark & {
          color: rgba(var(--colors-gray-400));

          &--disabled {
            color: rgba(var(--colors-gray-500)) !important;
            background-color: rgba(var(--colors-gray-800)) !important;
            opacity: 0.9;
          }
        }

        &.multiselect__option--selected {
          color: rgba(var(--colors-primary-500));
          background-color: $white;

          .dark & {
            background-color: rgba(var(--colors-gray-900));
          }
        }

        &.multiselect__option--group {
          color: rgba(var(--colors-primary-500));
          background-color: $white;

          .dark & {
            color: rgba(var(--colors-gray-500)) !important;
            background-color: rgba(var(--colors-gray-1000)) !important;
          }
        }

        &.multiselect__option--highlight {
          background-color: rgba(var(--colors-primary-500));
          color: $white;

          &::after {
            background-color: rgba(var(--colors-primary-500));
            font-weight: 600;
          }

          &.multiselect__option--selected {
            background-color: $red400;

            .dark & {
              background-color: $red400;
            }
          }
        }
      }
    }
  }

  .reorder__tag {
    background-color: rgba(var(--colors-primary-500));
    border-radius: 5px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    margin-bottom: 5px;
    font-weight: 600;
    transition: all 0.2s ease-in-out;

    &:hover {
      cursor: pointer;
      opacity: 0.8;
    }
  }

  .multiselect__select {
    height: 34px;
    width: 32px;
  }

  .multiselect--disabled {
    opacity: 0.7;
    .multiselect__tags {
      background-color: rgba(var(--colors-gray-50));
      color: rgba(var(--colors-gray-600));
      .dark & {
        background-color: rgba(var(--colors-gray-700));
        color: rgba(var(--colors-gray-400));
      }
    }
  }

  .multiselect--disabled .multiselect__current,
  .multiselect--disabled .multiselect__select {
    background: none;
  }

  .multiselect__placeholder {
    margin-bottom: 8px;
    padding-top: 0px;
    padding-left: 8px;
    min-height: 16px;
    line-height: 16px;
    cursor: default;

    color: rgba(var(--colors-gray-600));

    .dark & {
      color: rgba(var(--colors-gray-500));
    }
  }

  .multiselect__clear {
    position: absolute;
    right: 36px;
    top: 8px;
    height: 20px;
    width: 20px;
    display: block;
    cursor: pointer;
    z-index: 2;

    &::before,
    &::after {
      content: '';
      display: block;
      position: absolute;
      width: 3px;
      height: 16px;
      background: #aaa;
      top: 0;
      right: 0;
      left: 0;
      bottom: 0;
      margin: auto;
    }

    &::before {
      transform: rotate(45deg);
    }

    &::after {
      transform: rotate(-45deg);
    }
  }
}
</style>
