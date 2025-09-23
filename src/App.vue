<template>
  <div>
    <header class="header">Course Creation Software</header>
    <main class="page">
      <h1 class="title">Create Course</h1>

      <form class="form" @submit.prevent="onSave">
        <div class="field">
          <label for="course-title">Course Title</label>
          <input
            id="course-title"
            v-model="form.title"
            type="text"
            placeholder="e.g., Introduction to Data Structures"
          />
        </div>

        <div class="field">
          <label for="course-description">Course Description</label>
          <textarea id="course-description" v-model="form.description" rows="6" placeholder="" />
        </div>

        <div class="grid">
          <div class="field">
            <label for="begin-date">Begin Course</label>
            <input id="begin-date" v-model="form.begin" type="date" />
          </div>
          <div class="field">
            <label for="end-date">End Course</label>
            <input id="end-date" v-model="form.end" type="date" />
          </div>
        </div>

        <div class="field">
          <label>Course Syllabus</label>
          <div class="upload" @dragover.prevent @drop.prevent>
            <input
              class="file-input"
              id="syllabus"
              type="file"
              @change="onFileChange"
              aria-label="Upload course syllabus"
            />
            <div class="upload-hint" :data-has-file="Boolean(form.syllabusName)">
              <span v-if="!form.syllabusName">Drop file here or click to upload</span>
              <span v-else>{{ form.syllabusName }}</span>
            </div>
          </div>
        </div>

        <div class="actions">
          <button type="submit" class="save">Save</button>
        </div>
      </form>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  title: '',
  description: '',
  begin: '',
  end: '',
  syllabusName: '',
})

function onFileChange(e) {
  const file = e.target.files && e.target.files[0]
  form.syllabusName = file ? file.name : ''
}

function onSave() {
  console.log('Form data', { ...form })
  alert('Saved (demo)')
}
</script>

<style>
:root {
  --bg: #ffffff;
  --text: #111111;
  --muted: #666666;
  --line: #e5e5e5;
}

* {
  box-sizing: border-box;
}

html,
body,
#app {
  height: 100%;
}

body {
  margin: 0;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  background: var(--bg);
  color: var(--text);
}

.header {
  background: #f5f5f5;
  padding: 16px 20px;
  font-size: 18px;
  font-weight: 600;
  border-bottom: 1px solid var(--line);
}

.page {
  max-width: 720px;
  margin: 40px auto;
  padding: 0 20px 40px;
}

.title {
  font-weight: 700;
  font-size: 28px;
  margin: 0 0 20px;
}

.form {
  display: block;
}

.field {
  margin-bottom: 16px;
}

label {
  display: block;
  font-size: 13px;
  color: var(--muted);
  margin-bottom: 6px;
}

input[type='text'],
input[type='date'],
textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid var(--line);
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  background: #fff;
  color: var(--text);
}

input[type='text']:focus,
input[type='date']:focus,
textarea:focus {
  border-color: #c8c8c8;
}

textarea {
  resize: vertical;
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

@media (min-width: 640px) {
  .grid {
    grid-template-columns: 1fr 1fr;
  }
}

.upload {
  position: relative;
  border: 2px dashed var(--line);
  border-radius: 12px;
  padding: 20px;
  text-align: center;
  min-height: 100px;
}

.file-input {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
}

.upload-hint {
  font-size: 14px;
  color: var(--muted);
  display: flex;
  align-items: center;
  justify-content: center;
  height: 60px;
}

.upload-hint[data-has-file='true'] {
  color: var(--text);
}

.actions {
  margin-top: 24px;
}

.save {
  appearance: none;
  border: 1px solid var(--line);
  background: #f7f7f7;
  color: var(--text);
  padding: 10px 16px;
  border-radius: 999px;
  font-size: 14px;
  cursor: pointer;
}

.save:hover {
  background: #efefef;
}

.save:active {
  background: #e8e8e8;
}
</style>
