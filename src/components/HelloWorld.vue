<template>
  <div class="container py-4">
    <h1 class="text-center mb-5 fw-normal">Quản Lý Sản Phẩm</h1>

    <div class="row justify-content-center mb-4">
      <div class="col-md-6 col-lg-5">
        <form @submit.prevent="handleUpdate">
          
          <div class="row mb-3 align-items-center">
            <label class="col-3 text-start text-secondary">Tên</label>
            <div class="col-9">
              <input type="text" class="form-control" v-model="formProduct.ten" required />
            </div>
          </div>

          <div class="row mb-3 align-items-center">
            <label class="col-3 text-start text-secondary">Màu sắc</label>
            <div class="col-9">
              <select class="form-select" v-model="formProduct.mauSac" required>
                <option value="Màu Xanh">Màu Xanh</option>
                <option value="Màu Đỏ">Màu Đỏ</option>
                <option value="Màu Tím">Màu Tím</option>
                <option value="Màu Vàng">Màu Vàng</option>
              </select>
            </div>
          </div>

          <div class="row mb-3 align-items-center">
            <label class="col-3 text-start text-secondary">Giá</label>
            <div class="col-9">
              <input type="number" class="form-control" v-model.number="formProduct.gia" required />
            </div>
          </div>

          <div class="row mb-4 align-items-center">
            <label class="col-3 text-start text-secondary">Loại</label>
            <div class="col-9">
              <input type="text" class="form-control" v-model="formProduct.loai" required />
            </div>
          </div>

          <div class="text-center">
            <button type="submit" class="btn btn-success px-4 py-2">Update</button>
          </div>

        </form>
      </div>
    </div>

    <ProductTable :listProducts="products" @on-detail="selectDetail" />
  </div>
</template>

<script>
import ProductTable from './Table.vue';

export default {
  name: 'HelloWorld',
  components: {
    ProductTable
  },
  data() {
    return {
      products: [
        { id: 1, ten: "Bút chì", mauSac: "Màu hồng", gia: 2999, loai: "loai 1" },
        { id: 2, ten: "Thước kẻ", mauSac: "Màu đen", gia: 3999, loai: "Loai 1" },
        { id: 3, ten: "Cục tẩy", mauSac: "Mau xám trắng", gia: 2000, loai: "loai 3"}      ],
      formProduct: {
        id: null,
        ten: '',
        mauSac: 'Màu hồng',
        gia: '',
        loai: ''
      }
    };
  },
  methods: {
    selectDetail(product) {
      this.formProduct = { ...product };
    },
    
    handleUpdate() {
      if (this.formProduct.id === null) {
        alert("Vui lòng bấm 'Detail' một sản phẩm dưới bảng trước khi bấm Update!");
        return;
      }
      
      const index = this.products.findIndex(p => p.id === this.formProduct.id);
      if (index !== -1) {
        this.products.splice(index, 1, { ...this.formProduct });
        alert("Cập nhật sản phẩm thành công!");
      }
    }
  }
};
</script>

<style scoped>
</style>