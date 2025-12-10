<template>
  <div class="container">
    <h1>图书管理系统</h1>

    <div class="form">
        <h3>{{ editMode ? '编辑图书' : '添加图书' }}</h3>

        <label>书名:</label>
        <input type="text" v-model="book.title" placeholder="输入书名" />
        <span v-if="errors.title" class="error">{{ errors.title }}</span>

        <label>作者:</label>
        <input type="text" v-model="book.author" placeholder="输入作者" />
        <span v-if="errors.author" class="error">{{ errors.author }}</span>

        <label>出版年份:</label>
        <input type="number" v-model="book.year" placeholder="输入出版年份" />
        <span v-if="errors.year" class="error">{{ errors.year }}</span>
        
        <div class="button">
            <button @click="addOrUpdateBook">
                {{ editMode ? '更新图书' : '添加图书' }}
            </button>
        </div>
        
    </div>

    <h3 v-if="books.length">图书列表</h3>

    <table v-if="books.length">
      <thead>
        <tr>
          <th>书名</th>
          <th>作者</th>
          <th>出版年份</th>
          <th>操作</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="(item, index) in books" :key="index">
          <td>{{ item.title }}</td>
          <td>{{ item.author }}</td>
          <td>{{ item.year }}</td>
          <td>
            <button @click="editBook(index)">编辑</button>
            <button class="delete" @click="deleteBook(index)">删除</button>
          </td>
        </tr>
      </tbody>
    </table>

    <p v-else>当前没有图书，请添加新图书</p>
  </div>
</template>

<script>
import { ref, computed } from "vue";

export default {
  setup() {
    const books = ref([]);

    const book = ref({
      title: "",
      author: "",
      year: "",
    });

    const editIndex = ref(-1);

    const errors = ref({
      title: "",
      author: "",
      year: "",
    });

    const editMode = computed(() => editIndex.value !== -1);

    const validateForm = () => {
      errors.value = { title: "", author: "", year: "" };
      let ok = true;

      if (!book.value.title) {
        errors.value.title = "书名不能为空";
        ok = false;
      }
      if (!book.value.author) {
        errors.value.author = "作者不能为空";
        ok = false;
      }
      if (!book.value.year || book.value.year <= 0) {
        errors.value.year = "请填写有效的出版年份";
        ok = false;
      }
      return ok;
    };

    const addOrUpdateBook = () => {
      if (!validateForm()) return;

      if (editMode.value) {
        books.value.splice(editIndex.value, 1, { ...book.value });
      } else {
        books.value.push({ ...book.value });
      }
      clearForm();
    };

    const editBook = (index) => {
      editIndex.value = index;
      book.value = { ...books.value[index] };
    };

    const deleteBook = (index) => {
      if (confirm("确定要删除这本书吗？")) {
        books.value.splice(index, 1);
        clearForm();
      }
    };

    const clearForm = () => {
      book.value = { title: "", author: "", year: "" };
      editIndex.value = -1;
      errors.value = { title: "", author: "", year: "" };
    };

    return {
      books,
      book,
      errors,
      editMode,
      addOrUpdateBook,
      editBook,
      deleteBook,
    };
  },
};
</script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}

.container {
    width: 80%;
    max-width: 800px;
    margin: 50px auto;
    padding: 20px;
    background-color: #fff;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    border-radius: 10px;
}

h1 {
    text-align: center;
    margin-bottom: 20px;
}

p{
    text-align: center;
    color: grey;
}

.form {
    margin-bottom: 20px;
}

label {
    display: block;
    margin-top: 10px;
}

input {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.error {
    color: red;
    font-size: 0.9em;
    margin-bottom: 10px;
    display: block;
}

.button{
    text-align: center;
}

button {
    margin: 15px 20px 0px 20px;
    padding: 10px 20px;
    background-color: #28a745;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: #218838;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

th, td {
    padding: 12px;
    border: 1px solid #ddd;
    text-align: center;
}

th {
    background-color: #f2f2f2;
}

td button {
    margin: 0 5px;
    padding: 5px 10px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 3px;
    cursor: pointer;
}

td button.delete {
    background-color: #dc3545;
}

td button:hover {
    opacity: 0.8;
}

@media screen and (max-width: 600px) {
    .container {
        width: 100%;
        padding: 10px;
    }

    h1 {
        font-size: 1.5em;
    }

    table, th, td {
        font-size: 0.9em;
    }

    td button {
        padding: 5px;
        font-size: 0.8em;
    }
}
</style>