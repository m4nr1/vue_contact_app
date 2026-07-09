<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-md-6">

        <form @submit.prevent="saveContact">

          <div class="form-group mb-3">
            <input
              type="text"
              v-model="contact.name"
              class="form-control"
              placeholder="Enter Name"
            >
          </div>

          <div class="form-group mb-3">
            <input
              type="email"
              v-model="contact.email"
              class="form-control"
              placeholder="Enter Email"
            >
          </div>

          <div class="form-group mb-3">
            <input
              type="text"
              v-model="contact.phone"
              class="form-control"
              placeholder="Enter Phone"
            >
          </div>

          <div class="form-group mb-3">
            <input
              type="text"
              v-model="contact.designation"
              class="form-control"
              placeholder="Enter Designation"
            >
          </div>

          <button type="submit" class="btn btn-dark btn-sm mt-4">
            Submit
          </button>

        </form>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { useRoute, useRouter } from 'vue-router';
import { useToast } from 'vue-toastification';

const route = useRoute();
const router = useRouter();
const toast = useToast();

const contact = ref({
  name: '',
  email: '',
  phone: '',
  designation: ''
});

const getContactById = async () => {
  try {
    const url = `http://localhost:5000/api/contacts/${route.params.id}`;
    const response = await axios.get(url);
    contact.value = response.data;
  } catch (error) {
    console.error(error);
    toast.error("No se pudo cargar el contacto");
  }
};

const saveContact = async () => {
  try {
    const url = `http://localhost:5000/api/contacts/${route.params.id}`;
    await axios.put(url, contact.value);
    toast.success("Contacto actualizado con éxito");
    router.push('/');
  } catch (error) {
    console.error(error);
    toast.error("Error al actualizar el contacto");
  }
};

onMounted(() => {
  if (route.params.id) {
    getContactById();
  }
});
</script>