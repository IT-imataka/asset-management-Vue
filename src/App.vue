<script setup lang="ts">
import { ref, onMounted } from 'vue'

// Javaで作った型定義に合わせる
interface Asset {
  id: string;
  name: string;
  category: string; // JavaのEnumは文字列として返ってくる
  status: string;   // JavaのEnumは文字列として返ってくる
  userName: string | null;
}

// データを格納する変数を準備（初期値はnull）useStateとほとんど同じ
// const asset = ref(null)
const assets = ref<Asset[]>([]);

// データの取得 (GET)
const fetchAssets = async () => {
  try {
    const response = await fetch('http://localhost:8080/asset')
    const data = await response.json() as Asset[]
    assets.value = data
    console.log("取得データ:", data)
  } catch (error) {
    console.error("エラー:", error)
  }
}

const createAsset = async () => {
  // 送るデータ（今回は固定値）
  const newAsset = {
    id: "A" + Math.floor(Math.random() * 10000), // ランダムなID
    name: "VueからのテストPC",
    category: "PC",        // JavaのCategory.PCに対応
    status: "AVAILABLE",   // JavaのStatus.AVAILABLEに対応
    userName: null
  };

  try {
    // Javaへ送信
    await fetch('http://localhost:8080/asset', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(newAsset)
    });

    // 送信成功したら、リストを再取得して画面を更新
    await fetchAssets();
    alert("登録しました！");

  } catch (error) {
    console.error("登録エラー:", error);
    alert("エラーが発生しました");
  }
};

// 起動時に取得を実行
onMounted(() => {
  fetchAssets()
})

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
    <div class="card">
      <h2>データ登録テスト</h2>
      <p>ボタンを押すと、固定データがJavaへ送信されます。</p>
      <button @click="createAsset" class="btn">
        テストデータを登録 (POST)
      </button>
    </div>
    <ul>
      <li v-for="asset in assets" :key="asset.id">
        ID:{{asset.id}} - {{asset.name}}
      </li>
    </ul>

    <div class="card">
      <h2>現在の一覧 (GET)</h2>
      <table v-if="assets.length > 0">
        <thead>
          <tr>
            <th>ID</th>
            <th>資産名</th>
            <th>種別</th>
            <th>状態</th>
            <th>利用者</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="asset in assets" :key="asset.id">
            <td>{{ asset.id }}</td>
            <td>{{ asset.name }}</td>
            <td>{{ asset.category }}</td>
            <td>
              <span :class="{'status-ok': asset.status === 'AVAILABLE', 'status-ng': asset.status !== 'AVAILABLE'}">
                {{ asset.status }}
              </span>
            </td>
            <td>{{ asset.userName || '-' }}</td>
          </tr>
        </tbody>
      </table>
      <p v-else>データがありません。</p>
    </div>
  </main>
</template>


<style scoped>
/* 全体のレイアウト */
.container {
  font-family: "Helvetica Neue", Arial, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  color: #333; /* 基本の文字色を濃いグレーに強制 */
}

/* タイトル (背景が黒なので白文字にする) */
h1 {
  color: #fff;
  text-align: center;
  margin-bottom: 30px;
}

/* カード (白い箱) */
.card {
  background-color: #ffffff;
  border-radius: 10px;
  padding: 25px;
  margin-bottom: 25px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  color: #333; /* カードの中の文字は必ず黒にする */
}

h2 {
  font-size: 1.2rem;
  border-bottom: 2px solid #eee;
  padding-bottom: 10px;
  margin-top: 0;
  margin-bottom: 20px;
  color: #333;
}

p {
  color: #666;
  margin-bottom: 15px;
}

/* ボタン */
.btn {
  background-color: #42b883; /* Vueっぽい緑 */
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background-color 0.2s;
  width: 100%;
}
.btn:hover {
  background-color: #3aa876;
}

/* テーブル */
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  border-bottom: 1px solid #eee;
  padding: 12px 8px;
  text-align: left;
  color: #333; /* テーブル内の文字も黒に */
}

th {
  background-color: #f8f9fa;
  font-weight: bold;
  color: #555;
}

/* ステータスバッジ */
.status-badge {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 0.85rem;
  font-weight: bold;
}
.status-ok {
  background-color: #e6f4ea;
  color: #1e7e34;
}
.status-ng {
  background-color: #fce8e6;
  color: #d93025;
}
</style>
