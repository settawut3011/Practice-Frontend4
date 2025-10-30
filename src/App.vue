<script setup>
import { reactive, ref } from "vue";

const listMybooks = ref([
  {
    id: 1,
    name: "Fast8",
    author: "Somchai",
    snBook: 111,
  },
]);

const newBook = reactive({
  name: "",
  author: "",
  snBook: 0,
});

function createNewbook() {
  // trim ใช้กับ string และเปรียบเทียบว่ามีค่าเท่ากับว่างเปล่าหรือไม่ ถ้าว่างเปล่าให้แสดงค่าว่างเปล่า
  if (newBook.name.trim() === "") return;
  if (newBook.author.trim() === "") return;
  if (newBook.snBook === 0) return;

  const newDetailbook = {
    id: crypto.randomUUID(),
    name: newBook.name.trim(),
    author: newBook.author.trim(),
    snBook: newBook.snBook,
  };

  //  เก็บค่าหลังจากที่กรอกข้อมูลเพิ่มมาใหม่
  listMybooks.value.push(newDetailbook);
  // เมื่อกรอกข้อมูลแล้วจะกลับไปเป็น ค่า ว่างเปล่า กับ 0 ตามลำดับ
  newBook.name = "";
  newBook.author = "";
  newBook.snBook = 0;
}

function deleteBook(id) {
  listMybooks.value = listMybooks.value.filter((book) => book.id !== id);
}
</script>

<template>
  <header>
    <div>
      <form @submit.prevent="createNewbook">
        <input
          placeholder="Fill name book"
          v-model="newBook.name"
          type="text"
        />

        <input
          placeholder="Fill name author"
          v-model="newBook.author"
          type="text"
        />

        <input v-model="newBook.snBook" type="Number" />

        <button type="submit">Add New Book</button>
      </form>

      <ul>
        <li v-for="book in listMybooks">
          <div>
            <!-- <p>Id {{ book.id }}</p> -->
            <p>Name {{ book.name }}</p>
            <p>Author {{ book.author }}</p>
            <p>Serail no. {{ book.snBook }}</p>
            <button @click="deleteBook(book.id)">Delete</button>
          </div>
        </li>
      </ul>
    </div>
  </header>
  <body></body>
</template>

<style scoped></style>
