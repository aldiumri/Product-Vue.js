<script>
import { ref, onMounted } from 'vue';
import axios from 'axios';

export default {
  setup() {
    const products = ref([]);
    const loading = ref(true);
    const error = ref(null);
    const selectedProduct = ref(null);

    onMounted(() => {
      axios.get('https://fakestoreapi.com/products')
        .then(response => {
          products.value = response.data;
          loading.value = false;
        })
        .catch(err => {
          error.value = err.message;
          loading.value = false;
        });
    });

    const selectProduct = (product) => {
      selectedProduct.value = product;
    };

    const closeDetail = () => {
      selectedProduct.value = null;
    };

    return {
      products,
      loading,
      error,
      selectedProduct,
      selectProduct,
      closeDetail
    }
  }
}
</script>

<template>
  <div class="container">
    <h1>Products Store</h1>
    
    <div v-if="loading" class="loading">
      Loading products...
    </div>

    <div v-else-if="error" class="error">
      Error: {{ error }}
    </div>

    <div v-else class="products-grid">
      <div v-for="product in products" :key="product.id" class="product-card">
        <div class="product-image" @click="selectProduct(product)">
          <img :src="product.image" :alt="product.title" />
        </div>
        <h3>{{ product.title }}</h3>
        <p class="price">${{ product.price }}</p>
        <p class="category">{{ product.category }}</p>
        <p class="description">{{ product.description }}</p>
        <p class="rating">⭐ {{ product.rating.rate }} ({{ product.rating.count }} reviews)</p>
      </div>
    </div>

    <!-- Detail Modal -->
    <div v-if="selectedProduct" class="modal-overlay" @click="closeDetail">
      <div class="modal-content" @click.stop>
        <button class="close-btn" @click="closeDetail">✕</button>
        <div class="detail-container">
          <div class="detail-image">
            <img :src="selectedProduct.image" :alt="selectedProduct.title" />
          </div>
          <div class="detail-info">
            <h2>{{ selectedProduct.title }}</h2>
            <p class="detail-category">Category: <strong>{{ selectedProduct.category }}</strong></p>
            <p class="detail-price">${{ selectedProduct.price }}</p>
            <div class="detail-rating">
              <span>⭐ Rating: {{ selectedProduct.rating.rate }} / 5</span>
              <span>({{ selectedProduct.rating.count }} reviews)</span>
            </div>
            <div class="detail-description">
              <h3>Description:</h3>
              <p>{{ selectedProduct.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  width: 100%;
  padding: 20px;
  background-color: #f5f5f5;
  min-height: 100vh;
}

h1 {
  color: #333;
  margin-bottom: 30px;
  text-align: center;
  font-size: 32px;
}

.loading, .error {
  padding: 40px 20px;
  text-align: center;
  font-size: 18px;
}

.loading {
  color: #0066cc;
}

.error {
  color: #cc0000;
  background-color: #ffe6e6;
  border-radius: 4px;
  padding: 20px;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

.product-card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  display: flex;
  flex-direction: column;
  padding: 15px;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.product-image {
  width: 100%;
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f9f9f9;
  margin-bottom: 15px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.product-image:hover {
  background-color: #f0f0f0;
}

.product-image img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.product-card h3 {
  font-size: 16px;
  color: #333;
  margin-bottom: 10px;
  line-height: 1.4;
  min-height: 40px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.price {
  font-size: 22px;
  font-weight: bold;
  color: #0066cc;
  margin-bottom: 8px;
}

.category {
  font-size: 12px;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 10px;
}

.description {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
  margin-bottom: 10px;
  flex-grow: 1;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.rating {
  font-size: 14px;
  color: #f39c12;
  font-weight: 500;
  margin-top: auto;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-content {
  background: white;
  border-radius: 12px;
  max-width: 800px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.close-btn {
  position: absolute;
  top: 15px;
  right: 15px;
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  font-size: 24px;
  cursor: pointer;
  z-index: 1001;
  transition: background 0.3s ease;
}

.close-btn:hover {
  background: #cc0000;
}

.detail-container {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 30px;
  padding: 30px;
}

.detail-image {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f9f9f9;
  border-radius: 8px;
  padding: 20px;
}

.detail-image img {
  max-width: 100%;
  max-height: 400px;
  object-fit: contain;
}

.detail-info h2 {
  font-size: 24px;
  color: #333;
  margin-bottom: 15px;
}

.detail-category {
  font-size: 14px;
  color: #666;
  margin-bottom: 10px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.detail-price {
  font-size: 32px;
  font-weight: bold;
  color: #0066cc;
  margin-bottom: 15px;
}

.detail-rating {
  display: flex;
  flex-direction: column;
  gap: 5px;
  font-size: 16px;
  color: #f39c12;
  margin-bottom: 20px;
  font-weight: 500;
}

.detail-description {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #eee;
}

.detail-description h3 {
  font-size: 16px;
  color: #333;
  margin-bottom: 10px;
}

.detail-description p {
  color: #666;
  line-height: 1.6;
  font-size: 15px;
}

@media (max-width: 768px) {
  .detail-container {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .modal-content {
    width: 95%;
  }
}
</style>