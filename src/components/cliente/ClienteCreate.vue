<template>
  <Dialog v-model:visible="visible" :header="isEdit ? 'Editar Cliente' : 'Nuevo Cliente'"
    :style="{ width: '420px', borderRadius: '12px', boxShadow: '0 8px 32px rgba(0,0,0,0.18)' }" :modal="true"
    :closable="true" :closeOnEscape="true" @hide="onClose" class="custom-dialog">
    <div class="form">
      <label class="form-label" for="nombre">Nombre Completo</label>
      <InputText id="nombre" v-model="cliente.nombre" class="form-input" autocomplete="off" autofocus />
    </div>
    <template #footer>
        <div class="form-actions">
          <Button label="Cancelar" icon="pi pi-times" class="p-button-text btn-cancel" :disabled="loading"
            @click="onClose" />
          <Button :label="isEdit ? 'Actualizar' : 'Guardar'" icon="pi pi-check" :loading="loading" class="form-submit"
            @click="handleSave" />
        </div>
      </template>
  </Dialog>
</template>

<script setup lang="ts">
import { ref, watch, reactive } from 'vue'
import Dialog from 'primevue/dialog'
import InputText from 'primevue/inputtext'
import Button from 'primevue/button'
import http from '../../plugins/axios'
import { useToast } from 'primevue/usetoast';

const toast = useToast()
const ENDPOINT = '/clientes'

const props = defineProps<{
  visible: boolean
  clienteData?: Partial<{
    id: number
    nombre: string
    apellido: string
    direccion: string
    telefono: string
  }>
  isEdit?: boolean
  loading?: boolean
}>()

const emit = defineEmits<{
  (e: 'update:visible', value: boolean): void
  (e: 'save', cliente: any): void
  (e: 'close'): void
}>()

const visible = ref(props.visible)
watch(() => props.visible, v => visible.value = v)
watch(visible, v => emit('update:visible', v))

const cliente = reactive({
  nombre: null,
  apellido: null,
  direccion: null,
  telefono: null
})

watch(
  () => props.clienteData,
  (data) => {
    if (data) {
      Object.assign(cliente, data)
    } else {
        Object.assign(cliente, { nombre: null, apellido: null, direccion: null, telefono: null })
    }
  },
  { immediate: true }
)

const loading = ref(props.loading ?? false)
const isEdit = props.isEdit ?? false

async function handleSave() {
  loading.value = true
  try {
    const body = {
      nombre: cliente.nombre,
      apellido: cliente.apellido,
      direccion: cliente.direccion,
      telefono: cliente.telefono
    }
    const resp = await http.post(ENDPOINT, body)
    // usar la respuesta del backend (contendrá el id)
    emit('save', resp.data)
    Object.assign(cliente, { nombre: null, apellido: null, direccion: null, telefono: null })
    visible.value = false
  } catch (error: any) {
    console.error('Error al guardar el cliente:', error)
    toast.add({
      severity: 'error',
      summary: 'Error',
      detail: error.response?.data?.message || 'No se pudo guardar el cliente',
      life: 3000
    })
  } finally {
    loading.value = false
  }
}

function onClose() {
  visible.value = false
  emit('close')
}
</script>

<style scoped>
.form {
  background: rgba(255, 255, 255, 0.98);
  border-radius: 1rem;
  padding: 0rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.form-label {
  margin-top: 0.2rem;
  color: #fc95c4;
  font-weight: 600;
  margin-bottom: 0.2rem;
}

.form-input {
  padding: 10px 12px;
  border: 1.5px solid #fc95c4;
  border-radius: 0.5rem;
  color: #333;
  background: #fff;
  font-size: 0.95rem;
  transition: border 0.2s;
  outline: none;
}
.form-input:focus {
  border-color: #fc95c4;
  box-shadow: 0 0 0 6px #fc95c47a;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 8px;
}

.form-submit {
  background: #fc95c4;
  border: none;
  border-radius: 1.2rem;
  color: white;
  padding: 0.6rem 1rem;
  font-weight: 700;
}

.btn-cancel {
  color: #fc95c4;
}
</style>
