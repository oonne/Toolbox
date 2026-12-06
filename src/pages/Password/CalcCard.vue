<template>
  <div class="button-warp">
    <CheckboxInput
      id="checkNum"
      v-model:value="checkNum"
      input-class="width-70"
      label="数字"
    />
    <CheckboxInput
      id="checkCaps"
      v-model:value="checkCaps"
      input-class="width-70"
      label="大写"
    />
    <CheckboxInput
      id="checkLower"
      v-model:value="checkLower"
      input-class="width-70"
      label="小写"
    />
    <CheckboxInput
      id="checkPunctuation"
      v-model:value="checkPunctuation"
      input-class="width-70"
      label="符号"
    />
    <ValueInput
      v-model:value="passLength"
      input-class="center width-40"
      type="number"
      label="长度"
    />
    <ConfirmButton
      text="生成"
      :disable="passLength<=0"
      @click="onCalc"
    />
  </div>
  <TextInput
    v-if="!!output"
    :text="output"
    text-area-class="min-height-6"
    readonly
  />
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { Utils } from '@/utils/index';

const checkNum = ref(true);
const checkCaps = ref(true);
const checkLower = ref(true);
const checkPunctuation = ref(false);
const passLength = ref(8);
const output = ref('');

/* 生成 */
const onCalc = () => {
  const num = '23456789';
  const caps = 'ABCDEFGHJKLMNPQRSTUVWXYZ';
  const lower = 'abcdefghjkmnpqrstuvwxyz';
  const punctuation = '@#%';

  const checked = [
    checkNum.value ? num : '',
    checkCaps.value ? caps : '',
    checkLower.value ? lower : '',
    checkPunctuation.value ? punctuation : '',
  ].filter((item) => !!item);
  if (!checked.length) {
    output.value = '';
    return;
  }

  const character = checked.join('');
  const pick = (source: string) => source.charAt(Utils.randomWithin(source.length));

  // 每种勾选的字符类型至少保证出现一次
  const password: string[] = checked.slice(0, passLength.value).map((source) => pick(source));
  for (let i = password.length; i < passLength.value; i += 1) {
    password.push(pick(character));
  }

  // 打乱顺序，避免必含字符固定在前几位
  for (let i = password.length - 1; i > 0; i -= 1) {
    const j = Utils.randomWithin(i + 1);
    [password[i], password[j]] = [password[j], password[i]];
  }
  output.value = password.join('');
};
</script>

<style scoped>
.button-warp{
  display: flex;
  justify-content: flex-end;
}

@media screen and (max-width: 680px) {
  .button-warp{
    flex-direction: column;
    align-items: end;
  }
}
</style>
