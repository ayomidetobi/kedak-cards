<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Button from 'primevue/button'
import FloatLabel from 'primevue/floatlabel'
import InputText from 'primevue/inputtext'
import ActionButton from '../components/ActionButton.vue'
import BarsLoader from '../components/BarsLoader.vue'
import {
  confirmStaffMfa,
  startStaffMfaSetup,
  verifyStaffMfa,
  type StaffMfaSetup,
} from '../services/api/endpoints/auth'
import { ApiError, errorMessage } from '../services/api/errors'
import { useAuthStore } from '../stores/auth'
import type { User } from '../types/api'

/**
 * /ops/two-step: staff confirm each sign-in with an authenticator-app code before Ops (the
 * router sends every /ops page here until then; the API enforces it). First time: scan the QR
 * code, confirm one code, save the recovery codes.
 */
const auth = useAuthStore()
const route = useRoute()
const router = useRouter()
const enabled = computed(() => Boolean(auth.user?.access?.mfa?.enabled))

const setup = ref<StaffMfaSetup | null>(null)
// An <img> never runs scripts, whatever the SVG holds.
const qrSrc = computed(() =>
  setup.value ? `data:image/svg+xml;charset=utf-8,${encodeURIComponent(setup.value.qrSvg)}` : '',
)
const setupError = ref('')
const code = ref('')
const codeError = ref('')
const formError = ref('')
const working = ref(false)
const recoveryCodes = ref<string[]>([])
const pendingUser = ref<User | null>(null)
const copied = ref(false)

function nextPath() {
  const target = typeof route.query.redirect === 'string' ? route.query.redirect : ''
  return target.startsWith('/ops') && !target.startsWith('/ops/two-step') ? target : '/ops'
}

onMounted(async () => {
  if (!auth.needsStaffCode) {
    await router.replace(auth.isStaff ? nextPath() : '/')
    return
  }
  if (enabled.value) return
  try {
    setup.value = await startStaffMfaSetup()
  } catch (err) {
    setupError.value = errorMessage(err, 'The setup couldn’t start. Reload the page to try again.')
  }
})

async function submit() {
  const value = code.value.replace(/\s+/g, '')
  codeError.value = ''
  formError.value = ''
  if (!value) {
    codeError.value = 'Enter the 6-digit code from your authenticator app.'
    return
  }
  working.value = true
  try {
    if (enabled.value) {
      auth.staffVerified(await verifyStaffMfa(value))
      await router.replace(nextPath())
    } else {
      const result = await confirmStaffMfa(value)
      recoveryCodes.value = result.recoveryCodes
      pendingUser.value = result.user
    }
  } catch (err) {
    const field = err instanceof ApiError ? err.fieldError('/code') : undefined
    if (field) codeError.value = field
    else formError.value = errorMessage(err, 'That didn’t work. Please try again.')
  } finally {
    working.value = false
  }
}

async function copyCodes() {
  try {
    await navigator.clipboard.writeText(recoveryCodes.value.join('\n'))
    copied.value = true
  } catch {
    copied.value = false
  }
}

async function finish() {
  if (pendingUser.value) auth.staffVerified(pendingUser.value)
  await router.replace(nextPath())
}
</script>

<template>
  <main class="journey-main ops-main ops-two-step">
    <header class="order-header">
      <div>
        <p class="eyebrow">KEDAK / OPERATIONS / SECURITY</p>
        <h1 class="page-title">Two-step sign-in.</h1>
        <p class="intro-copy">
          Ops shows customer data, so staff confirm each sign-in with a code from an authenticator
          app (Google Authenticator, Microsoft Authenticator, 1Password and similar).
        </p>
      </div>
    </header>

    <section
      v-if="recoveryCodes.length"
      class="info-card ops-panel ops-two-step-card"
      aria-labelledby="two-step-codes-title"
    >
      <h2 id="two-step-codes-title">Save your recovery codes</h2>
      <p class="settings-note">
        Each code works once if you lose your phone. Keep them somewhere safe, like a password
        manager. They won’t be shown again.
      </p>
      <ul class="ops-two-step-codes">
        <li v-for="item in recoveryCodes" :key="item">
          <code>{{ item }}</code>
        </li>
      </ul>
      <div class="person-action">
        <Button class="kedak-action" label="I’ve saved them, open Ops" @click="finish" />
        <ActionButton
          kind="edit"
          :label="copied ? 'Copied' : 'Copy codes'"
          :icon="copied ? 'pi pi-check' : 'pi pi-copy'"
          compact
          @click="copyCodes"
        />
      </div>
    </section>

    <section v-else class="info-card ops-panel ops-two-step-card" aria-labelledby="two-step-title">
      <h2 id="two-step-title">
        {{ enabled ? 'Enter your code' : 'Set up your authenticator app' }}
      </h2>

      <template v-if="!enabled">
        <ol class="ops-two-step-steps">
          <li>Open your authenticator app and add an account.</li>
          <li>Scan this QR code, or type the key below.</li>
          <li>Enter the 6-digit code the app shows.</li>
        </ol>
        <p v-if="setupError" class="upload-error" role="alert">{{ setupError }}</p>
        <div v-else-if="!setup" class="ops-two-step-qr is-loading" aria-busy="true">
          <BarsLoader />
        </div>
        <div v-else class="ops-two-step-pair">
          <img
            class="ops-two-step-qr"
            :src="qrSrc"
            alt="QR code for your authenticator app"
            width="176"
            height="176"
          />
          <div class="ops-two-step-key">
            <small>Key</small>
            <code>{{ setup.secret }}</code>
          </div>
        </div>
      </template>
      <p v-else class="settings-note">
        Open your authenticator app and enter the code for Kedak. Lost your phone? Use one of your
        recovery codes, or ask an admin to reset it.
      </p>

      <form class="ops-two-step-form" novalidate @submit.prevent="submit">
        <div>
          <FloatLabel class="checkout-float-label" variant="in">
            <InputText
              id="two-step-code"
              v-model="code"
              inputmode="numeric"
              autocomplete="one-time-code"
              maxlength="20"
              :invalid="Boolean(codeError)"
              :disabled="!enabled && !setup"
            />
            <label for="two-step-code">{{
              enabled ? 'Code or recovery code' : '6-digit code'
            }}</label>
          </FloatLabel>
          <small v-if="codeError" class="ops-field-error">{{ codeError }}</small>
        </div>
        <p v-if="formError" class="upload-error" role="alert">{{ formError }}</p>
        <Button
          type="submit"
          class="kedak-action"
          :label="enabled ? 'Continue to Ops' : 'Turn on two-step sign-in'"
          :loading="working"
          :disabled="!enabled && !setup"
        />
      </form>
    </section>
  </main>
</template>
