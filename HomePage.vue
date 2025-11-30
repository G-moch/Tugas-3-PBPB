<template>
  <ion-page>
    <ion-content class="ion-padding">
      <div class="container">
        <ion-button expand="block" @click="refreshData" :disable="loading" color="primary" class="refresh-btn">
          {{  loading ? 'Loading...' : 'Refresh' }}
        </ion-button>

        <ion-spinner v-if="loading" name="crescent" class="spinner"></ion-spinner>

        <div v-if="!loading && cryptoData.length" class="crypto-card">
          <div v-for="crypto in cryptoData" :key="crypto.rank" class="crypto-row">
            <div class="column rank-col">
              <div class="label">Rank</div>
              <div class="value rank-value">{{ crypto.rank }}</div>
            </div>
            <div class="column name-col">
              <div class="label">{{  crypto.name }}</div>
              <div class="value symbol-value">{{  crypto.symbol }}</div>
            </div>
            <div class="column price-col">
              <div class="label">USD</div>
              <div class="value price-value">{{  crypto.price_usd }}</div>

            </div>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted, VueElement } from 'vue';
import { IonPage, IonContent, IonButton, IonSpinner } from '@ionic/vue';

interface CryptoData {
  rank: string;
  name: string;
  symbol: string;
  price_usd: string,
}

export default defineComponent({
  name: 'Home',
  components: { IonPage, IonContent, IonButton, IonSpinner },
  setup() {
    const cryptoData = ref<CryptoData[]>([]);
    const loading= ref(false);

    const refreshData = async () => {
      loading.value = true;
      try {
        const respone = await fetch('https://api.coinlore.net/api/tickers/');
        const data = await respone.json();
        cryptoData.value = data.data.map((crypto: any) => ({
          rank: crypto.rank,
          name: crypto.name,
          symbol: crypto.symbol,
          price_usd: parseFloat(crypto.price_usd).toFixed(2)
        }));
      } catch (error) {
        console.error('Error fetching cryptodata:', error);
      } finally {
        loading.value = false;
      }
    };

    onMounted(() => {
      refreshData();
    });

    return {
      cryptoData,
      loading,
      refreshData
    };
  }
});
</script>

<style scoped>
.container {
  max-width:  400px;
  margin: 0 auto;
}

.refresh-brn {
  margin-bottom: 20px;
  --border-radius: 8px;
  font-weight: 600;
}

.spinner {
  display: block;
  margin: 40auto;
}

.crypto-card {
  background:  white;
  border: 1px solid #ccc;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.crypto-row {
  display: flex;
  background: #f5f5dc;
  border-bottom: 1px solid #999;
  padding: 14px 12 px;
  align-items: center;
}

.crypto-row:last-child {
  border-bottom: none;
}

.column {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.rank-col {
  min-width: 60px;
  max-width: 60px;
}

.name-col {
  flex: 1;
  margin: 0 15px;
}

.price-col {
  min-width: 110px;
  text-align: right;
}

.label {
  font-size: 11;
  color: #666;
  margin-bottom: 4px;
  font-weight: 500;
}

.value {
  font-weight: bold;
  color: #3828b7;
  line-height: 1.2;
}

.rank-value {
  font-size: 22px;
}
.symbol-value {
  font-size: 20px;

  .price-value {
    font-size: 18px;
  }
}
</style>