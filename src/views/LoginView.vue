<script setup>
import { ref, computed } from 'vue'
import { useLoginStore } from '../stores/loginStore'
import { useRouter } from 'vue-router'
import SocialButton from '../components/socialbutton.vue'

const username = ref('')
const password = ref('')              // passは実際には内部で扱わないダミー入力
const loginstore = useLoginStore()
const router = useRouter()

// ログイン処理
const login = () => {
    if  (!username.value)  return
      loginstore.login(username.value)
      router.push('/tasks') 
}
</script>

<template>
  <v-container fluid class="fill-height d-flex align-center justify-center">

    <v-card
      max-width="900"
      width="100%"
      class="pa-8"
    >
     <v-row align="center" >
      <v-col cols="12" md="5" class="d-flex align-center">
        <div class="w-100">
          <SocialButton />
        </div>
      </v-col>

      <v-col cols="12" md="7" class="d-flex align-center">
      <div class="w-100">  
      <div class="text-h4 text-center mb-6 mt-0">
        ログイン
      </div>

      <div class="mb-6">
        <v-text-field
          v-model="username"
          label="Username"
          prepend-inner-icon="mdi-account"
          variant="outlined"
          class="mb-4"
        />

        <v-text-field
          v-model="password"
          label="Password"
          type="password"
          prepend-inner-icon="mdi-lock"
          variant="outlined"
        />
      </div>

      <v-btn
        block
        size="large"
        color="primary"
        @click="login"
      >
        ログイン
      </v-btn>
      </div>
     </v-col>
     </v-row>
    </v-card>

  </v-container>
</template>