<template>
  <div class="container">
    <ClipLoader v-if="loading"/>
    <table class="table table-hover">
      <thead>
        <tr>
          <th>Name</th>
          <th>Email</th>
          <th>Contact No#</th>
          <th>Designation</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="contact in contacts" :key="contact._id" class="table-secondary">
          <td>{{ contact.name }}</td>
          <td>{{ contact.email }}</td>
          <td>{{ contact.phone }}</td>
          <td>{{ contact.designation }}</td>
          <td>
            <router-link :to="{ name: 'EditContact', params: { id: contact._id }}" class="btn btn-primary btn-sm me-2">Edit</router-link>
            <button @click="deleteContact(contact._id)" class="btn btn-danger btn-sm">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import ClipLoader from 'vue-spinner/src/ClipLoader.vue';
import { useToast } from 'vue-toastification';

const apiUrl = 'http://localhost:5000/api/contacts';
const contacts = ref([]);
const loading = ref(true);
const toast = useToast();

const getContacts = async () => {
  try {
    loading.value = true;
    const response = await axios.get(apiUrl);
    contacts.value = response.data;
  } catch (error) {
    console.error(error);
    toast.error("Error al cargar los contactos");
  } finally {
    loading.value = false;
  }
};

const deleteContact = async (id) => {
  if (confirm("¿Estás seguro de que deseas eliminar este contacto?")) {
    try {
      await axios.delete(`${apiUrl}/${id}`);
      toast.success("Contacto eliminado correctamente");
      getContacts();
    } catch (error) {
      console.error(error);
      toast.error("No se pudo eliminar el contacto");
    }
  }
};

onMounted(() => {
  getContacts();
});
</script>