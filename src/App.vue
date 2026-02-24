<script setup lang="ts">
import { ref, onMounted } from 'vue'

// Javaで作った型定義に合わせる
interface Asset {
  id :number;
  name: string;
  userName : string | null;
}

// データを格納する変数を準備（初期値はnull）useStateとほとんど同じ
// const asset = ref(null)
const assets = ref<Asset[]>([]);

// 画面が表示されたら実行される関数
onMounted(async () => {
  try {
    // Spring Boot (8080) に電話をかける
    const response = await fetch('http://localhost:8080/asset');
    // 返ってきたデータをJSONとして取り出す
    const data = await response.json();
    // 変数に入れる
    assets.value = data;
    console.log('データ取得成功:', data);
  } catch (error) {
    console.error('データの取得に失敗しました:', error);
  }
})
</script>
<template>
  <main>
    <h1>資産管理リスト</h1>
    <ul>
      <li v-for="asset in assets" :key="asset.id">
        ID:{{asset.id}} - {{asset.name}}
      </li>
    </ul>
  </main>
</template>


