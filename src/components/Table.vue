<template>
  <div class="container mt-4">
    <table class="table table-hover align-middle">
      <thead>
        <tr>
          <th>#</th>
          <th>Tên</th>
          <th>Màu sắc</th>
          <th>Giá</th>
          <th>Loại</th>
          <th>Hành động</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(product, index) in listProducts" :key="product.id">
          <td>{{ index + 1 }}</td>
          <td>{{ product.ten }}</td>
          <td>{{ product.mauSac }}</td>
          <td>{{ product.gia }}</td>
          <td>{{ product.loai }}</td>
          <td>
            <button class="btn btn-warning text-dark fw-bold btn-sm shadow-sm" @click="$emit('on-detail', product)">
              Detail
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  props: {
    listProducts: {
      type: Array,
      required: true
    }
  }
};
</script>