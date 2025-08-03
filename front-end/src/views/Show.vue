<template>
  <div>
    <h1>Show Word</h1>
    <table class="ui celled table">
      <thead>
        <tr>
          <th><i class="united kingdom flag"></i>English</th>
          <th><i class="germany flag"></i>German</th>
          <th><i class="vietnam flag"></i>Vietnamese</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>{{ word.english }}</td>
          <td>{{ word.german }}</td>
          <td>{{ word.vietnamese }}</td>
        </tr>
      </tbody>
    </table>
    <router-link :to="{ name: 'edit', params: { id: word._id } }">Edit word</router-link>
  </div>
</template>

<script>
import { api } from '../helpers/helpers'

export default {
  name: 'show',
  data() {
    return {
      word: {}
    }
  },
  async mounted() {
    this.word = await api.getWord(this.$route.params.id)
  }
}
</script>
