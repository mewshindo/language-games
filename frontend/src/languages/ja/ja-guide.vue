<script setup lang="ts">
import ModeSwitch from '@/components/inputs/StatefulButton.vue'
import { japanese } from '@/languages/ja/ja'
import type { LanguageNumber } from '@/languages/types'
import { computed, ref } from 'vue'

const numbers = Array.from({ length: 10 }, (_, index) => japanese.getNumber(index + 1)).filter(
  (number): number is LanguageNumber => number !== undefined,
)

const romaji = ref(true)
const valueToTranslate = ref('')

const translatedNumber = computed(() => {
  const value = Number(valueToTranslate.value)

  if (!Number.isInteger(value) || value < 1 || value > japanese.maxNumber) {
    return undefined
  }

  return japanese.getNumber(value)
})

function handleModeChange(value: number) {
  romaji.value = value == 0
}
</script>

<template>
  <div class="info">
    <h3>Numbers in Japanese</h3>
    <p class="guide-text">
      Japanese numbers are built from the digits one through ten. Multiples of ten put the digit
      before 十 (ten), and a ones digit is added after it. 一 is omitted before 十, so 10 is 十,
      while 20 is 二十 and 21 is 二十一.
    </p>
    <table>
      <tbody>
        <tr v-for="kanji in numbers" :key="kanji.number">
          <td>{{ kanji.number }}</td>
          <td>
            <ruby>
              {{ kanji.name }}
              <rt v-if="romaji">{{ kanji.romajis.join(' / ') }}</rt>
              <rt v-else>{{ kanji.readings.join(' / ') }}</rt>
            </ruby>
          </td>
        </tr>
      </tbody>
    </table>
    <ModeSwitch :modes="['Romaji', 'Furigana']" :label="''" @mode-changed="handleModeChange" />
    <label class="translator-label" for="number-to-kanji">Translate a number (1-99)</label>
    <input
      id="number-to-kanji"
      v-model="valueToTranslate"
      type="number"
      min="1"
      max="99"
      placeholder="Enter a number"
    />
    <div v-if="translatedNumber" class="translation-result" aria-live="polite">
      <span>{{ translatedNumber.number }}:</span>
      <ruby>
        {{ translatedNumber.name }}
        <rt>{{ translatedNumber.readings.join(' / ') }}</rt>
      </ruby>
    </div>
    <p v-else class="translation-hint">Enter a whole number from 1 to 99.</p>
  </div>
</template>

<style scoped>
.info {
  display: flex;
  min-width: 500px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  width: 50%;
}
.guide-text {
  max-width: 650px;
  line-height: 1.6;
  text-align: center;
}
.translator-label {
  font-weight: 600;
}
input {
  width: min(260px, 90%);
  padding: 0.6rem 0.75rem;
  color: inherit;
  background: var(--color-darker-than-dark);
  border: 1px solid var(--color-background-contrast);
  border-radius: 6px;
  font: inherit;
  text-align: center;
}
.translation-result {
  display: flex;
  align-items: baseline;
  gap: 0.75rem;
  font-size: 1.1rem;
}
.translation-result ruby {
  font-size: 32px;
}
.translation-result rt {
  font-size: 14px;
}
.translation-hint {
  color: var(--color-background-contrast);
}
table {
  width: 50%;
  margin: auto;
  padding: 10px;
  border: 1px solid var(--color-background-soft);
  border-collapse: collapse;
}
td,
ruby,
rt {
  font-family: 'Noto Sans JP', sans-serif;
  font-size: 24px;
  text-align: center;
  margin: auto;
}
rt {
  font-size: 14px;
  padding-bottom: 4px;
}
td {
  border-bottom: 1px solid var(--color-background-soft);
  padding-top: 5px;
  padding-bottom: 5px;
  width: 50%;
}
</style>
