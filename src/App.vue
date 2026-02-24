<script setup lang="ts">
import { ref, onMounted } from 'vue'

// データを格納する変数を準備（初期値はnull）
const asset = ref(null)

// 画面が表示されたら実行される関数
onMounted(async () => {
  try {
    // Spring Boot (8080) に電話をかける
    const response = await fetch('http://localhost:8080/asset')
    // 返ってきたデータをJSONとして取り出す
    const data = await response.json()
    // 変数に入れる
    asset.value = data
    console.log('データ取得成功:', data)
  } catch (error) {
    console.error('エラー発生:', error)
  }
})
</script>

<template>
  <main>
    <h1>資産管理システム</h1>
    <div v-if="asset">
      <p>ID: {{ asset.id }}</p>
      <p>資産名: {{ asset.name }}</p>
      <p>利用者: {{ asset.userName ? asset.userName : '未割り当て' }}</p>
    </div>
    <div v-else>
      <p>データを読み込み中...</p>
    </div>
  </main>
</template>
