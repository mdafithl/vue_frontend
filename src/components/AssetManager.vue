<template>
  <div class="asset-manager">
    <h2>Asset Management</h2>
    
    <!-- Asset Form -->
    <div class="form-container">
      <h3>{{ isEditing ? 'Edit Asset' : 'Add New Asset' }}</h3>
      <form @submit.prevent="saveAsset">
        <div class="form-group">
          <label for="assetName">Asset Name:</label>
          <input 
            id="assetName" 
            v-model="currentAsset.asset_name" 
            type="text" 
            required 
          />
        </div>
        
        <div class="form-group">
          <label for="stockQuantity">Stock Quantity:</label>
          <input 
            id="stockQuantity" 
            v-model.number="currentAsset.stock_quantity" 
            type="number" 
            required 
          />
        </div>
        
        <div class="form-group">
          <label for="category">Category:</label>
          <select id="category" v-model="currentAsset.category">
            <option value="Consumable">Consumable</option>
            <option value="Non-Consumable">Non-Consumable</option>
          </select>
        </div>
        
        <div class="form-actions">
          <button type="submit">{{ isEditing ? 'Update' : 'Create' }}</button>
          <button v-if="isEditing" type="button" @click="cancelEdit">Cancel</button>
        </div>
      </form>
    </div>
    
    <!-- Asset List -->
    <div class="list-container">
      <h3>Asset List</h3>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Stock</th>
            <th>Category</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="asset in assets" :key="asset.asset_id">
            <td>{{ asset.asset_id }}</td>
            <td>{{ asset.asset_name }}</td>
            <td>{{ asset.stock_quantity }}</td>
            <td>{{ asset.category }}</td>
            <td>
              <button @click="editAsset(asset)">Edit</button>
              <button @click="deleteAsset(asset.asset_id)">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const assets = ref([]);
const currentAsset = ref({
  asset_name: '',
  stock_quantity: 0,
  category: 'Consumable'
});
const isEditing = ref(false);
const editingId = ref(null);

const API_BASE_URL = 'http://localhost:3000/assets';

const fetchAssets = async () => {
  try {
    const response = await fetch(API_BASE_URL);
    assets.value = await response.json();
  } catch (error) {
    console.error('Error fetching assets:', error);
  }
};

const saveAsset = async () => {
  try {
    if (isEditing.value) {
      const response = await fetch(`${API_BASE_URL}/${editingId.value}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(currentAsset.value),
      });
      
      if (response.ok) {
        await fetchAssets();
        resetForm();
      }
    } else {
      const response = await fetch(API_BASE_URL, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(currentAsset.value),
      });
      
      if (response.ok) {
        await fetchAssets();
        resetForm();
      }
    }
  } catch (error) {
    console.error('Error saving asset:', error);
  }
};

const editAsset = (asset) => {
  currentAsset.value = { ...asset };
  isEditing.value = true;
  editingId.value = asset.asset_id;
};

const cancelEdit = () => {
  resetForm();
};

const deleteAsset = async (id) => {
  if (confirm('Are you sure you want to delete this asset?')) {
    try {
      const response = await fetch(`${API_BASE_URL}/${id}`, {
        method: 'DELETE',
      });
      
      if (response.ok) {
        await fetchAssets();
      }
    } catch (error) {
      console.error('Error deleting asset:', error);
    }
  }
};

const resetForm = () => {
  currentAsset.value = {
    asset_name: '',
    stock_quantity: 0,
    category: 'Consumable'
  };
  isEditing.value = false;
  editingId.value = null;
};

onMounted(() => {
  fetchAssets();
});
</script>

<style scoped>
.asset-manager {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.form-container, .list-container {
  margin-bottom: 30px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.form-group input, .form-group select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.form-actions {
  margin-top: 20px;
}

.form-actions button {
  margin-right: 10px;
  padding: 10px 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.form-actions button:hover {
  background-color: #0056b3;
}

table {
  width: 100%;
  border-collapse: collapse;
}

table, th, td {
  border: 1px solid #ddd;
}

th, td {
  padding: 12px;
  text-align: left;
}

th {
  background-color: #f2f2f2;
}

button {
  padding: 5px 10px;
  margin: 0 5px;
  cursor: pointer;
}

button:first-child {
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 3px;
}

button:last-child {
  background-color: #dc3545;
  color: white;
  border: none;
  border-radius: 3px;
}
</style>