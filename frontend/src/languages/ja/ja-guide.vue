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
const inputValue = ref('')

const convertedNumber = computed(() => {
  if (inputValue.value.trim() === '') return undefined

  const value = Number(inputValue.value)
  return Number.isInteger(value) ? japanese.getNumber(value) : undefined
})

const conversionError = computed(() => {
  if (inputValue.value.trim() === '') return ''

  const value = Number(inputValue.value)
  if (!Number.isInteger(value)) return 'Enter a whole number.'
  if (value < 1 || value > japanese.maxNumber)
    return `Enter a number from 1 to ${japanese.maxNumber}.`
  return ''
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
    <h2>Numbers in Japanese</h2>
    <section class="rules" aria-labelledby="rules-heading">
      <h3 id="rules-heading">How to form numbers</h3>
      <ul>
        <li>Numbers 1–9 use their own kanji, such as 一 (いち) and 九 (きゅう).</li>
        <li>十 means ten. For 11–19, put the ones digit after it: 十三 (じゅうさん, 13).</li>
        <li>
          For 20–99, put the tens digit before 十, then add the ones digit if needed: 二十七
          (にじゅうなな, 27).
        </li>
        <li>Four and seven have alternate readings: よん / し and なな / しち.</li>
      </ul>
    </section>
    <section class="converter" aria-labelledby="converter-heading">
      <h3 id="converter-heading">Convert a number</h3>
      <label for="japanese-number">Whole number (1–{{ japanese.maxNumber }})</label>
      <input
        id="japanese-number"
        v-model="inputValue"
        type="number"
        min="1"
        :max="japanese.maxNumber"
        step="1"
        inputmode="numeric"
      />
      <p v-if="conversionError" class="error" role="alert">{{ conversionError }}</p>
      <div v-else-if="convertedNumber" class="conversion" aria-live="polite">
        <span class="converted-digit">{{ convertedNumber.number }}</span>
        <ruby
          >{{ convertedNumber.name }}<rt>{{ convertedNumber.readings[0] }}</rt></ruby
        >
        <p v-if="convertedNumber.readings.length > 1" class="alternatives">
          Also read: {{ convertedNumber.readings.slice(1).join(' / ') }}
        </p>
      </div>
    </section>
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
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  width: min(100%, 720px);
  min-width: 0;
  margin: auto;
  padding: 1rem;
  box-sizing: border-box;
}
.rules,
.converter {
  width: min(100%, 520px);
}
.rules h3,
.converter h3 {
  margin-bottom: 0.5rem;
}
.rules ul {
  padding-left: 1.25rem;
  line-height: 1.6;
}
.converter {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding-block: 1rem;
  border-block: 1px solid var(--color-border);
}
.converter input {
  width: 100%;
  padding: 0.65rem;
  box-sizing: border-box;
  border: 1px solid var(--color-border);
  border-radius: 4px;
  color: inherit;
  background: var(--color-darker-than-dark);
  font: inherit;
}
.conversion {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: center;
  gap: 0.75rem;
  padding: 0.75rem 0;
}
.converted-digit {
  font-size: 1.25rem;
}
.alternatives,
.error {
  flex-basis: 100%;
  margin: 0;
  text-align: center;
}
.error {
  color: #c43c35;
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
  width: min(100%, 360px);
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
