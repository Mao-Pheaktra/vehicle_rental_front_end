<template>
  <div class="auth-split-page auth-register-page">
    <section class="auth-visual">
      <div>
        <div class="auth-hero-icon">
          <CarFront :size="42" />
        </div>

        <h1>Your Journey Starts Here</h1>

        <p>
          Access 500+ premium vehicles. Seamless booking, transparent pricing,
          zero hidden fees.
        </p>

        <div class="auth-stats">
          <span><strong>10k+</strong>Customers</span>
          <span><strong>500+</strong>Vehicles</span>
          <span><strong>4.9</strong>Rating</span>
        </div>
      </div>
    </section>

    <section class="auth-panel">
      <RouterLink to="/" class="back-link">
        <ArrowLeft :size="16" />
        Back to home
      </RouterLink>

<RouterLink
  to="/"
  class="auth-logo"
>
  <span class="logo-mark">
    <img
      v-if="logoUrl"
      :src="logoUrl"
      :alt="websiteName"
      class="auth-logo-image"
      @error="handleLogoError"
    />

    <CarFront
      v-else
      :size="18"
    />
  </span>

  <span>
    {{ websiteName }}
  </span>
</RouterLink>

      <h1>Create your account</h1>
      <p>Join DriveEase and start your journey today</p>

      <form @submit.prevent="register">

        <!-- NAME -->
        <div class="form-group">
          <label>Full Name</label>

          <input
            v-model.trim="form.name"
            type="text"
            placeholder="Enter Your Name"
            autocomplete="name"
            maxlength="100"
            required
          />

          <small
            v-if="nameError"
            class="field-error"
          >
            {{ nameError }}
          </small>
        </div>

        <!-- EMAIL -->
        <div class="form-group">
          <label>Email Address</label>

          <input
            v-model.trim="form.email"
            type="email"
            placeholder="Enter Your Email"
            autocomplete="email"
            maxlength="150"
            required
          />

          <small
            v-if="emailError"
            class="field-error"
          >
            {{ emailError }}
          </small>
        </div>

        <!-- PASSWORD -->
        <div class="form-group">
          <label>Password</label>

          <div class="password-field">
            <input
              v-model="form.pwd"
              :type="showPassword ? 'text' : 'password'"
              placeholder="Enter Your Password"
              autocomplete="new-password"
              maxlength="64"
              required
              @input="auth.error = ''"
            />

            <button
              type="button"
              @click="showPassword = !showPassword"
              aria-label="Toggle password visibility"
            >
              <EyeOff v-if="showPassword" :size="18" />
              <Eye v-else :size="18" />
            </button>
          </div>

<div
  v-if="form.pwd.length > 0"
  class="password-rules"
>
  <div :class="{ valid: passwordRules.minLength }">
    <span>
      {{ passwordRules.minLength ? '✓' : '○' }}
    </span>
    At least 8 characters
  </div>

  <div :class="{ valid: passwordRules.uppercase }">
    <span>
      {{ passwordRules.uppercase ? '✓' : '○' }}
    </span>
    At least 1 uppercase letter
  </div>

  <div :class="{ valid: passwordRules.lowercase }">
    <span>
      {{ passwordRules.lowercase ? '✓' : '○' }}
    </span>
    At least 1 lowercase letter
  </div>

  <div :class="{ valid: passwordRules.number }">
    <span>
      {{ passwordRules.number ? '✓' : '○' }}
    </span>
    At least 1 number
  </div>

  <div :class="{ valid: passwordRules.special }">
    <span>
      {{ passwordRules.special ? '✓' : '○' }}
    </span>
    At least 1 special character
  </div>
</div>
        </div>

        <!-- CONFIRM PASSWORD -->
        <!-- <div class="form-group">
          <label>Confirm Password</label>

          <div class="password-field">
            <input
              v-model="form.confirmPassword"
              :type="showConfirmPassword ? 'text' : 'password'"
              placeholder="Confirm Your Password"
              autocomplete="new-password"
              maxlength="64"
              required
            />

            <button
              type="button"
              @click="showConfirmPassword = !showConfirmPassword"
              aria-label="Toggle confirm password visibility"
            >
              <EyeOff v-if="showConfirmPassword" :size="18" />
              <Eye v-else :size="18" />
            </button>
          </div>

          <small
            v-if="form.confirmPassword && !passwordsMatch"
            class="field-error"
          >
            Passwords do not match.
          </small>

          <small
            v-if="form.confirmPassword && passwordsMatch"
            class="field-success"
          >
            Passwords match.
          </small>
        </div> -->

        <!-- SERVER ERROR -->
        <div v-if="auth.error" class="error-message">
          {{ auth.error }}
        </div>

        <!-- SUBMIT -->
        <button
          class="btn btn-primary btn-full"
          :disabled="auth.loading || !formValid"
          type="submit"
        >
          {{ auth.loading ? 'Creating...' : 'Create Account' }}
        </button>

      </form>

      <p class="auth-bottom">
        Already have an account?
        <RouterLink to="/auth/login">
          Sign In
        </RouterLink>
      </p>
    </section>
  </div>
</template>

<script setup>
import {
  reactive,
  ref,
  computed,
  onMounted
} from 'vue'

import {
  ArrowLeft,
  CarFront,
  Eye,
  EyeOff
} from '@lucide/vue'

import { useRouter } from 'vue-router'
import { useAuthStore } from '../../stores/Auth'
import { getCustomizerSettings } from '../../api/customizer'


const auth = useAuthStore()
const router = useRouter()


// =========================================================
// FORM
// =========================================================

const form = reactive({
  name: '',
  email: '',
  pwd: '',
  confirmPassword: '',
  phoneNumber: ''
})


// =========================================================
// PASSWORD VISIBILITY
// =========================================================

const showPassword = ref(false)
const showConfirmPassword = ref(false)


// =========================================================
// CUSTOMIZER
// =========================================================

const websiteName = ref('DriveEase')
const logoUrl = ref(null)


// =========================================================
// FORMAT IMAGE URL
// Same logic as Navbar
// =========================================================

function formatImageUrl(rawPath) {

  if (!rawPath || typeof rawPath !== 'string') {
    return null
  }

  const path = rawPath.trim()

  if (!path) {
    return null
  }

  // Cloudinary / external URL
  if (
    path.startsWith('http://') ||
    path.startsWith('https://') ||
    path.startsWith('data:')
  ) {
    return path
  }

  // Backend local image
  const cleanPath = path.startsWith('/')
    ? path
    : `/${path}`

  return `http://localhost:8080${cleanPath}`
}


// =========================================================
// FETCH CUSTOMIZER
// =========================================================

async function fetchCustomizer() {

  try {

    const response =
      await getCustomizerSettings()

    /*
     * Supports:
     *
     * {
     *   data: {
     *      websiteName: "...",
     *      logo: "..."
     *   }
     * }
     *
     * or:
     *
     * {
     *   websiteName: "...",
     *   logo: "..."
     * }
     */

    let data =
      response?.data ?? response

    // Handle ApiResponse wrapping
    if (data?.data) {
      data = data.data
    }

    websiteName.value =
      data?.websiteName ||
      'DriveEase'

    logoUrl.value =
      formatImageUrl(data?.logo)

    // Browser tab title
    document.title =
      websiteName.value

  } catch (error) {

    console.error(
      'Failed to fetch customizer settings:',
      error
    )

    websiteName.value =
      'DriveEase'

    logoUrl.value = null
  }
}


// =========================================================
// LOGO ERROR
// =========================================================

function handleLogoError(event) {

  console.error(
    'Website logo failed:',
    event.target.src
  )

  logoUrl.value = null
}


// =========================================================
// PASSWORD RULES
// =========================================================

const passwordRules = computed(() => {

  const password = form.pwd

  return {

    minLength:
      password.length >= 8,

    uppercase:
      /[A-Z]/.test(password),

    lowercase:
      /[a-z]/.test(password),

    number:
      /[0-9]/.test(password),

    special:
      /[^A-Za-z0-9\s]/.test(password)

  }
})


// =========================================================
// PASSWORD VALID
// =========================================================

const passwordValid = computed(() => {

  return (
    passwordRules.value.minLength &&
    passwordRules.value.uppercase &&
    passwordRules.value.lowercase &&
    passwordRules.value.number &&
    passwordRules.value.special
  )
})


// =========================================================
// CONFIRM PASSWORD
// =========================================================

const passwordsMatch = computed(() => {

  return (
    form.pwd.length > 0 &&
    form.confirmPassword.length > 0 &&
    form.pwd === form.confirmPassword
  )
})


// =========================================================
// NAME VALIDATION
// =========================================================

const nameError = computed(() => {

  if (!form.name) {
    return ''
  }

  if (form.name.length < 2) {
    return 'Name must be at least 2 characters.'
  }

  if (form.name.length > 100) {
    return 'Name must not exceed 100 characters.'
  }

  return ''
})


// =========================================================
// EMAIL VALIDATION
// =========================================================

const emailError = computed(() => {

  if (!form.email) {
    return ''
  }

  const emailRegex =
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!emailRegex.test(form.email)) {
    return 'Please enter a valid email address.'
  }

  return ''
})


// =========================================================
// FORM VALIDATION
// =========================================================

const formValid = computed(() => {

  return (

    // Name
    form.name.trim().length >= 2 &&

    !nameError.value &&

    // Email
    !emailError.value &&

    // Password
    passwordValid.value &&

    // Confirm password
    passwordsMatch.value

  )
})


// =========================================================
// REGISTER
// =========================================================

async function register() {

  if (!formValid.value) {
    return
  }

  try {

    await auth.register({

      name:
        form.name.trim(),

      email:
        form.email.trim().toLowerCase(),

      pwd:
        form.pwd,

      phoneNumber:
        form.phoneNumber

    })

    router.push({

      name: 'verify-otp',

      query: {
        email:
          form.email
            .trim()
            .toLowerCase()
      }

    })

  } catch {

    // Error is stored in auth store.

  }
}


// =========================================================
// LOAD
// =========================================================

onMounted(() => {

  fetchCustomizer()

})
</script>
<style>
.password-rules {
  margin-top: 10px;
  display: grid;
  gap: 5px;
  font-size: 12px;
}

.password-rules div {
  color: #64748b;
  display: flex;
  align-items: center;
  gap: 7px;
}

.password-rules div.valid {
  color: #16a34a;
}

.password-rules span {
  width: 14px;
  font-weight: 700;
}

.field-error {
  display: block;
  margin-top: 5px;
  color: #dc2626;
  font-size: 12px;
}

.field-success {
  display: block;
  margin-top: 5px;
  color: #16a34a;
  font-size: 12px;
}
</style>