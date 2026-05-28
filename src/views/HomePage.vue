<template>
  <ion-page>

    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cryptocurrency</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>

      <!-- Tombol Refresh -->
      <ion-button
        expand="block"
        color="success"
        class="ion-margin"
        @click="refreshData"
      >
        Refresh Data
      </ion-button>

      <!-- List Data -->
      <ion-list>

        <ion-item
          v-for="(item, index) in visibleData"
          :key="index"
        >

          <ion-label>

            <p>
              Rank
            </p>

            <h2>
              {{ item.rank }}
            </h2>

          </ion-label>
          <ion-label>


            <p>
              {{ item.name }}
            </p>

            <h2>
              {{ item.symbol }}
            </h2>

          </ion-label>
          <ion-label>


            <p>
              USD
            </p>

            <h2>
              {{ item.price_usd }}
            </h2>

          </ion-label>


        </ion-item>

      </ion-list>

      <!-- Infinite Scroll -->
      <ion-infinite-scroll
        @ionInfinite="loadMore"
        threshold="100px"
        :disabled="disableInfiniteScroll"
      >

        <ion-infinite-scroll-content
          loading-spinner="bubbles"
          loading-text="Memuat data..."
        />

      </ion-infinite-scroll>

    </ion-content>

  </ion-page>
</template>

<script setup>
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButton,
  IonList,
  IonItem,
  IonLabel,
  IonInfiniteScroll,
  IonInfiniteScrollContent
} from '@ionic/vue'

import axios from 'axios'
import { ref } from 'vue'

const allData = ref([])
const visibleData = ref([])

const currentPage = ref(0)

const perPage = 10

const disableInfiniteScroll = ref(false)

const getCrypto = async () => {

  try {

    currentPage.value = 0
    disableInfiniteScroll.value = false

    const response = await axios.get(
      'https://api.coinlore.net/api/tickers/'
    )

    allData.value = response.data.data

    visibleData.value = []

    addMoreData()

  } catch (error) {

    console.log(error)

    alert('Gagal mengambil data crypto')

  }
}

const refreshData = async () => {

  visibleData.value = []
  allData.value = []

  await getCrypto()

}

const addMoreData = () => {

  const start = currentPage.value * perPage

  const end = start + perPage

  const nextData =
    allData.value.slice(start, end)

  visibleData.value.push(...nextData)

  currentPage.value++

  if (
    visibleData.value.length >=
    allData.value.length
  ) {

    disableInfiniteScroll.value = true

  }
}

const loadMore = async (event) => {

  setTimeout(() => {

    addMoreData()

    event.target.complete()

  }, 700)
}
</script>