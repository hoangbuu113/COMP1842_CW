<template>
  <div class="container">
    <h1>Test Your Vocabulary</h1>

    <div v-if="word" class="card">
      <p><strong>German:</strong> {{ word.german }}</p>

      <input
        type="text"
        v-model="englishAnswer"
        placeholder="Enter English translation"
      />
      <input
        type="text"
        v-model="vietnameseAnswer"
        placeholder="Enter Vietnamese translation"
      />

      <button @click="checkAnswer">Submit</button>

      <p v-if="feedback" class="feedback">{{ feedback }}</p>
    </div>
    <div v-else class="card">
      <p>No words to test. Please add some first.</p>
    </div>
  </div>
</template>

<script>
import { api } from '../helpers/helpers';

export default {
  name: 'test',
  data() {
    return {
      words: [],
      word: null,
      englishAnswer: '',
      vietnameseAnswer: '',
      feedback: ''
    };
  },
  async mounted() {
    this.words = await api.getWords();
    if (this.words.length > 0) {
      this.word = this.words[Math.floor(Math.random() * this.words.length)];
    }
  },
  methods: {
    checkAnswer() {
      const englishCorrect =
        this.englishAnswer.trim().toLowerCase() === this.word.english.toLowerCase();
      const vietnameseCorrect =
        this.vietnameseAnswer.trim().toLowerCase() === this.word.vietnamese.toLowerCase();

      if (englishCorrect && vietnameseCorrect) {
        this.feedback = '✅ Correct in both English and Vietnamese!';
      } else if (!englishCorrect && vietnameseCorrect) {
        this.feedback = `❌ English is wrong! Correct: ${this.word.english}`;
      } else if (englishCorrect && !vietnameseCorrect) {
        this.feedback = `❌ Vietnamese is wrong! Correct: ${this.word.vietnamese}`;
      } else {
        this.feedback = `❌ Both are wrong! Correct answers: English - ${this.word.english}, Vietnamese - ${this.word.vietnamese}`;
      }

      this.englishAnswer = '';
      this.vietnameseAnswer = '';
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 500px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #fefefe;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #333;
}

.card {
  padding: 1rem;
  background-color: #ffffff;
  border-radius: 8px;
}

input[type='text'] {
  display: block;
  width: 100%;
  padding: 0.75rem;
  margin: 1rem 0;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 16px;
}

button {
  width: 100%;
  padding: 0.75rem;
  background-color: #007bff;
  color: white;
  font-size: 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s ease-in-out;
}

button:hover {
  background-color: #0056b3;
}

.feedback {
  font-weight: bold;
  margin-top: 1rem;
  font-size: 17px;
}
</style>
