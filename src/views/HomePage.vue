<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>
          Data Prakiraan Cuaca Di Jakarta
        </ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <ion-card>
        <ion-card-header>
          <ion-card-title>
            Monitoring Temperatur
          </ion-card-title>
        </ion-card-header>

        <ion-card-content>

          <table class="temperature-table">

            <thead>
              <tr>
                <th>Waktu</th>
                <th>Suhu (°C)</th>
              </tr>
            </thead>

            <tbody>
              <tr
                v-for="(item, index) in weatherData"
                :key="index"
              >
                <td>
                  <div class="date">{{ item.formattedDate }}</div>
                  <div class="time">{{ item.formattedTime }}</div>
                </td>
                <td>{{ item.temperature_2m }} °C</td>
              </tr>
            </tbody>

          </table>

        </ion-card-content>
      </ion-card>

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
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent
} from '@ionic/vue'

import { ref, onMounted } from 'vue'

const weatherData = ref([])

const getWeatherData = async () => {
  try {

    const response = await fetch(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    )

    const data = await response.json()

    weatherData.value = data.hourly.time.map((time, index) => {
      const dt = new Date(time)
      const formattedDate = dt.toLocaleDateString('id-ID', {
        day: '2-digit',
        month: 'short',
        year: 'numeric'
      })
      const formattedTime = dt.toLocaleTimeString('id-ID', {
        hour: '2-digit',
        minute: '2-digit'
      })

      return {
        time: time,
        formattedDate,
        formattedTime,
        temperature_2m: data.hourly.temperature_2m[index]
      }
    })

  } catch (error) {
    console.error('Error mengambil data:', error)
  }
}

onMounted(() => {
  getWeatherData()
})
</script>

<style scoped>
.temperature-table {
  width: 100%;
  border-collapse: collapse;
}

.temperature-table th {
  background-color: #3880ff;
  color: white;
  padding: 12px;
  text-align: left;
}

.temperature-table td {
  padding: 10px;
  border-bottom: 1px solid #ddd;
}

.temperature-table tr:hover {
  background-color: #f5f5f5;
}
</style>