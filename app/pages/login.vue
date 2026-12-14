<script setup lang="ts">
/**
 * [INPUT]: 使用公开访客配置、当前语言和登录接口。
 * [OUTPUT]: 提供登录表单和访客账号提示。
 * [POS]: 无布局的登录页。登录成功后刷新会话并进入本地化首页。
 * [PROTOCOL]: Update this header on change, then check AGENTS.md
 */
definePageMeta({ layout: false })

const { fetch: refreshSession } = useUserSession()
const { t } = useI18n()
const { formatError } = useTrackFitI18n()
const localePath = useLocalePath()
const config = useRuntimeConfig()
const username = ref('')
const password = ref('')
const submitting = ref(false)
const message = ref('')
const viewerTooltipOpen = ref(false)
const viewerCredentials = computed(() => {
  const credentials = config.public.viewerCredentials
  return credentials.username && credentials.password ? credentials : null
})

async function login() {
  submitting.value = true
  message.value = ''
  try {
    await $fetch('/api/auth/login', {
      method: 'POST',
      body: { username: username.value, password: password.value },
    })
    await refreshSession()
    await navigateTo(localePath('/'))
  } catch (error) {
    const payload = error as { data?: { data?: { code?: 'auth.invalidCredentials' } } }
    message.value = payload.data?.data?.code
      ? formatError(new TrackFitDomainError(payload.data.data.code))
      : t('auth.loginFailed')
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <main class="relative z-10 grid min-h-screen place-items-center px-4 py-10">
    <section class="app-card w-full max-w-md rounded-3xl p-6 shadow-xl sm:p-8">
      <div class="mb-7 flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <LiquidLogo :size="48" />
          <div>
            <h1 class="text-xl font-bold">TrackFit</h1>
            <p class="mt-1 text-xs text-muted">{{ t('meta.tagline') }}</p>
          </div>
        </div>
        <LanguageSwitch />
      </div>

      <form class="space-y-5" @submit.prevent="login">
        <div>
          <div class="flex items-center gap-1">
            <label for="login-username" class="text-sm">{{ t('auth.username') }}</label>
            <UTooltip
              v-if="viewerCredentials"
              v-model:open="viewerTooltipOpen"
              :text="`${t('auth.viewerCredentials')}：${viewerCredentials.username} ${viewerCredentials.password}`"
              disable-closing-trigger
            >
              <button
                type="button"
                class="inline-flex size-7 shrink-0 items-center justify-center rounded-lg text-muted transition hover:bg-elevated hover:text-highlighted"
                :aria-label="t('auth.viewerCredentials')"
                @click="viewerTooltipOpen = true"
              >
                <span aria-hidden="true" class="flex size-4 items-center justify-center rounded-full border border-current text-[11px] font-semibold">i</span>
              </button>
            </UTooltip>
          </div>
          <input
            id="login-username" v-model="username" required autocomplete="username" maxlength="100"
            class="mt-2 w-full rounded-xl border border-default bg-default px-4 py-3 outline-none focus:border-primary"
          >
        </div>
        <label class="block text-sm">{{ t('auth.password') }}<input
          v-model="password" required type="password" autocomplete="current-password" maxlength="256"
          class="mt-2 w-full rounded-xl border border-default bg-default px-4 py-3 outline-none focus:border-primary"
        ></label>
        <p v-if="message" role="alert" class="rounded-xl bg-error/10 px-4 py-3 text-sm text-error">{{ message }}</p>
        <button :disabled="submitting" class="w-full rounded-xl bg-primary px-5 py-3 font-semibold text-white disabled:opacity-60">{{ t(submitting ? 'auth.loggingIn' : 'auth.login') }}</button>
      </form>
    </section>
  </main>
</template>
